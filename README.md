<div align="center">

# orbit-gitops

ORBIT의 k3s 클러스터 4개에 배포하는 리소스를 선언한 저장소입니다.<br>
클러스터마다 설치된 Argo CD가 이 저장소의 `main` 브랜치를 읽어 자동으로 배포합니다.<br>
클러스터와 Argo CD 설치는 [orbit-infrastructure](https://github.com/ORBIT-CLOUD-LABS/orbit-infrastructure)에서 관리합니다.

[구조](#구조) | [리소스 맵](#리소스-맵) | [클러스터별 차이](#클러스터별-차이) | [배포 흐름](#배포-흐름) | [롤백](#롤백) | [비밀값](#비밀값) | [검증](#검증) | [문서](#문서)

</div>

## 구조

클러스터마다 root Application이 `clusters/<클러스터>/apps`를 읽고, 그 안에 선언된 Application이 서비스와 애드온을 배포합니다.
Main과 Sub는 같은 `base`를 사용하며, 서로 다른 값만 각 폴더에 둡니다.

```text
clusters/
  ota-main/, ota-sub/, cdn-main/, cdn-sub/   클러스터별 Application
  common/                                    네 클러스터가 함께 사용하는 Application
ota/          OTA Server와 캠페인 대시보드 (base, main, sub)
cdn/          CDN Edge 3곳 (base, main, sub)
addons/       비밀값 연결, 로그와 지표 수집, 장애 주입과 조회 권한
scripts/ci/   매니페스트 검사와 배포 PR 검사 스크립트
docs/         구성 요소별 설계와 운영 절차
```

기술: Argo CD, Kustomize, Helm, External Secrets Operator, Fluent Bit, Prometheus, GitHub Actions

## 리소스 맵

이 저장소의 매니페스트를 렌더링한 결과를 바탕으로 그렸습니다. Sub 클러스터도 같은 구조이며, 차이는 [클러스터별 차이](#클러스터별-차이)에 있습니다.
파란 선은 요청과 데이터의 흐름, 회색 선은 설정 참조와 크기 조절을 나타냅니다. 그림을 누르면 크게 볼 수 있습니다.

### OTA Main

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ota-main-dark.svg">
  <img src="docs/images/ota-main-light.svg" alt="차량과 팀원의 요청이 rp-core, rp-ota, Traefik을 거쳐 orbit-server와 orbit-visualization으로 전달되고, orbit-server가 RDS와 S3에 연결되는 OTA Main 클러스터의 리소스 맵" width="100%">
</picture>

차량 요청은 rp-core, rp-ota, Traefik을 차례로 거쳐 orbit-server에 도달합니다.
캠페인 대시보드와 API 문서는 같은 경로로 제공하며, rp-core에서 GitHub 팀 로그인을 거칩니다.

### CDN Main

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/cdn-main-dark.svg">
  <img src="docs/images/cdn-main-light.svg" alt="차량의 다운로드 요청이 rp-core, rp-cdn, Traefik을 거쳐 서울, 대전, 부산 Edge로 나뉘고, Edge가 S3와 OTA Server에 연결되는 CDN Main 클러스터의 리소스 맵" width="100%">
</picture>

다운로드 요청은 경로에 따라 서울, 대전, 부산 Edge로 나뉩니다. Edge는 캐시에 없는 파일을 S3에서 가져오고, 차단 목록과 퍼지 목록을 OTA Server에서 조회합니다.

두 그림에서 RBAC, PodDisruptionBudget, 수집 도구의 설정, 헬스체크용 Service는 생략했습니다.

## 클러스터별 차이

| 클러스터 | 서비스 파드 수 | 중단 허용 기준 |
| --- | --- | --- |
| OTA Main | orbit-server는 HPA로 3\~4개, 대시보드는 2개 | orbit-server를 최소 1개 유지합니다. |
| OTA Sub | orbit-server는 HPA로 1\~4개, 대시보드는 1개 | 지정하지 않습니다. |
| CDN Main | Edge마다 2개로 고정 | Edge마다 최소 1개를 유지합니다. |
| CDN Sub | Edge마다 HPA로 1\~3개 | Edge마다 최소 1개를 유지합니다. |

HPA는 CPU 사용률 50%를 기준으로 파드 수를 조절합니다. Main 클러스터 무응답 시 리버스 프록시가 요청을 Sub로 전환합니다.

애드온은 네 클러스터에 동일하게 배포합니다.

| 애드온 | 역할 |
| --- | --- |
| External Secrets Operator | Vault의 비밀값을 읽어 클러스터의 Secret을 생성합니다. |
| Fluent Bit | 파드 로그, 노드 로그, Kubernetes 이벤트를 Elasticsearch로 전송합니다. |
| Prometheus agent | 서비스와 노드의 지표를 수집해 클러스터 밖 Prometheus로 전송합니다. |
| kube-state-metrics | Deployment, 파드 등 Kubernetes 리소스의 상태를 지표로 제공합니다. |
| 장애 주입과 조회 권한 | 장애 시험과 분석에 사용하는 계정의 권한을 필요한 범위로 제한합니다. |

## 배포 흐름

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/cicd-dark.svg">
  <img src="docs/images/cicd-light.svg" alt="개발자가 앱 저장소에 코드를 올리면 GitHub Actions가 이미지를 GHCR에 push하고 orbit-gitops에 배포 PR을 생성하며, 클러스터별 Argo CD가 이를 읽어 클러스터 4개에 반영하는 CI/CD 흐름" width="880">
</picture>

1. orbit-server, orbit-visualization, orbit-cdn-edge의 릴리스가 이미지를 발행하고, 이 저장소에 이미지 버전을 변경하는 배포 PR을 생성합니다.
2. `manifest-checks`가 매니페스트를 검사합니다.
3. 봇이 작성자와 변경 범위를 확인한 뒤 머지합니다. 변경은 이미지 버전과 digest로 제한합니다.
4. Argo CD가 Main과 Sub 클러스터에 반영합니다.

사람이 생성한 PR은 검사를 통과하고 1명이 승인해야 머지할 수 있습니다.
이미지는 `<버전>@sha256:<digest>` 형식으로 고정하며, `latest` 같은 이동 태그는 검사에서 거부합니다.

서비스는 클러스터에서 직접 변경한 값을 Git 값으로 자동 복원합니다. Git에서 삭제한 리소스는 클러스터에서 자동으로 삭제하지 않으므로 별도로 정리합니다.

## 롤백

되돌릴 변경을 Git revert하는 PR로 진행합니다. 머지 시 Argo CD가 이전 선언을 다시 적용합니다.
Argo CD 화면의 Rollback은 다음 동기화에서 Git 값으로 덮어쓰이므로 사용하지 않습니다.

## 비밀값

비밀값은 이 저장소에 두지 않습니다. 원본은 Vault의 `secret/orbit/k3s/` 경로에 저장하고, 저장소에는 경로와 키 이름만 선언합니다.
Secret 변경 후에는 환경 변수로 읽는 파드를 재시작해야 새 값이 적용됩니다.

## 검증

kustomize, kubeconform, PyYAML이 필요합니다. PR에서도 같은 검사가 GitHub Actions에서 실행됩니다.

```bash
bash scripts/ci/validate-overlays.sh
python3 -m unittest discover -s scripts/ci/tests
```

첫 번째 명령은 `ota`와 `cdn`의 Main, Sub 매니페스트를 렌더링해 스키마, CPU와 메모리 설정, 이미지 형식을 검사합니다.
`addons`와 `clusters`는 검사 대상이 아니므로 변경 시 직접 확인합니다.

## 문서

| 분류 | 문서 |
| --- | --- |
| 서비스 | [OTA](docs/ota.md), [CDN Edge](docs/cdn.md) |
| 배포 | [동기화 정책과 롤백](docs/sync-policy.md), [매니페스트 검사](docs/manifest-checks.md), [배포 PR 자동 머지](docs/deploy-pr-merge.md), [운영 버전 태그](docs/prod-tag.md) |
| 비밀값 | [External Secrets](docs/external-secrets.md), [운영 절차](docs/external-secrets-operations.md) |
| 관측 | [로그 수집](docs/fluent-bit.md), [지표 수집](docs/monitoring.md) |
| 부하 시험 | [장애 주입 권한](docs/fault-injection.md), [조회 권한](docs/query-access.md) |

전체 시스템은 [ORBIT 소개](https://github.com/ORBIT-CLOUD-LABS)에서 확인할 수 있습니다.
