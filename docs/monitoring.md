# 클러스터 지표 수집

클러스터 4개(`ota-main`, `ota-sub`, `cdn-main`, `cdn-sub`)의 지표를 클러스터 안 Prometheus agent가 모아
metric VM의 Prometheus로 보낸다(remote write). 저장과 화면(Grafana)은 metric VM이 맡고, 클러스터 안에는 저장하지 않는다.
metric 쪽 수신·방화벽·대시보드와 Argo CD 애드온 범위(namespace `monitoring`, chart 저장소)는 orbit-infrastructure(`docs/lgtm.md`, `docs/argocd.md`)에 있다.

## 구성

| 항목 | 값 |
| --- | --- |
| namespace | `monitoring` (orbit-infrastructure argocd role이 만들고 `orbit-k3s-addons` 프로젝트에 허용) |
| kube-state-metrics | `clusters/common/monitoring/kube-state-metrics.yaml` (모든 클러스터 같음). chart `prometheus-community/kube-state-metrics` **9.1.0**, 이미지 `registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.20.0@sha256:42cfe372…`, Service ClusterIP 8080, 0.2 CPU / 256Mi |
| Prometheus agent | `clusters/<클러스터>/apps/monitoring-agent.yaml` → `addons/monitoring/<클러스터>`. 이미지 `quay.io/prometheus/prometheus:v3.13.5@sha256:aafa9d69…` (LTS), `--agent`, 1개, 요청 100m / 256Mi, 상한 500m / 512Mi |
| 설정 | `addons/monitoring/base/prometheus.yml` (ConfigMap `prometheus-agent-config`). 클러스터마다 다른 값은 환경 변수 `CLUSTER` 하나 |
| 보내는 곳 | `http://10.10.30.2:9090/api/v1/write` (metric VM). 모든 지표에 라벨 `cluster=<클러스터 이름>` |
| 권한 | ServiceAccount `prometheus-agent`, ClusterRole 읽기 전용 (`nodes`·`pods` get/list/watch, `nodes/metrics` get). 토큰은 파드에 자동으로 붙는 단기 토큰이고, 오래 쓰는 토큰은 만들지 않는다 |

## 수집 대상

