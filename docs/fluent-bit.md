# 클러스터 로그 수집 (Fluent Bit)

작업: [#79](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/79). 재설계 전 단일 클러스터 기준 [#46](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/46)을 대체한다.

클러스터 4개(`ota-main`, `ota-sub`, `cdn-main`, `cdn-sub`)의 노드마다 Fluent Bit DaemonSet이 Pod 로그를 읽어
log VM의 Elasticsearch로 보낸다. 저장·보관·화면(Kibana)은 log VM이 맡고, 클러스터 안에는 로그를 저장하지 않는다.
보내는 곳·계정·인덱스·필드는 orbit-infrastructure `docs/efk.md`("orbit-gitops#46에 필요한 값", "필드")를 따른다.

## 구성

| 항목 | 값 |
| --- | --- |
| namespace | `fluent-bit` (orbit-infrastructure argocd role이 만들고 `orbit-k3s-addons` 프로젝트에 허용) |
| Application | `clusters/common/fluent-bit/fluent-bit.yaml` (모든 클러스터 같음). 각 클러스터 `apps/kustomization.yaml`이 포함 |
| chart | `fluent/fluent-bit` **0.58.4** (`https://fluent.github.io/helm-charts`), values `addons/fluent-bit/values.yaml` |
| 이미지 | `docker.io/fluent/fluent-bit:5.1.5@sha256:25435e66…` (호스트 Fluent Bit과 같은 버전) |
| chart 밖 리소스 | `addons/fluent-bit/base/`: CA ConfigMap `fluent-bit-efk-ca`, ExternalSecret `fluent-bit-elasticsearch` |
| 리소스 | 요청 100m / 128Mi (orbit `docs/infrastructure.md` 권장), 상한 500m / 256Mi |
| 배치 | 노드마다 1개. 모든 노드가 control-plane 라벨만 있고 taint가 없어 toleration을 두지 않는다 |
| 권한 | ClusterRole `fluent-bit`: `namespaces`·`pods` get/list/watch (kubernetes 필터의 메타데이터 조회) |

## 보내는 곳

| 항목 | 값 |
| --- | --- |
| 주소 | `https://10.10.30.1:9200` (log VM) |
| TLS | CA `ORBIT EFK CA`로 서버 인증서와 주소(IP SAN `10.10.30.1`)까지 검증. CA는 공개 인증서이고 astra `/etc/fluent-bit/efk-ca.crt`와 같다. 만료 2036-11-17 |
| 계정 | `fluentbit_k8s` (`orbit-k8s-*`, `orbit-host-*` 문서 생성만) |
| 비밀번호 | Vault `secret/orbit/k3s/fluent-bit`의 `password` → ESO → Secret `fluent-bit/fluent-bit-elasticsearch` → 환경 변수 `ELASTICSEARCH_PASSWORD` |
| 인덱스 | `orbit-k8s-YYYY.MM.DD` (날짜는 UTC). 템플릿·ILM(7일)은 log VM이 관리 |
| 출발지 | Pod에서 나가는 패킷은 노드 주소로 바뀐다(Cilium 기본). log 방화벽은 클러스터 VM의 9200을 받는다 |

- 쓰기 계정은 문서 생성(`create`)만 할 수 있다. `Generate_ID On`이라 같은 로그를 다시 보내도 같은 ID가 되어 409로 끝나고 중복 저장되지 않는다.
- ExternalSecret은 sync-wave `-1`이라 Argo CD가 Secret이 만들어진 뒤에 DaemonSet을 만든다.

## 수집 범위

| 출처 | 수집 | 비고 |
| --- | --- | --- |
| Pod 로그 | `/var/log/containers/*.log` 전체 namespace (cri 형식) | `fluent-bit` namespace(자기 로그)는 뺀다. 출력 오류가 다시 수집돼 늘어나는 것을 막는다 |

| 필드 | 내용 |
| --- | --- |
| `message` | 컨테이너 원문 (`log`를 이름만 바꿈) |
| `stream` | `stdout`, `stderr` |
| `host.name` | 노드 이름 (`ota-main-1` 등). 클러스터는 이 이름으로 구분한다 |
| `kubernetes.namespace_name`, `pod_name`, `container_name`, `host`, `labels` | kubernetes 필터가 붙인다. annotation은 붙이지 않는다 |

인덱스 템플릿이 `dynamic: false`라 위 필드만 검색·집계할 수 있고, 나머지는 `_source`에만 남는다.

아직 수집하지 않는 것 (후속 이슈):

- 노드 journald(`orbit-host-*`), Kubernetes 이벤트
- Nginx·서버 로그 파싱(`parsed.*`, `level`). CDN Edge·서버의 로그 형식을 정한 뒤 추가한다
- `cluster` 필드. log VM 인덱스 템플릿에 필드를 더해야 한다(orbit-infrastructure)
- Fluent Bit 지표 수집과 알림

## 버퍼와 읽기 위치

| 항목 | 값 |
| --- | --- |
| 위치 | 노드 hostPath `/var/fluent-bit` (`DirectoryOrCreate`). Pod가 다시 만들어져도 남는다 |
| 읽기 위치 | `/var/fluent-bit/tail-containers.db`. 처음 시작할 때는 기존 로그를 읽지 않고, 이후에는 이어서 읽는다 |
| 파일 버퍼 | `/var/fluent-bit/storage`. 노드당 상한 1G(`storage.total_limit_size`). 상한에 닿으면 오래된 청크부터 버린다 |
| 재시도 | 제한 없음(`Retry_Limit no_limits`) |
| 메모리 | 메모리에 올리는 청크 32개(`storage.max_chunks_up`, 청크 약 2MB). 기본 128이면 재전송 때 메모리 상한 256Mi를 넘을 수 있다 |

log VM이 멈추면 로그는 노드 디스크에 쌓였다가 돌아온 뒤 다시 보내진다. 컨테이너 로그 파일 자체가 회전돼 사라지기 전까지는 읽기 위치 DB로 이어 읽는다.

## 확인

```bash
# 클러스터마다 server VM 개인 계정에서 (10.10.41.1, 10.10.42.1, 10.10.51.1, 10.10.52.1)
sudo k3s kubectl -n argocd get application fluent-bit                       # Synced / Healthy
sudo k3s kubectl -n fluent-bit get externalsecret,daemonset,pod -o wide     # ExternalSecret Ready, 3/3
sudo k3s kubectl -n fluent-bit get secret fluent-bit-elasticsearch \
  -o go-template='{{range $k, $v := .data}}{{$k}}{{"\n"}}{{end}}'           # 키 이름(password)만 출력
sudo k3s kubectl -n fluent-bit logs ds/fluent-bit --tail=50 | grep -iE 'error|warn'
```

- Pod Ready는 readiness probe(`/api/v2/health`, 포트 2020)가 통과했다는 뜻이다. `Health_Check On`이라 출력 오류·재시도가 쌓이면 Ready가 풀린다.
- 공식 이미지는 distroless라 `exec`로 shell을 쓸 수 없다. health를 직접 보려면 server VM에서 `port-forward`로 연다.

Kibana(`https://kibana.orbit-labs.space`, Tailscale)의 데이터 뷰 `orbit-k8s`에서 `host.name`, `kubernetes.namespace_name`, `kubernetes.pod_name`별로 로그가 보여야 한다.

네트워크 경로는 Hubble UI(`https://hubble.orbit-labs.space`)에서 `fluent-bit` namespace → `10.10.30.1:9200` 흐름으로 볼 수 있다. log VM 방화벽에서 막힌 것은 Cilium이 보지 못하고 응답 없는 흐름으로만 보인다.

## 리소스 조정

상한(500m / 256Mi)은 추정값이다. 배포 후 1주쯤 metric VM의 Prometheus에서 실제 사용량을 보고 조정한다.

```promql
max by (cluster, pod) (container_memory_working_set_bytes{namespace="fluent-bit", container="fluent-bit"})
sum by (cluster, pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="fluent-bit"}[5m]))
```

working set이 요청(128Mi)을 자주 넘으면 요청을 올린다. 노드 메모리가 부족할 때 kubelet은 요청보다 많이 쓰는 Pod부터 쫓아내기 때문이다.

## 비밀번호 변경

1. Vault `secret/orbit/k3s/fluent-bit`의 `password`를 바꾸고 log VM 계정에 반영한다(orbit-infrastructure `docs/efk.md` 계정 절).
2. ESO가 1분 안에 Secret을 갱신한다.
3. 환경 변수는 Pod가 시작할 때만 읽으므로 클러스터마다 DaemonSet을 재시작한다.

```bash
sudo k3s kubectl -n fluent-bit rollout restart daemonset/fluent-bit
```

## 버전 올리기

chart 버전(`clusters/common/fluent-bit/fluent-bit.yaml`의 `targetRevision`)과 `values.yaml`의 이미지 `tag`·`digest`를 함께 바꾼다.
chart가 바뀌면 `helm show values fluent/fluent-bit --version <버전>`으로 기본 `config.service`와 볼륨 키가 그대로인지 대조한다.

```bash
# digest 조회 (Docker Hub, multi-arch index)
docker buildx imagetools inspect docker.io/fluent/fluent-bit:<버전> | grep -m1 Digest
# 렌더링과 스키마
helm template fluent-bit fluent/fluent-bit --version <chart 버전> -n fluent-bit --kube-version 1.35.9 -f addons/fluent-bit/values.yaml \
  | kubeconform -strict -kubernetes-version 1.35.9 -summary
# 설정 문법: 렌더된 ConfigMap의 fluent-bit.conf로 같은 이미지에서 --dry-run
```

## 로컬 검증 (2026-12-04)

| 항목 | 결과 |
| --- | --- |
| `helm template` / `helm lint` (chart 0.58.4) | 성공. SA, ClusterRole, ClusterRoleBinding, ConfigMap, Service, DaemonSet |
| `kubectl kustomize addons/fluent-bit/base`, `clusters/*/apps` | 성공 |
| `kubeconform -strict -kubernetes-version 1.35.9` (datreeio CRDs-catalog 포함) | 전부 Valid, Skipped 0 |
| 설정 문법 | 렌더된 `fluent-bit.conf`로 `fluent-bit:5.1.5`(같은 digest, amd64) `--dry-run` → `configuration test is successful` |
| CA | astra 원본과 SHA-256 같음. astra에서 이 CA로 `10.10.30.1:9200` 서버 인증서 검증 `Verify return code: 0 (ok)` |

배포 후 확인(Pod 기동, Kibana 조회, log VM 중단 후 재전송)은 실행한 뒤 #79에 기록한다.
