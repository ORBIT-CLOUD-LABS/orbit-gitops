# CDN Edge (cdn/)

CDN Main·Sub 클러스터의 Edge 선언. 이미지와 nginx 설정은 [orbit-cdn-edge](https://github.com/ORBIT-CLOUD-LABS/orbit-cdn-edge) 저장소에 있고, 이 저장소는 배치와 값만 정한다.

## 구조

| 위치 | 내용 |
| --- | --- |
| `cdn/base` | Edge Deployment·Service(서울·대전·부산), Ingress, ExternalSecret, 설정(ConfigMap), 이미지 줄 |
| `cdn/main` | CDN Main. Edge마다 replica 2(HPA 없음), Edge마다 PDB `minAvailable: 1` |
| `clusters/cdn-main/apps/cdn-edge.yaml` | Argo CD Application `cdn-edge` → `cdn/main`, namespace `cdn` |

- Edge 하나 = Deployment·Service 하나(`edge-<지역>`). 이름과 앞 경로는 `ota/base/cdn-edges.yaml`의 `id`·`base-url`과 같아야 한다.
- CDN Sub(`cdn/sub`, replica 1 + HPA)는 나중에 더한다.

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
| 차단 목록 토큰 | `CDN_EDGE_TOKEN` (서버와 같은 값, 32자 이상) | Vault `secret/orbit/k3s/cdn-edge` |
| 버킷, 캐시 | `ORIGIN_BUCKET=orbit-firmware-origin-prod`, `CACHE_MAX_SIZE=5g`(Pod별 nginx 캐시), `CACHE_INACTIVE=7d`, `CACHE_VALID=7d` | ConfigMap `cdn-edge-config` |
| 캐시 디스크 | `emptyDir` `sizeLimit: 6Gi`. Pod가 다시 뜨면 비어서 시작 | `cdn/base/edge-<지역>.yaml` |
| 자원 (처음 값) | edge 100m~1 CPU, 128~256Mi. exporter 10~100m, 16~64Mi | 같은 파일 |
| 실행 | root 아님(101), 루트 파일시스템 읽기 전용, 종료 대기 300초(받던 다운로드를 마침) | 같은 파일 |

캐시 설정을 바꾸면 생성되는 ConfigMap 이름이 바뀌어 Edge Pod가 교체된다. 새 Pod는 빈 캐시로 시작하므로 부하 시험 사이에 적용한다.

Secret 값이 바뀌어도 Pod는 다시 뜨지 않는다. 바꾼 뒤 `kubectl -n cdn rollout restart deploy` (namespace의 Edge 전부).

서울·대전·부산 Edge도 노드 장애로 파드 수가 줄어든 시간을 줄이기 위해 `not-ready`와 `unreachable`의 `NoExecute` taint를 30초간 허용한다. 노드 분산은 `ScheduleAnyway`를 사용한다. [장애 시험 기준](ota.md#노드-장애-시-파드-재배치)

## 다운로드 차단

- Edge가 5초마다 서버의 `GET /api/v1/internal/cdn/blocklist`를 `X-Cdn-Token`으로 부르고, 받은 경로를 `410`(`reason: revoked`)으로 막는다.
- 서버는 배포 중(ACTIVE)인 캠페인이 하나도 없는 파일의 경로를 준다. 캠페인을 멈추면 5초 안에 막히고, 재개하면 풀린다.
- 서버를 부르지 못하면 마지막으로 받은 목록을 그대로 쓴다. 동기화 결과는 Edge 표준 오류의 `"event":"blocklist_sync"` 줄로 본다.
- CDN 클러스터에서 `ota.orbit-labs.space`(서비스 입구 443)로 가는 길은 fw가 연다(orbit-infrastructure `docs/fw.md`).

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

## 첫 배포 확인

```bash
kubectl -n cdn get deploy,pod,svc,ingress,externalsecret
for e in seoul daejeon busan; do curl -s -o /dev/null -w "$e %{http_code}\n" https://cdn.orbit-labs.space/$e/healthz; done   # 셋 다 200
```

실제 매니페스트의 `downloadUrl`(서울)로 두 번 받아 `X-Cache-Status`가 `MISS` → `HIT`, 받은 파일 sha256이 매니페스트 값과 같은지 본다.
