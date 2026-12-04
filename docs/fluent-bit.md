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
  ID는 레코드 전체로 만들어지므로, 입력에서 파일 위치(`offset`)를 붙여 같은 ms에 같은 내용이 반복된 줄도 서로 다른 문서로 저장한다.
- `_bulk` 응답은 크기 제한 없이 끝까지 읽는다(`Buffer_Size False`). 응답에는 레코드마다 결과가 들어가 청크(약 2MB)에 비례해 커진다.
  기본 512KB로 두면 큰 청크의 응답을 다 읽지 못해 실패로 처리하고, 다시 보내도 같은 청크라 응답 크기가 줄지 않아 끝없이 재시도된다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)).
- ExternalSecret과 DaemonSet은 같은 Application에서 순서 없이 만들어진다. Secret이 생기기 전에는 Pod가 `CreateContainerConfigError`로 기다리다가 kubelet 재시도로 스스로 뜬다.
  sync-wave로 순서를 두면 ExternalSecret이 잠깐 Degraded일 때(Store 허용 namespace 반영 전 등) Sync 전체가 실패하고 같은 커밋으로는 다시 돌지 않아 두지 않았다.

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
- Fluent Bit 알림. 지표는 수집하지만([지표](#지표)) 클러스터 Prometheus는 agent라 규칙을 평가하지 못하고, metric VM Alertmanager에 채널·규칙이 아직 없다(orbit-infrastructure)

## 버퍼와 읽기 위치

| 항목 | 값 |
| --- | --- |
| 위치 | 노드 hostPath `/var/fluent-bit` (`DirectoryOrCreate`). Pod가 다시 만들어져도 남는다 |
| 읽기 위치 | `/var/fluent-bit/tail-containers.db`. DB에 있는 파일은 저장한 위치부터, 시작할 때 DB에 없는 파일은 처음부터 읽는다(`Read_from_Head On`). Fluent Bit이 멈춘 동안 새로 생긴 컨테이너의 시작 로그도 보낸다 |
| 첫 배포 | 노드에 남은 컨테이너 로그(kubelet 회전 범위)를 한 번 다 읽어 보낸다. 로그 시각 기준 날짜 인덱스로 들어가고, ILM은 인덱스를 만든 날부터 7일을 센다 |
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
# Pod마다 (logs ds/는 Pod 하나만 본다). 전송 실패는 warn으로만 남는다
for p in $(sudo k3s kubectl -n fluent-bit get pod -o name); do
  echo "== $p"; sudo k3s kubectl -n fluent-bit logs $p --tail=200 | grep -iE 'error|warn' | tail -3
done
```

- `failed to flush chunk ..., retry in N seconds`는 해당 청크를 나중에 다시 보낸다는 뜻이다. log VM이 정상인데 같은 경고가 계속 나면 원인 줄(`http_do=-1`, `cannot increase buffer` 등)을 함께 본다.

- Pod Ready는 readiness probe(`/api/v2/health`, 포트 2020)가 통과했다는 뜻이다. `Health_Check On`이라 출력 오류·재시도가 쌓이면 Ready가 풀린다.
  그래서 log VM이 멈추면 Pod가 NotReady, `fluent-bit` Application이 Degraded가 된다. 전송이 막혔다는 신호로 쓰며, 로그는 버퍼에 쌓인다.
  같은 이유로 log VM이 멈춘 동안 `rollout restart`를 하면 첫 Pod가 Ready가 되지 않아 롤아웃이 노드 하나에서 멈춘다. 재시작은 log VM이 정상일 때 한다.
- 공식 이미지는 distroless라 `exec`로 shell을 쓸 수 없다. health를 직접 보려면 server VM에서 `port-forward`로 연다.

Kibana(`https://kibana.orbit-labs.space`, Tailscale)의 데이터 뷰 `orbit-k8s`에서 `host.name`, `kubernetes.namespace_name`, `kubernetes.pod_name`별로 로그가 보여야 한다.

네트워크 경로는 Hubble UI(`https://hubble.orbit-labs.space`)에서 `fluent-bit` namespace → `10.10.30.1:9200` 흐름으로 볼 수 있다. log VM 방화벽에서 막힌 것은 Cilium이 보지 못하고 응답 없는 흐름으로만 보인다.

## 지표

Prometheus agent의 `fluent-bit` job이 파드마다 `:2020/api/v2/metrics/prometheus`를 5초마다 긁어 metric VM으로 보낸다([monitoring.md](monitoring.md)).
라벨은 `cluster`, `node`, `pod`이고, 플러그인은 `name`(`tail.0` 입력, `es.0` 출력, `storage_backlog.1` 재시작 때 남은 버퍼 읽기)으로 나뉜다.

전송이 막혀도 파드는 Ready로 남을 수 있다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)). 아래로 본다.

