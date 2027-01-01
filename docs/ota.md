# OTA 서버 선언 (ota/)

OTA Main(`ota-main`)과 OTA Sub(`ota-sub`) 클러스터에 orbit-server와 캠페인 대시보드(orbit-visualization)를 배포하는 선언이다.
두 클러스터가 같은 `ota/base`를 쓰고, 다른 값만 overlay에 둔다.

```text
ota/
├── base/   Deployment, Service, Ingress, ConfigMap, ExternalSecret, HPA (namespace ota)
│           visualization-*.yaml: 캠페인 대시보드 Deployment, Service, Ingress
│           swagger-ingress.yaml: API 문서(Swagger UI) Ingress
├── main/   ota-main. base + PDB
└── sub/    ota-sub. base + HPA 최소 1대, 대시보드 1대
```

## 요청 흐름

rp-core(TLS 종료) → rp-ota → 클러스터 입구 VIP의 Traefik HTTP 입구(NodePort 30080) → Ingress → Service `orbit-server:8080`.
rp-ota는 Main이 응답하지 않을 때만 Sub로 넘긴다. 두 클러스터는 같은 RDS와 S3를 쓴다.

Ingress는 Host `ota.orbit-labs.space`의 `/api`만 받는다. `/actuator`(health, prometheus)는 인증 없이 열려 있어 클러스터 밖으로 내보내지 않는다.

CDN Edge 내부 API(`/api/v1/internal/cdn`, Prefix)는 Ingress에서 전용 Service `orbit-server-cdn-internal`(대상은 같은 Pod)로 보낸다. Edge가 5초마다 차단 목록을 받아 가는 요청을 Traefik 지표의 서비스 이름(`ota-orbit-server-cdn-internal-http@kubernetes`)으로 골라 Grafana 입구 요청에서 뺀다.

캠페인 대시보드는 Host `campaign.orbit-labs.space`로 받는다(`visualization-ingress.yaml`). `/api`는 orbit-server로, 나머지는 Service `orbit-visualization:8080`(nginx 정적 파일)로 보낸다. 같은 이름이라 브라우저가 CORS 없이 API를 부른다.
GitHub `orbit` 팀 로그인은 rp-core가 이 이름에만 건다(orbit-infrastructure `docs/reverse-proxy.md`). 차량이 쓰는 `ota` 이름에는 로그인이 없다.

API 문서(Swagger UI)는 Host `swagger.orbit-labs.space`로 받는다(`swagger-ingress.yaml`). `/swagger-ui`, `/v3/api-docs`, `/api`만 orbit-server로 보내고 `/actuator`는 열지 않는다.
springdoc은 서버 기본값이 꺼짐이라 ConfigMap의 `SPRINGDOC_API_DOCS_ENABLED`, `SPRINGDOC_SWAGGERUI_ENABLED`로 켠다. `ota`·`campaign` Ingress에는 문서 경로가 없어 이 이름에서만 열린다.
Try it out은 같은 이름의 `/api`를 불러 CORS가 필요 없다. 관리자 API는 Authorize에 관리자 토큰을 넣어야 한다.
GitHub `orbit` 팀 로그인과 `/`에서 `/swagger-ui/index.html`로 넘기는 것은 rp-core가 맡는다.

## 값과 근거

| 항목 | 값 | 근거 |
| --- | --- | --- |
| namespace | `ota` | 클러스터 이름 ota-main·ota-sub와 맞춤. namespace는 orbit-infrastructure가 만든다 |
| replica | Main 3~4, Sub 1~4 (HPA, CPU 50%) | 기다리지 않고 15초에 2대까지 늘리고, 5분 동안 낮으면 줄인다. Sub는 평소 요청이 없다 |
| PDB | Main만 `minAvailable: 1` | Sub는 1대라 PDB가 노드 drain을 막는다 |
| CPU | request 500m, limit 1500m | request는 Phase1 측정값(HPA 기준). limit은 12/7 부하 시험의 throttling으로 올림. 이유는 deployment.yaml 주석 |
| 메모리 | 768Mi (request = limit) | Phase1 측정값 |
| DB 연결 | Pod당 10 | 두 클러스터 최대 8대 × 10 = 80, rolling update 중 최대 100. RDS `db.t4g.small`(메모리 2GB)의 연결 상한 약 137 안 |
| 체크인 주기 | 10초 (`CHECK_IN_INTERVAL_SECONDS`) | 서버 기본값은 30초다. 서버가 체크인 응답 `nextCheckInSeconds`로 내려 주므로 차량은 재시작 없이 다음 체크인부터 바뀐다. 차량의 `CHECKIN_INTERVAL`은 서버가 값을 주지 않거나 체크인이 실패할 때만 쓴다 |
| probe | startup 최대 2분, liveness, readiness(DB 제외) | 서버 기본값은 readiness에 DB를 넣는다. 커넥션 풀이 바닥나면 DB 헬스가 DOWN이 되어 바쁠 뿐인 Pod가 빠지므로 `MANAGEMENT_ENDPOINT_HEALTH_GROUP_READINESS_INCLUDE=readinessState`로 뺀다. RDS는 모든 Pod가 같이 쓰므로 RDS 장애 때 Pod를 빼도 받을 곳이 없다 |
| 종료 | preStop 5초, graceful 30초, grace period 40초 | |
| 캠페인 대시보드 | Main 2대, Sub 1대. CPU 10m~100m, 메모리 32~64Mi. root 아님(101), 루트 파일시스템 읽기 전용 | nginx 정적 파일이라 HPA를 두지 않는다 |
| S3 | `orbit-firmware-origin-prod`, `ap-northeast-2`, 엔드포인트는 Vault `ORIGIN_ENDPOINT` | S3 인터페이스 엔드포인트 주소. AWS 계정마다 달라 Vault에 둔다 |
| 펌웨어 서명 공개 키 | `ORBIT_SIGNING_PUBLICKEYS_V1` (ConfigMap) | Vault `transit/keys/firmware-signing`의 v1 공개 키. 비밀값이 아니다. 없거나 틀리면 서버가 뜨지 않는다 |
| CDN Edge | 서울·대전·부산 3개, 기본 서울, `https://cdn.orbit-labs.space/<seoul|daejeon|busan>` | `ota/base/cdn-edges.yaml`. 파일로 넣는다(`SPRING_CONFIG_IMPORT`) |

