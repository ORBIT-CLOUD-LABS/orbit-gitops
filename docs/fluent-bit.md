# 클러스터 로그 수집 (Fluent Bit)

작업: [#79](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/79). 재설계 전 단일 클러스터 기준 [#46](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/46)을 대체한다.
노드 journald·Kubernetes 이벤트·`cluster` 필드: [#88](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/88). CDN Edge Nginx 파싱: [#89](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/89).

클러스터 4개(`ota-main`, `ota-sub`, `cdn-main`, `cdn-sub`)에서 Fluent Bit이 로그를 log VM의 Elasticsearch로 보낸다.
노드마다 DaemonSet(`fluent-bit`)이 Pod 로그와 노드 journald를, 클러스터마다 Deployment 1개(`fluent-bit-events`)가 Kubernetes 이벤트를 보낸다. 저장·보관·화면(Kibana)은 log VM이 맡고, 클러스터 안에는 로그를 저장하지 않는다.
보내는 곳·계정·인덱스·필드는 orbit-infrastructure `docs/efk.md`("orbit-gitops#46에 필요한 값", "필드")를 따른다.

## 구성

| 항목 | 값 |
| --- | --- |
| namespace | `fluent-bit` (orbit-infrastructure argocd role이 만들고 `orbit-k3s-addons` 프로젝트에 허용) |
| Application | `clusters/common/fluent-bit/`의 `fluent-bit`(Pod 로그·journald), `fluent-bit-events`(이벤트). 모든 클러스터 같음. 각 클러스터 `apps/kustomization.yaml`이 포함하고, `fluent-bit`의 chart 밖 리소스 경로만 자기 overlay로 바꾼다(patch) |
| chart | `fluent/fluent-bit` **0.58.4** (`https://fluent.github.io/helm-charts`). values `addons/fluent-bit/values.yaml`(DaemonSet), `addons/fluent-bit/events-values.yaml`(Deployment 1개, `Recreate`) |
| 이미지 | `docker.io/fluent/fluent-bit:5.1.5@sha256:25435e66…` (호스트 Fluent Bit과 같은 버전) |
| chart 밖 리소스 | `addons/fluent-bit/<클러스터>/` overlay = `base/`(CA ConfigMap `fluent-bit-efk-ca`, ExternalSecret `fluent-bit-elasticsearch`) + ConfigMap `fluent-bit-cluster`(`name`=클러스터 이름, 해시 없음). `fluent-bit-events`도 이 세 개를 같이 쓴다 |
| 리소스 | DaemonSet 요청 100m / 128Mi (orbit `docs/infrastructure.md` 권장), 상한 500m / 256Mi. 이벤트 요청 50m / 64Mi, 상한 200m / 128Mi |
| 배치 | DaemonSet은 노드마다 1개. 모든 노드가 control-plane 라벨만 있고 taint가 없어 toleration을 두지 않는다. 이벤트는 클러스터당 1개(노드마다 두면 같은 이벤트가 3번 저장된다) |
| 권한 | ClusterRole `fluent-bit`: `namespaces`·`pods` get/list/watch (kubernetes 필터의 메타데이터 조회). `fluent-bit-events`: 여기에 `events` |

## 보내는 곳

| 항목 | 값 |
| --- | --- |
| 주소 | `https://10.10.30.1:9200` (log VM) |
| TLS | CA `ORBIT EFK CA`로 서버 인증서와 주소(IP SAN `10.10.30.1`)까지 검증. CA는 공개 인증서이고 astra `/etc/fluent-bit/efk-ca.crt`와 같다. 만료 2036-11-17 |
| 계정 | `fluentbit_k8s` (`orbit-k8s-*`, `orbit-host-*` 문서 생성만) |
| 비밀번호 | Vault `secret/orbit/k3s/fluent-bit`의 `password` → ESO → Secret `fluent-bit/fluent-bit-elasticsearch` → 환경 변수 `ELASTICSEARCH_PASSWORD` |
| 인덱스 | Pod 로그·이벤트 `orbit-k8s-YYYY.MM.DD`, 노드 journald `orbit-host-YYYY.MM.DD` (날짜는 UTC). 템플릿·ILM(30일)은 log VM이 관리. 출력은 인덱스와 버퍼 상한만 다르고 옵션이 같다 |
| 출발지 | Pod에서 나가는 패킷은 노드 주소로 바뀐다(Cilium 기본). log 방화벽은 클러스터 VM의 9200을 받는다 |

- 쓰기 계정은 문서 생성(`create`)만 할 수 있다. `Generate_ID On`이라 같은 로그를 다시 보내도 같은 ID가 되어 409로 끝나고 중복 저장되지 않는다.
  ID는 레코드 전체로 만들어지므로, 입력에서 파일 위치(`offset`)를 붙여 같은 ms에 같은 내용이 반복된 줄도 서로 다른 문서로 저장한다.
- `_bulk` 응답은 크기 제한 없이 끝까지 읽는다(`Buffer_Size False`). 응답에는 레코드마다 결과가 들어가 청크(약 2MB)에 비례해 커진다.
  기본 512KB로 두면 큰 청크의 응답을 다 읽지 못해 실패로 처리하고, 다시 보내도 같은 청크라 응답 크기가 줄지 않아 끝없이 재시도된다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)).