```promql
# 수집 대상이 살아 있는지 (클러스터마다 3)
count by (cluster) (up{job="fluent-bit"} == 1)
# 재시도: log VM이 정상인데 계속 오르면 전송이 막힌 것
sum by (cluster, node) (rate(fluentbit_output_retries_total{name="es.0"}[5m]))
sum by (cluster, node) (increase(fluentbit_output_errors_total{name="es.0"}[15m]))
# Fluent Bit이 남긴 warn·error 로그 수. #82는 warn으로만 드러났다
sum by (cluster, node, message_type) (increase(fluentbit_logger_logs_total{message_type=~"warn|error"}[15m]))
# 노드 디스크 버퍼의 청크 수. 평소 몇 개이고, 계속 늘면 보내는 속도가 읽는 속도를 못 따라간다
max by (cluster, node) (fluentbit_storage_fs_chunks)
# 보낸 레코드 수
sum by (cluster) (rate(fluentbit_output_proc_records_total{name="es.0"}[5m]))
# 출력이 버린 레코드 (0이어야 한다)
sum by (cluster, node) (increase(fluentbit_output_dropped_records_total{name="es.0"}[1h]))
```

- `fluentbit_output_retries_failed_total`은 재시도를 포기한 배치 수다. `Retry_Limit no_limits`라 포기하지 않으므로 항상 0이다. 전송 실패는 위 재시도·오류로 본다.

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
3. 환경 변수는 Pod가 시작할 때만 읽으므로 클러스터마다 DaemonSet을 재시작한다. log VM 계정 비밀번호가 먼저 바뀌어 있어야 새 Pod가 Ready가 된다.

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
| 설정 문법 | 렌더된 `fluent-bit.conf`로 `fluent-bit:5.1.5`(같은 digest, amd64) `--dry-run` → `configuration test is successful`. `Buffer_Size False` 추가 뒤 다시 실행해 같은 결과 |
| 지표 ([#87](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/87)) | 같은 이미지를 렌더된 설정으로 띄워(출력 Host만 `127.0.0.1`) `/api/v2/metrics/prometheus` 88줄·50종 확인. `prometheus.yml`은 같은 Prometheus 이미지(v3.13.5)에서 `promtool check config --agent` 성공 |
| CA | astra 원본과 SHA-256 같음. astra에서 이 CA로 `10.10.30.1:9200` 서버 인증서 검증 `Verify return code: 0 (ok)` |

## 배포 후 확인 (2026-12-04)

| 항목 | 결과 |
| --- | --- |
| Application `fluent-bit`, `external-secrets-vault` | 4개 클러스터 모두 Synced / Healthy |
| ExternalSecret `fluent-bit-elasticsearch` | 4개 클러스터 모두 `SecretSynced`, Ready True. Secret 키는 `password`만 |
| DaemonSet | 클러스터마다 3/3, Pod 12개 1/1 Running, 재시작 0 |
| 전송 | Pod 12개 중 7개에서 전송 실패 경고가 반복(`cannot increase buffer`·`http_do=-1`·`failed to flush chunk`를 합친 줄 수 57~540). ota-main-2에서 원인 줄 `cannot increase buffer: current=512000 requested=544768 max=512000` → `http_do=-1`을 확인. 첫 배포에서 노드에 남은 로그를 몰아 읽은 큰 청크의 응답이 기본 응답 버퍼(512KB)를 넘었다. `Buffer_Size False`로 고친다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)) |

#82 배포 뒤 경고 해소, Kibana 조회, log VM 중단 후 재전송은 실행한 뒤 기록한다.