Edge 주소는 이름 하나(`cdn.orbit-labs.space`)에 Edge마다 경로를 나눈다. rp-core·rp-cdn이 이 이름 하나만 받기 때문이다.
서버는 URL 서명에 Edge 주소를 넣지 않고 Origin 경로(`/firmware/...`)만 넣어, 같은 서명이 모든 Edge에서 통한다(예비 URL).
그래서 Edge nginx는 `/seoul` 같은 앞 경로를 떼고 `secure_link`를 검증한다. Traefik은 앞 경로를 그대로 넘긴다([cdn.md](cdn.md)).
Edge를 바꾸면 CDN 쪽 Edge 선언도 함께 고친다.

노드 역할 라벨로 노드를 고르지 않는다. 클러스터 VM 3대가 모두 server라 hostname 기준으로 고르게 나눈다.

### 노드 장애 시 파드 재배치

orbit-server와 orbit-visualization은 `node.kubernetes.io/not-ready`와 `node.kubernetes.io/unreachable`의 `NoExecute` taint를 30초간 허용한다. Kubernetes 기본값 300초보다 짧게 설정해 노드 장애로 파드 수가 줄어든 시간을 줄인다. 노드 분산은 `ScheduleAnyway`로 설정해 노드가 2대만 남아도 분산 조건 때문에 배치가 막히지 않게 한다.

장애 시험에서는 taint가 붙은 시점, 기존 파드 퇴거, 다른 노드에서 대체 파드가 생성되고 Ready가 된 시점을 나눠 기록한다. 30초가 지나기 전에 taint가 해제된 경우에는 기존 파드가 유지되는지 확인한다.

## 비밀값 (Vault)

ExternalSecret `orbit-server-secret`이 아래 키를 읽는다. 키가 하나라도 없으면 Secret이 만들어지지 않는다.

| Vault 경로 | 키 | 환경 변수 |
| --- | --- | --- |
| `secret/orbit/k3s/orbit-server` | `DB_URL` | `DB_URL` (Terraform 출력 `orbit_server_db_url`, `sslMode=REQUIRED`) |
| | `DB_USERNAME` | `DB_USERNAME` |
| | `DB_PASSWORD` | `DB_PASSWORD` |
| | `ORIGIN_ACCESS_KEY` | `ORIGIN_ACCESS_KEY` (Origin 쓰기 IAM 사용자) |
| | `ORIGIN_SECRET_KEY` | `ORIGIN_SECRET_KEY` |
| | `ORIGIN_ENDPOINT` | `ORIGIN_ENDPOINT` (S3 인터페이스 엔드포인트 주소) |
| | `ENROLLMENT_KEY` | `ENROLLMENT_KEY` |
| | `ADMIN_TOKEN` | `ADMIN_TOKEN` |
| `secret/orbit/k3s/cdn-url-signing` | `CDN_URL_SIGNING_KEY_ID` | `CDN_URL_SIGNING_KEY_ID` |
| | `CDN_URL_SIGNING_SECRET` | `CDN_URL_SIGNING_SECRET` |
| `secret/orbit/k3s/cdn-edge` | `CDN_EDGE_TOKEN` | `CDN_EDGE_TOKEN` (CDN Edge가 차단 목록을 부를 때 보내는 토큰, Edge와 같은 값) |

Vault 키 이름은 환경 변수 이름과 같은 대문자로 둔다.

- `DB_URL`에는 RDS 엔드포인트가 들어 있어 공개 저장소인 이 저장소에 두지 않는다.
- URL 서명 값은 CDN Edge가 같은 값을 써야 하므로 두 앱이 같이 읽는 경로에 둔다. kid도 값과 함께 바뀌어야 하므로 같은 곳에 둔다.
- Secret이나 ConfigMap 값이 바뀌어도 Pod는 바로 바뀌지 않는다. ConfigMap은 이름 hash가 바뀌어 다음 동기화에서 Pod가 새로 뜨고, Secret은 바꾼 뒤 `kubectl -n ota rollout restart deployment/orbit-server`로 다시 띄운다.

## 배포 전 필요한 것

1. orbit-infrastructure: 두 OTA 클러스터에 namespace `ota`, AppProject `orbit-k3s-workloads`
2. ESO와 ClusterSecretStore가 새 클러스터에 있고, Store의 namespace 조건에 `ota`가 들어 있음 (`clusters/ota-*/apps`, `addons/external-secrets/ota-*`)
3. Vault에 위 표의 키
4. `ota/base/kustomization.yaml`의 이미지 항목. orbit-server·orbit-visualization 첫 릴리스의 버전과 digest로 넣고, 그 뒤로는 각 릴리스가 고친다
5. 서명 공개 키(`orbit.signing.public-keys`). 없으면 서버가 뜨지 않으므로 이미지 항목과 함께 넣는다

## 확인

```bash
kustomize build ota/main
kustomize build ota/sub
```

배포 뒤:

```bash
kubectl -n ota get externalsecret orbit-server-secret      # Ready=True
kubectl -n ota get deploy,hpa,pdb
kubectl -n ota rollout status deployment/orbit-server
```
