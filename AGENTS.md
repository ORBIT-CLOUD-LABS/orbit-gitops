# AGENTS.md

Phase2 k3s 클러스터의 배포 선언(Argo CD가 읽는 원본)을 작성·수정·리뷰하는 AI 에이전트용 지침.
세부 규칙은 아래 문서에 있고, 이 문서는 어떤 문서를 언제 볼지를 정한다.

## 작업 전 읽을 문서

| 상황 | 문서 |
| --- | --- |
| 요구사항·공통 값 확인 (항상) | [docs/requirements.md](docs/requirements.md) |
| PR 검사 실패·검사 규칙 변경·ruleset | [docs/manifest-checks.md](docs/manifest-checks.md) |
| orbit-server 배포 PR 봇 머지 | [docs/deploy-pr-merge.md](docs/deploy-pr-merge.md) |
| Issue·Branch·커밋·PR·리뷰 | Org 공통 [CONTRIBUTING.md](https://github.com/ORBIT-CLOUD-LABS/.github/blob/main/CONTRIBUTING.md) |

## 핵심 규칙 요약

문서를 다 읽지 못했더라도 아래는 반드시 지킨다.

### 선언

- 미확정 공통 값(포트, Edge 목록, namespace, Sync 정책 등)은 확정된 것처럼 고정하지 말고 사용자에게 확인한다.
- 이미지·Helm chart는 버전을 고정한다. 이미지는 `<이름>:<버전>@sha256:<digest>`로 쓴다.
  `latest`·`prod` 같은 이동 tag, `sha-` tag, digest 없는 이미지는 PR 검사에서 실패한다.

### 비밀값

- 비밀값의 원본은 Vault(`https://vault.orbit-labs.space:8200`, vault VM `10.10.0.1`, KV v2)다. 클러스터 Secret은 External Secrets Operator(ESO)가 Vault에서 만든다.
- k3s 앱 비밀값은 Vault `secret/orbit/k3s/` 아래에 둔다. ESO는 이 경로만 읽는다.
- Git에는 ExternalSecret의 Vault 경로·키 참조만 둔다. 실제 값을 커밋하지 않는다.
- Secret을 클러스터에 수동으로 만들어 쓰지 않는다.
- Vault 토큰, CA 개인키, 장기 ServiceAccount 토큰, PAT를 클러스터나 Git에 넣지 않는다. Vault 공개 CA 인증서만 둘 수 있다.

### k3s 클러스터

- 클러스터는 4개(`ota-main`, `ota-sub`, `cdn-main`, `cdn-sub`)이고, 클러스터마다 server 3대(내장 etcd)만 있다. 워커(agent)는 없다.
- 모든 노드가 `node-role.kubernetes.io/control-plane` 라벨을 가지며 taint는 없다.
  control-plane 라벨로 노드를 제외하거나 worker 역할 라벨로 노드를 고르면 파드가 배치되지 않는다.
- 모든 노드는 amd64다.
- Argo CD는 클러스터마다 있고 `clusters/<클러스터 이름>/apps`를 읽는다.
- k3s 기본 애드온(metrics-server, CoreDNS, Traefik, local-path-provisioner)이 실행 중이다. 같은 것을 따로 배포하지 않는다.
  servicelb는 꺼져 있고, 입구는 클러스터 VIP의 Traefik NodePort다.
- 클러스터 구역은 `10.10.41.0/24`(ota-main), `10.10.42.0/24`(ota-sub), `10.10.51.0/24`(cdn-main), `10.10.52.0/24`(cdn-sub)다.
- 클러스터 지표는 namespace `monitoring`의 Prometheus agent가 모아 클러스터 밖 metric VM으로 보낸다(remote write). 클러스터 안에 지표를 저장하지 않고, 새 수집 대상은 `addons/monitoring/base/prometheus.yml`에 job으로 더한다 ([docs/monitoring.md](docs/monitoring.md)).

## 검증

PR에는 실제로 실행한 검증만 적는다. 실행하지 않은 검증을 완료로 표시하지 않는다.

모든 PR에서 GitHub Actions `manifest-checks`가 돈다. `ota/`·`cdn/` 아래 overlay(`base` 제외)마다
`kustomize build` → `kubeconform -strict -kubernetes-version 1.35.9` → CPU·메모리 requests·limits와
이미지 버전@digest 검사를 하고, 하나라도 실패하면 머지할 수 없다. 같은 검사를 로컬에서 돌릴 수 있다.

```bash
bash scripts/ci/validate-overlays.sh                         # overlay 전체 (kustomize, kubeconform, python3·PyYAML 필요)
python3 -m unittest discover -s scripts/ci/tests             # 검사 스크립트 테스트
```

overlay 밖 선언(`addons/`, `clusters/`)은 아직 워크플로가 검사하지 않으므로 직접 확인한다.

```bash
kubectl kustomize <디렉터리>                                 # kustomization이 있을 때
helm template <chart> -f <values>                            # Helm을 쓸 때
kubeconform -strict -kubernetes-version 1.35.9 <파일>        # 스키마 (k3s v1.35.9+k3s1)
```