- ExternalSecret·cluster ConfigMap과 Pod는 순서 없이 만들어진다(`fluent-bit-events`는 다른 Application이 만든 것을 쓴다). Secret·ConfigMap이 생기기 전에는 Pod가 `CreateContainerConfigError`로 기다리다가 kubelet 재시도로 스스로 뜬다.
  sync-wave로 순서를 두면 ExternalSecret이 잠깐 Degraded일 때(Store 허용 namespace 반영 전 등) Sync 전체가 실패하고 같은 커밋으로는 다시 돌지 않아 두지 않았다.

## 수집 범위

| 출처 | 수집 | 비고 |
| --- | --- | --- |
| Pod 로그 → `orbit-k8s` | `/var/log/containers/*.log` 전체 namespace (cri 형식) | `fluent-bit` namespace(자기 로그)는 뺀다. 출력 오류가 다시 수집돼 늘어나는 것을 막는다 |
| CDN Edge Nginx (Pod 로그 중) | namespace `cdn`의 `edge` 컨테이너만 파싱. 접근 로그(stdout JSON)와 오류 로그(stderr) | [CDN Edge 로그](#cdn-edge-로그). `exporter` 사이드카와 다른 Pod는 파싱하지 않는다 |
| orbit-server (Pod 로그 중) | namespace `ota`의 `orbit-server` 컨테이너만 파싱. ECS JSON(stdout) | [orbit-server 로그](#orbit-server-로그). 캠페인 대시보드 등 다른 컨테이너는 파싱하지 않는다 |
| 노드 journald → `orbit-host` | `/var/log/journal`. unit `k3s`, `keepalived`(API VIP), `ssh`, `prometheus-node-exporter`, 식별자 `sshd`·`sudo`, 커널 warning(PRIORITY 4) 이상 | 호스트 Fluent Bit(orbit-infrastructure `roles/fluent_bit`)과 같은 방식. 처음 시작할 때 이전 기록은 읽지 않는다 |
| Kubernetes 이벤트 → `orbit-k8s` | API 서버 watch (`kubernetes_events`) | 최근 1시간(`kube_retention_time`)보다 오래된 이벤트는 읽지 않는다 |

모든 문서에 `cluster`(클러스터 이름)가 붙는다.

| 필드 | 내용 |
| --- | --- |
| `message` | 컨테이너 원문(`log`), journald `MESSAGE`, 이벤트 내용 |
| `cluster` | 클러스터 이름 (`ota-main` 등). 클러스터별 ConfigMap `fluent-bit-cluster` |
| `host.name` | 노드 이름 (`ota-main-1` 등). Pod 로그·journald |
| `stream` | `stdout`, `stderr` (Pod 로그) |
| `kubernetes.namespace_name`, `pod_name`, `container_name`, `host`, `labels` | kubernetes 필터가 붙인다. annotation은 붙이지 않는다. 이벤트는 `namespace_name`만 |
| `systemd.unit`, `syslog.identifier`, `syslog.priority` | journald `_SYSTEMD_UNIT`, `SYSLOG_IDENTIFIER`, `PRIORITY` |
| `level` (journald) | 로그 레벨 `debug`·`info`·`warn`·`error`. [journald 로그 레벨](#journald-로그-레벨) |
| `kubernetes.event.reason`, `type`, `count`, `involved_object.kind`·`name`, `reporting_component` | 이벤트. `reporting_component`는 `reportingComponent`, 비어 있으면 `source.component` |
| `parsed.nginx.*`, `level` | CDN Edge Nginx. [CDN Edge 로그](#cdn-edge-로그) |
| `parsed.server.*`, `level` | orbit-server. [orbit-server 로그](#orbit-server-로그) |

인덱스 템플릿이 `dynamic: false`라 위 필드만 검색·집계할 수 있고, 나머지는 `_source`에만 남는다.
journald와 이벤트는 템플릿에 있는 필드만 남기고 보낸다(`_PID`, `managedFields` 등은 버림).
`cluster`·`kubernetes.event.*`·`parsed.nginx.*`(#89에서 추가한 6개 포함)는 템플릿 변경(orbit-infrastructure#147, #153) 뒤 만들어진 인덱스(`*-2026.12.05`)부터 검색된다.

### journald 로그 레벨

노드 journald 문서에 Lua(`values.yaml`의 `luaScripts.log_level.lua`)가 `level`을 넣는다(#125). k3s·keepalived는 오류도 journald 우선순위 6(info)으로 남기고 레벨은 본문에만 적어서, 우선순위만으로는 경고·오류를 가를 수 없다. 호스트 Fluent Bit(orbit-infrastructure `ansible/roles/fluent_bit/files/log_level.lua`, orbit-infrastructure#187)과 같은 스크립트라 고칠 때 같이 고친다. 규칙과 예는 orbit-infrastructure `docs/efk.md`의 로그 레벨 절에 있다.

| 순서 | 출처 | 예 |
| --- | --- | --- |
| 1 | 본문 첫머리 klog 머리글자 | `E1209 17:53:28.597984 ...` → `error` |
| 2 | 본문 첫머리 `[WARN]`, `WARNING:` | |
| 3 | 본문 안 logfmt `level=` 또는 JSON `"level":` 중 먼저 나오는 쪽 | k3s `level=error`, etcd `"level":"warn"` |
| 4 | `syslog.priority` | 0~3 `error`, 4 `warn`, 5·6 `info`, 7 `debug` (커널, sshd, sudo, keepalived) |

- `warning`은 `warn`, `fatal`·`panic`·`crit`·`err` 등은 `error`로 맞춘다. 알 수 없는 값은 다음 순서로 넘어간다.
- 배포한 뒤 들어온 문서부터 `level`이 있다. Pod 로그(`orbit-k8s`)의 `level` 처리(CDN Edge, orbit-server)는 그대로다.

알림은 metric VM의 Grafana가 맡는다. 규칙 `Fluent Bit 전송 실패`가 아래 [지표](#지표)의 출력 오류와 재시도 실패를 본다(orbit-infrastructure `ansible/roles/lgtm/files/grafana-alerting/orbit-log-rules.yml`).

## CDN Edge 로그

orbit-cdn-edge `nginx/nginx.conf`의 접근 로그(`log_format edge escape=json`, stdout)와 오류 로그(`error_log /dev/stderr warn`)를
`values.yaml`의 파서(`edge_access`, `nginx_error`)와 Lua(`luaScripts.edge_nginx.lua`)로 바꾼다. 대상은 태그로 고른다(`*_cdn_edge-*.log`).

| 필드 | 타입 | 내용 |
| --- | --- | --- |
| `parsed.nginx.status`, `bytes` | long | 상태 코드, 응답 본문 크기(`$body_bytes_sent`) |
| `parsed.nginx.cache` | keyword | `$upstream_cache_status` (`HIT`, `MISS` 등). 캐시를 거치지 않은 요청은 없음 |
| `parsed.nginx.reason` | keyword | 거부·실패 이유 (`signature`, `expired`, `revoked`(차단 목록), `unknown_kid`, `method`, `origin_not_found`). 정상 요청은 없음 |
| `parsed.nginx.edge_id`, `method`, `path` | keyword | Edge ID, 요청 방식, 요청 경로(`$uri`) |
| `parsed.nginx.request_time` | float | 요청 처리 시간(초) |
| `parsed.nginx.upstream_status` | keyword | Origin 응답 코드. 재시도 때 `502, 200`처럼 한 문자열. 캐시 HIT는 없음 |
| `level` | keyword | 접근 로그: 5xx `error`, 4xx `warn`, 나머지 `info`. 오류 로그: Nginx 레벨(`warn`, `error` 이상은 `error`) |

- JSON의 나머지 필드(`remote_addr`, `forwarded_for`, `kid`, `range`, `upstream_response_time`, `user_agent`)도 `parsed.nginx.*`로 옮기지만 템플릿에 없어 `_source`에만 남는다.
- 빈 값과 `-`는 필드를 넣지 않는다. 빈 문자열도 집계에 값으로 잡히기 때문이다. `time`(로그 시각과 같음), `pod`(`kubernetes.pod_name`과 같음)는 버린다.
- `message`에는 원문을 그대로 둔다. 파서가 맞지 않는 줄(시작 메시지 등)은 그대로 보낸다.
- `log_format`이 바뀌면(orbit-cdn-edge) Lua의 `access_keys` 목록과 템플릿(orbit-infrastructure `docs/efk.md`)을 함께 맞춘다.

## orbit-server 로그

orbit-server가 Spring Boot ECS 형식(`logging.structured.format.console: ecs`)으로 찍은 JSON 한 줄을
`values.yaml`의 파서(`server_ecs`)와 Lua(`luaScripts.server_ecs.lua`)로 바꾼다. 대상은 태그로 고른다(`*_ota_orbit-server-*.log`).

| 필드 | 타입 | 내용 |
| --- | --- | --- |
| `parsed.server.request_id`, `http_method`, `route` | keyword | MDC `requestId`, `method`, `path`(라우트 패턴). 요청 밖 로그(스케줄러 등)는 없음 |
| `parsed.server.logger`, `thread` | keyword | `log.logger`, `process.thread.name` |
| `parsed.server.vehicle_id`, `campaign_id`, `artifact_id`, `edge_id` | keyword | 서비스 로그의 key-value (`vehicleId` 등을 snake_case로) |
| `parsed.server.error_type`, `error_message` | keyword, match_only_text | `error.type`, `error.message` |
| `level` | keyword | `log.level`을 소문자로 (`TRACE`·`DEBUG`는 `debug`, `FATAL`은 `error`) |
| `message` | match_only_text | JSON의 `message`(로그 문장). 예외가 있으면 뒤에 `error.stack_trace`를 붙인다 |

- 원문 JSON은 남기지 않는다. JSON 안에 `message`가 있어 파서가 원문 키 대신 그 값을 남긴다(`Preserve_Key Off`).
- `@timestamp`(로그 시각과 같음), `service.*`, `ecs.version`, `process.pid`는 버린다. 시각은 cri 로그 시각을 쓴다.
- 위에 없는 MDC·key-value도 `parsed.server.*`(snake_case)로 옮기지만 템플릿에 없어 `_source`에만 남는다. 빈 값과 `-`는 넣지 않는다.
- JSON이 아닌 줄(JVM 시작 메시지 등)과 ECS로 바꾸기 전 텍스트 로그는 파서가 맞지 않아 원문 그대로 보낸다.
- 새 key-value를 검색하려면 템플릿(orbit-infrastructure `docs/efk.md`)에 필드를 더한다.

## 버퍼와 읽기 위치

| 항목 | 값 |
| --- | --- |
| 위치 | 노드 hostPath `/var/fluent-bit` (`DirectoryOrCreate`). Pod가 다시 만들어져도 남는다 |
| 읽기 위치 | Pod 로그 `/var/fluent-bit/tail-containers.db`. DB에 있는 파일은 저장한 위치부터, 시작할 때 DB에 없는 파일은 처음부터 읽는다(`Read_from_Head On`). Fluent Bit이 멈춘 동안 새로 생긴 컨테이너의 시작 로그도 보낸다 |
| journald 읽기 위치 | `/var/fluent-bit/journal.db`. 처음 시작할 때는 끝부터(`Read_From_Tail On`), 이후에는 DB 위치부터 |
| 첫 배포 | 노드에 남은 컨테이너 로그(kubelet 회전 범위)를 한 번 다 읽어 보낸다. 로그 시각 기준 날짜 인덱스로 들어가고, ILM은 인덱스를 만든 날부터 30일을 센다 |
| 파일 버퍼 | `/var/fluent-bit/storage`. 노드당 상한 Pod 로그 1G, journald 256M(`storage.total_limit_size`). 상한에 닿으면 오래된 청크부터 버린다 |
| 이벤트 | `emptyDir`(512Mi)에 읽기 위치 DB와 버퍼. Pod가 다시 만들어지면 최근 1시간 이벤트를 다시 읽지만 같은 레코드라 `Generate_ID`로 중복 저장되지 않는다. 버퍼 상한 256M |
| 재시도 | 제한 없음(`Retry_Limit no_limits`) |
| 메모리 | 메모리에 올리는 청크 32개(`storage.max_chunks_up`, 청크 약 2MB). 기본 128이면 재전송 때 메모리 상한 256Mi를 넘을 수 있다 |

log VM이 멈추면 로그는 노드 디스크에 쌓였다가 돌아온 뒤 다시 보내진다. 컨테이너 로그 파일 자체가 회전돼 사라지기 전까지는 읽기 위치 DB로 이어 읽는다.

## 확인

```bash
# 클러스터마다 server VM 개인 계정에서 (10.10.41.1, 10.10.42.1, 10.10.51.1, 10.10.52.1)
sudo k3s kubectl -n argocd get application fluent-bit fluent-bit-events                  # Synced / Healthy
sudo k3s kubectl -n fluent-bit get externalsecret,configmap,daemonset,deployment,pod -o wide   # ExternalSecret Ready, DaemonSet 3/3, Deployment 1/1
sudo k3s kubectl -n fluent-bit get secret fluent-bit-elasticsearch \
  -o go-template='{{range $k, $v := .data}}{{$k}}{{"\n"}}{{end}}'           # 키 이름(password)만 출력
# Pod마다 (logs ds/는 Pod 하나만 본다). 전송 실패는 warn으로만 남는다
for p in $(sudo k3s kubectl -n fluent-bit get pod -o name); do
  echo "== $p"; sudo k3s kubectl -n fluent-bit logs $p --tail=200 | grep -iE 'error|warn' | tail -3
done
```

- `failed to flush chunk ..., retry in N seconds`는 해당 청크를 나중에 다시 보낸다는 뜻이다. log VM이 정상인데 같은 경고가 계속 나면 원인 줄(`http_do=-1`, `cannot increase buffer` 등)을 함께 본다.

- Pod Ready는 readiness probe(`/api/v2/health`, 포트 2020)가 통과했다는 뜻이다. `Health_Check On`이라 출력 오류·재시도가 쌓이면 Ready가 풀린다.
  그래서 log VM이 멈추면 Pod가 NotReady, `fluent-bit`·`fluent-bit-events` Application이 Degraded가 된다. 전송이 막혔다는 신호로 쓰며, 로그는 버퍼에 쌓인다.
  같은 이유로 log VM이 멈춘 동안 `rollout restart`를 하면 첫 Pod가 Ready가 되지 않아 롤아웃이 노드 하나에서 멈춘다. 재시작은 log VM이 정상일 때 한다.
- 공식 이미지는 distroless라 `exec`로 shell을 쓸 수 없다. health를 직접 보려면 server VM에서 `port-forward`로 연다.

Kibana(`https://kibana.orbit-labs.space`, Tailscale)에서 아래가 보여야 한다.

- 데이터 뷰 `orbit-k8s`: `cluster`, `host.name`, `kubernetes.namespace_name`, `kubernetes.pod_name`별 Pod 로그. 이벤트는 KQL `kubernetes.event.reason:*`, Pod 로그만은 `NOT kubernetes.event.reason:*`
- 데이터 뷰 `orbit-host`: `cluster:*`로 클러스터 노드 journald만(호스트 Fluent Bit 문서에는 `cluster`가 없다), `systemd.unit`별

네트워크 경로는 Hubble UI(`https://hubble.orbit-labs.space`)에서 `fluent-bit` namespace → `10.10.30.1:9200` 흐름으로 볼 수 있다. log VM 방화벽에서 막힌 것은 Cilium이 보지 못하고 응답 없는 흐름으로만 보인다.

## 지표

Prometheus agent의 `fluent-bit` job이 파드마다 `:2020/api/v2/metrics/prometheus`를 5초마다 긁어 metric VM으로 보낸다([monitoring.md](monitoring.md)).
라벨은 `cluster`, `node`, `pod`이고, 플러그인은 `name`으로 나뉜다.
DaemonSet은 입력 `tail.0`(Pod 로그)·`systemd.1`(journald)·`storage_backlog.2`(재시작 때 남은 버퍼 읽기), 출력 `es.0`(orbit-k8s)·`es.1`(orbit-host)이고,
이벤트 Pod는 입력 `kubernetes_events.0`, 출력 `es.0`이다. 이벤트 Pod도 같은 라벨·포트 이름이라 같은 job이 함께 수집한다.

전송이 막혀도 파드는 Ready로 남을 수 있다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)). 아래로 본다.

```promql
# 수집 대상이 살아 있는지 (클러스터마다 4 = DaemonSet 3 + 이벤트 1)
count by (cluster) (up{job="fluent-bit"} == 1)
# 재시도: log VM이 정상인데 계속 오르면 전송이 막힌 것
sum by (cluster, pod, name) (rate(fluentbit_output_retries_total[5m]))
sum by (cluster, pod, name) (increase(fluentbit_output_errors_total[15m]))
# Fluent Bit이 남긴 warn·error 로그 수. #82는 warn으로만 드러났다
sum by (cluster, node, message_type) (increase(fluentbit_logger_logs_total{message_type=~"warn|error"}[15m]))
# 노드 디스크 버퍼의 청크 수. 평소 몇 개이고, 계속 늘면 보내는 속도가 읽는 속도를 못 따라간다
max by (cluster, node) (fluentbit_storage_fs_chunks)
# 입력별로 읽은 레코드 수 (journald 양은 systemd.1)
sum by (cluster, name) (rate(fluentbit_input_records_total{name=~"tail.0|systemd.1|kubernetes_events.0"}[5m]))
# 출력별 보낸 레코드 수
sum by (cluster, pod, name) (rate(fluentbit_output_proc_records_total[5m]))
# 출력이 버린 레코드 (0이어야 한다)
sum by (cluster, pod, name) (increase(fluentbit_output_dropped_records_total[1h]))
```

- `fluentbit_output_retries_failed_total`은 재시도를 포기한 배치 수다. `Retry_Limit no_limits`라 포기하지 않으므로 항상 0이다. 전송 실패는 위 재시도·오류로 본다.

## 리소스 조정

상한(DaemonSet 500m / 256Mi, 이벤트 200m / 128Mi)은 추정값이다. 배포 후 1주쯤 metric VM의 Prometheus에서 실제 사용량을 보고 조정한다.

```promql
max by (cluster, pod) (container_memory_working_set_bytes{namespace="fluent-bit", container="fluent-bit"})
sum by (cluster, pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="fluent-bit"}[5m]))
```

working set이 요청(128Mi)을 자주 넘으면 요청을 올린다. 노드 메모리가 부족할 때 kubelet은 요청보다 많이 쓰는 Pod부터 쫓아내기 때문이다.

## 비밀번호 변경

1. Vault `secret/orbit/k3s/fluent-bit`의 `password`를 바꾸고 log VM 계정에 반영한다(orbit-infrastructure `docs/efk.md` 계정 절).
2. ESO가 1분 안에 Secret을 갱신한다.
3. 환경 변수는 Pod가 시작할 때만 읽으므로 클러스터마다 DaemonSet과 이벤트 Deployment를 재시작한다. log VM 계정 비밀번호가 먼저 바뀌어 있어야 새 Pod가 Ready가 된다.

```bash
sudo k3s kubectl -n fluent-bit rollout restart daemonset/fluent-bit deployment/fluent-bit-events
```

## 버전 올리기

chart 버전(`clusters/common/fluent-bit/fluent-bit.yaml`, `fluent-bit-events.yaml`의 `targetRevision`)과 `values.yaml`, `events-values.yaml`의 이미지 `tag`·`digest`를 함께 바꾼다.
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
| journald·이벤트·cluster ([#88](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/88)) | `kubectl kustomize addons/fluent-bit/<클러스터>`·`clusters/<클러스터>/apps` 성공(Application 경로가 각 overlay로 바뀜), `helm template`·`lint`·`kubeconform` 두 values 모두 성공, `--dry-run` 성공. 출력만 stdout으로 바꾼 사본으로 실행: Pod 로그에 `cluster`, 예시 journal 6건 중 대상 4건만(cron·커널 PRIORITY 6 버림) 템플릿 필드로, 예시 이벤트 2건이 `kubernetes.event.*`로(빈 `reportingComponent`는 `source.component`) 나옴. 지표 DaemonSet 116줄, 이벤트 93줄 |
| CDN Edge 파싱 ([#89](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/89), 2026-12-07) | `helm template`·`lint`·`kubeconform` 성공(Lua ConfigMap 포함 7개), Lua 스크립트를 마운트한 `--dry-run` 성공. 예시 로그 실행: 200 HIT·403 `signature`·502 MISS(`upstream_status: "502, 502"`)가 `parsed.nginx.*`와 `level` info·warn·error로, 빈 값·`-`는 빠짐. 오류 로그 `[warn]`·`[error]`는 `level`만. 시작 메시지·`exporter` 로그·다른 namespace JSON은 그대로 |
| journald 로그 레벨 ([#125](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/125), 2026-12-11) | `helm template`·`lint`·`kubeconform`(7개 Valid), 4개 overlay `kubectl kustomize` 성공. 렌더 전후 차이는 Lua ConfigMap 항목, `node.journal` Lua 필터, `Allowlist_key level`뿐. Lua를 마운트한 `--dry-run` 성공. 렌더된 `node.*` 필터 4개만 떼어 운영 견본 75건(k3s logfmt, etcd JSON, klog I·W·E, keepalived, sshd, sudo, 커널)을 넣어 실행: 74건이 기대 레벨로, 커널 우선순위 6은 기존대로 버려짐. 남은 필드는 템플릿 필드와 `level`뿐 |
| CA | astra 원본과 SHA-256 같음. astra에서 이 CA로 `10.10.30.1:9200` 서버 인증서 검증 `Verify return code: 0 (ok)` |

## 배포 후 확인 (2026-12-04)

| 항목 | 결과 |
| --- | --- |
| Application `fluent-bit`, `external-secrets-vault` | 4개 클러스터 모두 Synced / Healthy |
| ExternalSecret `fluent-bit-elasticsearch` | 4개 클러스터 모두 `SecretSynced`, Ready True. Secret 키는 `password`만 |
| DaemonSet | 클러스터마다 3/3, Pod 12개 1/1 Running, 재시작 0 |
| 전송 | Pod 12개 중 7개에서 전송 실패 경고가 반복(`cannot increase buffer`·`http_do=-1`·`failed to flush chunk`를 합친 줄 수 57~540). ota-main-2에서 원인 줄 `cannot increase buffer: current=512000 requested=544768 max=512000` → `http_do=-1`을 확인. 첫 배포에서 노드에 남은 로그를 몰아 읽은 큰 청크의 응답이 기본 응답 버퍼(512KB)를 넘었다. `Buffer_Size False`로 고친다([#82](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/82)) |

#82 배포 뒤 경고 해소, Kibana 조회, log VM 중단 후 재전송은 실행한 뒤 기록한다.
