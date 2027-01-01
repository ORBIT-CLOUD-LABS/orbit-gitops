# CDN Edge (cdn/)

CDN Main·Sub 클러스터의 Edge 선언. 이미지와 nginx 설정은 [orbit-cdn-edge](https://github.com/ORBIT-CLOUD-LABS/orbit-cdn-edge) 저장소에 있고, 이 저장소는 배치와 값만 정한다.

## 구조

| 위치 | 내용 |
| --- | --- |
| `cdn/base` | Edge Deployment·Service(서울·대전·부산), Ingress, ExternalSecret, 설정(ConfigMap), 이미지 줄 |
| `cdn/main` | CDN Main. Edge마다 파드 2개 고정(HPA 없음), Edge마다 PDB `minAvailable: 1` |
| `cdn/sub` | CDN Sub. Edge마다 CPU HPA로 파드 1~3개, Edge마다 PDB `minAvailable: 1` |
| `clusters/cdn-main/apps/cdn-edge.yaml` | Argo CD Application `cdn-edge` → `cdn/main`, namespace `cdn` |
| `clusters/cdn-sub/apps/cdn-edge.yaml` | Argo CD Application `cdn-edge` → `cdn/sub`, namespace `cdn` |

- Edge마다 Deployment와 다운로드용 Service(`edge-<지역>`)를 둔다. 이름과 앞 경로는 `ota/base/cdn-edges.yaml`의 `id`·`base-url`과 같아야 한다.
- CDN Sub의 `cdn` namespace는 ExternalSecret에서 `orbit-vault`를 사용할 수 있다. 허용 목록은 `addons/external-secrets/cdn-sub/kustomization.yaml`에서 관리한다.

## 요청 경로

```
차량 ─▶ rp-core(TLS) ─▶ rp-cdn ─▶ CDN Main Traefik :30080 (Main이 응답하지 않으면 CDN Sub)
      ─▶ Ingress cdn.orbit-labs.space /<seoul|daejeon|busan> ─▶ Service edge-<지역> ─▶ Edge nginx :8080
```

- Traefik은 앞 경로(`/seoul`)를 떼지 않는다. Edge nginx가 떼고 URL 서명을 검증한다.
  Argo CD 업무 프로젝트(`orbit-k3s-workloads`)가 Traefik CRD(Middleware)를 허용하지 않아서다.
- Ingress `Prefix`는 경로 단위로 맞추므로 `/seoul-other`는 `/seoul`에 걸리지 않는다.
- OTA 서버 헬스체크는 `https://cdn.orbit-labs.space/<지역>/healthz`, Pod readiness·liveness는 `/<지역>/healthz`.
- 헬스체크 경로(`/seoul/healthz`, Exact)는 Ingress에서 전용 Service `edge-seoul-health`(대상은 같은 Pod)로 보낸다. Traefik 지표의 서비스 이름(`cdn-edge-seoul-health-http@kubernetes`)으로 골라 Grafana 입구 요청에서 뺀다. Edge를 더하면 `edge-<이름>-health` Service와 경로를 같이 둔다.

## 값

| 항목 | 값 | 어디 |
| --- | --- | --- |
| 이미지 | `ghcr.io/orbit-cloud-labs/orbit-cdn-edge:<버전>@sha256:…`. 첫 릴리스만 손으로, 그 뒤는 릴리스 봇 배포 PR | `cdn/base/kustomization.yaml` |
| 서명 키 | `CDN_URL_SIGNING_KEY_ID`, `CDN_URL_SIGNING_SECRET` (서버와 같은 값) | Vault `secret/orbit/k3s/cdn-url-signing` |
| Origin 엔드포인트 | `ORIGIN_ENDPOINT` (서버와 같은 S3 인터페이스 엔드포인트, path-style) | Vault `secret/orbit/k3s/orbit-server` |
| 차단 목록 | `EDGE_BLOCKLIST_URL=https://ota.orbit-labs.space/api/v1/internal/cdn/blocklist` | ConfigMap `cdn-edge-config` |
| 퍼지 목록 | `EDGE_PURGE_URL=https://ota.orbit-labs.space/api/v1/internal/cdn/purges` | ConfigMap `cdn-edge-config` |
| 차단 목록·퍼지 목록 토큰 | `CDN_EDGE_TOKEN` (서버와 같은 값, 32자 이상) | Vault `secret/orbit/k3s/cdn-edge` |
| 버킷, 캐시 | `ORIGIN_BUCKET=orbit-firmware-origin-prod`, `CACHE_MAX_SIZE=5g`(Pod마다, 자기가 맡은 조각만 저장), `CACHE_INACTIVE=7d`, `CACHE_VALID=7d` | ConfigMap `cdn-edge-config` |
| 캐시 디스크 | `emptyDir` `sizeLimit: 6Gi`. Pod가 다시 뜨면 비어서 시작 | `cdn/base/edge-<지역>.yaml` |
| 자원 | edge 250m~2 CPU(재시험 전 임시값), 512Mi~1Gi. exporter 10~100m, 16~64Mi | 같은 파일 |
| 실행 | root 아님(101), 루트 파일시스템 읽기 전용, 종료 대기 300초(받던 다운로드를 마침) | 같은 파일 |

캐시 설정을 바꾸면 생성되는 ConfigMap 이름이 바뀌어 Edge Pod가 교체된다. 새 Pod는 빈 캐시로 시작하므로 부하 시험 사이에 적용한다.

Secret 값이 바뀌어도 Pod는 다시 뜨지 않는다. 바꾼 뒤 `kubectl -n cdn rollout restart deploy` (namespace의 Edge 전부).

서울·대전·부산 Edge도 노드 장애로 파드 수가 줄어든 시간을 줄이기 위해 `not-ready`와 `unreachable`의 `NoExecute` taint를 30초간 허용한다. 노드 분산은 `ScheduleAnyway`를 사용한다. [장애 시험 기준](ota.md#노드-장애-시-파드-재배치)

## 조각 캐시

- Edge nginx가 `8080`에서 다운로드 요청을 검증하고 `SLICE_SIZE=10m` 단위로 나눈다. 조각을 담당하는 파드는 `8082`로 요청을 받아 캐시를 확인하고, 조각이 없으면 S3에 Range 요청을 보낸다.
- `EDGE_PEER_HOST`는 지역별 headless Service의 전체 DNS 이름(`edge-<지역>-peers.cdn.svc.cluster.local`)이다. DNS는 같은 클러스터·같은 지역의 Ready 파드 IP만 반환한다. `8082`는 피어 Service에서만 사용하고, 공개 다운로드와 헬스체크는 기존 Ingress와 `8080`을 사용한다. 캐시 상한은 파드당 `5g`다.
- 같은 Edge의 파드는 `SLICE_SIZE`가 모두 같아야 한다. 담당 파드를 고르는 방식과 파드가 바뀔 때의 동작은 orbit-cdn-edge README의 "조각 캐시"에 있다.

### 조각 캐시 배포 확인

1. 각 클러스터에서 Edge 파드 내부의 DNS 조회 결과를 지역별 Ready 파드 IP와 대조한다.
2. 빈 캐시에서 같은 펌웨어를 같은 지역의 여러 파드로 요청한다. 접근 로그의 조각 범위와 Origin 요청 기록을 비교해 정상 상태에서 S3 요청이 조각당 한 번인지, 받은 파일의 SHA-256이 원본과 일치하는지 확인한다.
3. 승인된 장애 시험에서 같은 지역에 Ready 파드가 둘 이상인 상태로 파드 하나를 중단한다. 다운로드가 완료되는지 확인하고, 20MB 기준 시험에서 노드 CPU와 softirq도 다시 측정한다.

## 다운로드 차단

- Edge가 5초마다 서버의 `GET /api/v1/internal/cdn/blocklist`를 `X-Cdn-Token`으로 부르고, 받은 경로를 `410`(`reason: revoked`)으로 막는다.
- 서버는 배포 중(ACTIVE)인 캠페인이 하나도 없는 파일의 경로를 준다. 캠페인을 멈추면 5초 안에 막히고, 재개하면 풀린다.
- 서버를 부르지 못하면 마지막으로 받은 목록을 그대로 쓴다. 동기화 결과는 Edge 표준 오류의 `"event":"blocklist_sync"` 줄로 본다.
- CDN 클러스터에서 `ota.orbit-labs.space`(서비스 입구 443)로 가는 길은 fw가 연다(orbit-infrastructure `docs/fw.md`).

## 캐시 퍼지

- 서버에서 펌웨어 파일을 지우면 그 경로가 퍼지 목록에 오른다. Edge가 `GET /api/v1/internal/cdn/purges`를 `X-Cdn-Token`으로 불러 그 경로의 캐시를 더 쓰지 않는다.
- 사람이 부르는 퍼지 API는 없다. 지운 버전을 같은 이름으로 다시 등록해도 Edge가 예전 파일을 주지 않게 하려고 둔다.
- 동작과 로그는 orbit-cdn-edge README, API 형식은 orbit `docs/api-spec.md` §4.7에 있다.

## 관측

- 지표: exporter 사이드카(9113) → 클러스터 Prometheus agent job `cdn-edge` ([monitoring.md](monitoring.md)).
- 접근 로그: Edge 표준 출력 JSON 한 줄 → Fluent Bit(클러스터 DaemonSet) → efk `orbit-k8s-*`. Fluent Bit이 `parsed.nginx.*`(`status`, `cache`, `reason`, `edge_id`, `method`, `path`, `request_time`, `upstream_status`, `bytes`)와 `level`로 풀어 보낸다([fluent-bit.md](fluent-bit.md#cdn-edge-로그)). 원문은 `message`에 그대로 있다.
- 오류 로그: Edge 표준 오류(Nginx `warn` 이상) → 같은 경로. `level`만 붙는다.
- Kibana 데이터 뷰 `orbit-k8s`에서 Edge 로그만: `kubernetes.namespace_name : cdn and kubernetes.container_name : edge`. 예시 KQL:
  - 캐시 결과: `parsed.nginx.cache : HIT` / `MISS`
  - 거부된 요청: `parsed.nginx.reason : *` (이유별로는 `parsed.nginx.reason : signature`)
  - 오류: `parsed.nginx.status >= 500` 또는 `level : error`
  - 느린 요청: `parsed.nginx.request_time > 1`
  - Origin 응답: Discover 왼쪽 필드 목록에서 `parsed.nginx.upstream_status` 값별 건수를 본다(재시도는 `502, 200`처럼 한 값으로 나온다)

## HPA 운영

- HPA는 CDN Sub에만 둔다. CDN Main은 노드 CPU가 패킷 처리로 먼저 차서 파드를 늘려도 처리량이 늘지 않고, 늘어난 파드는 빈 캐시로 시작해 Origin 요청만 늘리므로 Edge마다 2개로 고정한다.
- HPA의 초기 목표는 각 파드의 `edge` 컨테이너 CPU request 대비 평균 50%다. CPU가 낮은 상태에서 처리량이 떨어지면, 파드를 늘려 처리량이 개선되는지 확인한 뒤 동시 다운로드 수 등 다른 지표를 검토한다.
- CDN Sub에서 Edge에 Ready 파드가 1개만 있으면 PDB가 해당 파드의 퇴거를 막는다. 해당 노드를 점검하기 전에 영향을 받는 Edge의 HPA 최소 파드 수를 일시적으로 2개로 올리고 두 파드가 Ready인지 확인한다.

## 첫 배포 확인

```bash
kubectl -n cdn get deploy,pod,hpa,pdb,svc,ingress,externalsecret   # hpa는 CDN Sub에만 있다
for e in seoul daejeon busan; do curl -s -o /dev/null -w "$e %{http_code}\n" https://cdn.orbit-labs.space/$e/healthz; done   # 셋 다 200
```

실제 매니페스트의 `downloadUrl`(서울)로 두 번 받아 `X-Cache-Status`가 `MISS` → `HIT`, 받은 파일 sha256이 매니페스트 값과 같은지 본다.

### CDN Sub 직접 확인과 장애 전환 시험

1. CDN Sub에서 Argo CD `cdn-edge`가 `Synced`·`Healthy`인지 확인한다. `cdn` namespace에서 `ExternalSecret/cdn-edge-secret`이 `Ready=True`이고 서울·대전·부산 HPA가 CPU 지표를 읽는지 확인한다. 부하가 없을 때는 각 Deployment에 Ready 파드가 1개 있어야 한다.
2. Sub 입구에 닿는 내부 호스트에서 세 지역의 헬스체크가 모두 HTTP 200인지 확인한다.

   ```bash
   for edge in seoul daejeon busan; do
     curl -sS --connect-timeout 5 -o /dev/null -w "$edge %{http_code}\n" \
       -H 'Host: cdn.orbit-labs.space' "http://10.10.52.100:30080/$edge/healthz"
   done
   ```

3. 지역별로 유효한 매니페스트의 `downloadUrl`을 사용해 Sub로 직접 요청한다. HTTP 200과 파일의 SHA-256이 매니페스트 값과 일치하는지 확인한다. Origin S3 접근은 Sub 캐시에 없는 펌웨어를 받아 `X-Cache-Status: MISS`와 다운로드 성공을 함께 확인한다.

   ```bash
   # download_url에 확인할 지역의 유효한 downloadUrl을 넣는다.
   curl -fsS -D - --path-as-is -o firmware.bin \
     --connect-to 'cdn.orbit-labs.space:80:10.10.52.100:30080' \
     "http://${download_url#https://}" && sha256sum firmware.bin
   ```

4. CDN Sub Edge의 `blocklist_sync` 로그에서 OTA 서버 차단 목록 조회가 성공했는지 확인한다.
5. 부하가 없는 시험 시간에 Sub의 각 Edge가 파드 1개인 것을 확인하고, rp-cdn에서 Main 입구로 연결할 수 없는 상황을 만든다. 평소와 같은 공개 `downloadUrl`로 요청해 CDN Sub의 접근 로그에 요청이 남고, 404 없이 다운로드가 완료되며 파일의 SHA-256이 일치하는지 확인한다. 부하를 주는 장애 전환 시험에서는 HPA의 CPU 사용률, 증설 시점, 새 파드가 Ready가 되기 전의 다운로드 결과를 확인한다. 시험을 마친 뒤 Main 연결을 복구한다.