| job | 대상 | 내용 |
| --- | --- | --- |
| `kube-state-metrics` | `kube-state-metrics.monitoring.svc:8080` | 파드 상태·재시작, Deployment·HPA replica, HPA가 보는 CPU 사용률 |
| `kubelet-cadvisor` | 노드마다 kubelet `:10250/metrics/cadvisor` (HTTPS, 파드 CA로 검증) | 파드·컨테이너 CPU, 메모리(working set), CPU 제한(throttling), 네트워크. 보관량 때문에 이 6종만 보낸다 |
| `orbit-server` | namespace `ota`의 `app=orbit-server` 파드 `http`(8080) `/actuator/prometheus` | API별 요청 수·응답 시간, JVM, DB 커넥션 풀. `/actuator`는 Ingress로 내보내지 않는다([ota.md](ota.md)) |
| `cdn-edge` | namespace `cdn`의 `app=cdn-edge` 파드 `metrics`(9113, exporter 사이드카) | Edge nginx 연결 수·요청 수(stub_status). 라벨 `edge_id`. 캐시 HIT·MISS와 응답 코드는 접근 로그(efk)로 본다([cdn.md](cdn.md)) |
| `traefik` | namespace `kube-system`의 Traefik 파드 `metrics` 포트 | 클러스터 입구 라우트별 요청 수·상태 코드·응답 시간 |
| `fluent-bit` | namespace `fluent-bit`의 Fluent Bit 파드 `http`(2020) `/api/v2/metrics/prometheus`. 노드마다 DaemonSet 3개 + 이벤트 Deployment 1개 | 로그 수집의 입력·출력 처리량, 재시도·오류, 파일 버퍼 청크. 라벨 `node`, 플러그인은 라벨 `name`(`tail.0`, `systemd.1`, `es.0` 등). 파드당 약 95~120개 시계열(클러스터당 약 440개)이라 고르지 않고 모두 보낸다. 쿼리는 [fluent-bit.md](fluent-bit.md#지표) |

- 파드가 클러스터 밖으로 나갈 때 출발지는 노드 주소로 바뀐다(Cilium 기본). metric 방화벽은 클러스터 VM 12대의 9090만 받는다.
- 클러스터 VM에서 관측 구역(`10.10.30.0/24`)으로는 방화벽(fw 쌍)을 거치지 않고 바로 간다.
- metric에 못 보내는 동안은 agent가 `emptyDir`(최대 2Gi)에 쌓아 두었다가 다시 보낸다. 파드가 다시 만들어지면 쌓인 것은 사라진다.
- metric은 Prometheus 2.45다. agent는 기본 형식(`prometheus.WriteRequest`)으로 보내므로 따로 맞출 것이 없다.

## 수집 간격

수집 간격은 5초다(`addons/monitoring/base/prometheus.yml`의 `scrape_interval`). metric이 직접 긁는 node-exporter 등도 5초다(orbit-infrastructure `docs/lgtm.md`).
30초일 때보다 metric에 쌓이는 양이 6배라, 보관 상한 45GB에 약 22일치가 남는다(orbit-infrastructure `docs/lgtm.md`).
설정이 바뀌면 ConfigMap 이름이 바뀌어 agent 파드가 새 설정으로 다시 뜬다. 클러스터 4개가 함께 바뀐다.
지난 이름의 ConfigMap은 Prune이 꺼져 있어 남는다. `argocd.argoproj.io/compare-options: IgnoreExtraneous`를 붙여 두어 Application이 OutOfSync가 되지 않는다. 이 annotation이 없던 때 만든 `prometheus-agent-config-859c74g47k`(수집 간격 5초로 바꾸기 전 설정)는 클러스터마다 한 번 손으로 지웠다.

## 확인

```bash
# astra 개인 계정. 클러스터마다 (ota-main, ota-sub, cdn-main, cdn-sub)
KUBECONFIG=~/.kube/orbit-ota-main.yaml kubectl -n monitoring get deploy,pod
KUBECONFIG=~/.kube/orbit-ota-main.yaml kubectl -n monitoring logs deploy/prometheus-agent | grep -i -E 'error|fail' | tail
```

metric VM의 Prometheus(`http://10.10.30.2:9090`)에서 아래가 클러스터마다 나와야 한다.

```promql
count by (cluster) (kube_pod_info)
count by (cluster) (container_memory_working_set_bytes)
count by (cluster, pod) (jvm_memory_used_bytes{job="orbit-server"})   # OTA 클러스터만
count by (cluster) (traefik_entrypoint_requests_total)
count by (cluster) (up{job="fluent-bit"} == 1)                       # 클러스터마다 4 (DaemonSet 3 + 이벤트 1)
```

orbit-loadtest의 실행 서버 보고서(#106)와 자동 복구 감지(#98)는 아래 label을 쓴다. `cluster`는 agent의 `external_labels`가, `image`·`image_spec`은 kube-state-metrics 기본 label이 붙인다.

```promql
count by (cluster) (kube_deployment_status_replicas_available)               # ota-main, ota-sub, cdn-main, cdn-sub
count by (cluster, namespace, container, image_spec, image) (kube_pod_container_info{namespace=~"ota|cdn"})
```

이미지를 `<이름>:<버전>@sha256:<digest>`로 고정해서, `image`(컨테이너 상태)에는 `sha256:…` 이미지 ID만 나온다.
버전은 선언한 이미지 문자열인 `image_spec`에서 읽는다(2026-12-17 확인, orbit-loadtest #153).

## 버전 올리기

chart 버전(`targetRevision`)과 이미지 `tag`·`sha`, agent 이미지를 함께 바꾼다. digest는 Mac에서 확인한다.

```bash
docker buildx imagetools inspect registry.k8s.io/kube-state-metrics/kube-state-metrics:<버전> | grep -m1 Digest
docker buildx imagetools inspect quay.io/prometheus/prometheus:<버전> | grep -m1 Digest
```
