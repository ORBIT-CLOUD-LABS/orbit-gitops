# External Secrets Operator (Phase2)

ESO가 Vault의 비밀값을 읽어 클러스터 Secret을 만든다. 클러스터 4개(`ota-main`, `ota-sub`, `cdn-main`, `cdn-sub`)에 모두 있다.
운영 절차는 [external-secrets-operations.md](external-secrets-operations.md)에 있다.
처음 도입한 이슈는 [#45](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/45)이고, 그때의 단일 클러스터 기록은 맨 아래 [재설계 전 기록](#재설계-전-기록-2026-11-10)에 남겼다.

## 클러스터별 구성

클러스터마다 Argo CD가 있고, root(`orbit-k3s-root`)가 `main`의
`clusters/<클러스터 이름>/apps`를 읽는다.

| 선언 | 경로 | 클러스터마다 다른 값 |
| --- | --- | --- |
| ESO 설치 Application | `clusters/common/external-secrets/` (모든 클러스터 같음) | 없음 |
| Vault 연결 Application | `clusters/<클러스터>/apps/external-secrets-vault.yaml` | 읽는 경로 `addons/external-secrets/<클러스터>` |
| Vault 연결 선언 | `addons/external-secrets/base/` + `addons/external-secrets/<클러스터>/` | Vault 로그인 경로 `kubernetes-<클러스터>`, Store 사용 namespace |

- Vault 로그인 경로는 클러스터마다 하나다(orbit-infrastructure `hvault_k8s_clusters`). 경로가 다르면 Store가 `Ready=False`다.
- Store 사용 namespace는 OTA Main·Sub가 `ota`, `fluent-bit`이고, CDN Main·Sub는 `cdn`, `fluent-bit`다. `fluent-bit`는 Fluent Bit 배포([#79](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/79), [fluent-bit.md](fluent-bit.md))와 함께 추가했다.
- CDN 클러스터의 ESO는 Fluent Bit이 Elasticsearch 비밀번호를 받아야 해서 Edge 배포보다 먼저 넣었다([#78](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops/issues/78)). 구성은 OTA와 같고 Vault 로그인 경로만 `kubernetes-cdn-main`, `kubernetes-cdn-sub`다.
- CDN 적용 확인(2026-12-04, PR #80 머지 `07ab110` 뒤): 두 클러스터에서 `external-secrets`, `external-secrets-vault`가 Synced/Healthy, ESO Pod 3개 Running, `ClusterSecretStore/orbit-vault` `Ready=True`.

## 지금 만드는 Secret

| ExternalSecret | 클러스터 | 선언 | Vault 경로 | 설명 |
| --- | --- | --- | --- | --- |
| `ota/orbit-server-secret` | OTA Main·Sub | `ota/base/external-secret.yaml` | `secret/orbit/k3s/orbit-server`, `cdn-url-signing`, `cdn-edge` | [ota.md](ota.md#비밀값-vault) |
| `cdn/cdn-edge-secret` | CDN Main·Sub | `cdn/base/external-secret.yaml` | `secret/orbit/k3s/cdn-url-signing`, `orbit-server`, `cdn-edge` | [cdn.md](cdn.md#값) |
| `fluent-bit/fluent-bit-elasticsearch` | 4개 모두 | `addons/fluent-bit/base/external-secret.yaml` | `secret/orbit/k3s/fluent-bit` | [fluent-bit.md](fluent-bit.md#보내는-곳) |

공통으로 지키는 것은 아래와 같다.

- `data`로 키를 하나씩 매핑하고 `dataFrom`을 쓰지 않는다.
- `creationPolicy: Owner`라 Secret을 지우면 ESO가 다시 만든다. **ExternalSecret 자체를 지우면 ownerReference 때문에 Secret도 지워질 수 있다.**
- `deletionPolicy: Retain`은 Vault 원본을 지웠을 때 기존 Secret을 남기는 정책이다. ExternalSecret 삭제까지 막지는 않는다. 관련 [ESO 정책 문서](https://external-secrets.io/latest/guides/ownership-deletion-policy/).
- Secret을 환경 변수로 읽는 파드는 Secret이 바뀌어도 값이 바뀌지 않는다. 비밀값을 바꾼 뒤 파드를 다시 띄운다.
- namespace와 AppProject 허용은 orbit-infrastructure에서 관리한다.

## 설치 선언

- Application: `clusters/common/external-secrets/external-secrets.yaml`
- 프로젝트: `orbit-k3s-addons`
- chart: `external-secrets` **2.14.0**, appVersion **v2.14.0**
- chart 저장소: `https://charts.external-secrets.io` (공식 index로 리다이렉트)
- Helm release: `external-secrets`
- namespace / controller SA: `external-secrets/external-secrets`
- controller, webhook, cert-controller의 이미지는 동일한 OCI index digest로 고정:
  `sha256:10608eb53e636e744903d5f3657a4d9c44e28d9d9c181b73e07bc7dd2e6884dc`
- 노드 배치 조건(affinity, toleration)은 두지 않는다.
  클러스터마다 server 3대가 모두 control-plane 라벨을 가지며 taint 없이 일반 파드를 받는다.
- Sync 정책: [sync-policy.md](sync-policy.md)
- 배포·장애 확인·업그레이드·CA 교체·롤백·복구·삭제·시험:
  [external-secrets-operations.md](external-secrets-operations.md)

공식 chart index와 [릴리스](https://github.com/external-secrets/external-secrets/releases/tag/helm-chart-2.14.0)를
2026-11-10 확인해 버전을 선정했다. chart archive SHA256은
`0a6d9e91b1ff50adfdbf24b50b582babfa7c5b7df42b21974ca4b3fb88ee5e34`다.
GHCR의 v2.14.0 manifest digest를 조회했으며 linux/amd64와 linux/arm64가 포함되어 있다.

- ClusterSecretStore와 SecretStore CRD가 client-side apply annotation 한도(262,144 bytes)보다 커서 ESO Application은 server-side apply를 쓴다.
- controller ClusterRole에 `serviceaccounts/token`의 `create` 권한이 있어 단기 토큰으로 Vault에 로그인한다.
- chart가 만드는 빈 Secret 1개는 webhook 내부 TLS용이고 cert-controller가 채운다. Vault 비밀값이 아니다.

## Vault 연결 선언

클러스터마다 `external-secrets-vault` Application이 `main`의
`addons/external-secrets/<클러스터>/`를 Kustomize로 읽는다. 프로젝트는 `orbit-k3s-addons`,
대상 namespace는 `external-secrets`다. ESO 설치 Application과 별도로 관리한다.

| 리소스 | 이름 | 역할 |
| --- | --- | --- |
| ConfigMap | `external-secrets/vault-ca` | Vault HTTPS 서버 검증용 공개 CA |
| ClusterRoleBinding | `orbit-eso-vault-auth` | 정식 ESO SA에 `system:auth-delegator` 부여 |
| ClusterSecretStore | `orbit-vault` | Vault 연결·Kubernetes 인증·사용 namespace 제한 |

- Vault: `https://vault.orbit-labs.space:8200` (vault VM `10.10.0.1`), KV `path: secret`, `version: v2`.
- 인증: `mountPath: kubernetes-<클러스터>`, 역할 `eso`, SA `external-secrets/external-secrets`,
  audience `https://kubernetes.default.svc.cluster.local`.
- `conditions.namespaces`는 클러스터 overlay에서 정한다. 현재 허용 목록은 [클러스터별 구성](#클러스터별-구성)을 참고한다.
  다른 앱을 추가할 때는 해당 namespace를 검토 후 그 클러스터 overlay에 명시적으로 추가한다. ESO가 실행되는 `external-secrets`
  namespace를 Store 사용 대상으로 추가할 필요는 없다.
- Vault 정책의 실제 읽기 범위는 `secret/orbit/k3s/*`다. Store의 namespace 제한은
  이 Vault 정책을 대체하지 않으며, 허용된 namespace별 Vault 경로 격리를 제공하지 않는다.
- 토큰 Secret이나 `secretRef`를 만들지 않는다. chart의 TokenRequest 권한으로
  단기 SA 토큰을 발급한다. Vault가 로그인 JWT로 TokenReview를 수행하는 현재 구성에
  맞춰 위 정식 binding을 사용하며 시험용 binding은 재사용하지 않는다.

### 공개 CA

astra에 개인 계정으로 SSH 접속해 `/opt/vault/tls/vault-ca.crt`만 읽어
`vault-ca.yaml`에 담았다. CA 개인키와 Vault 토큰은 읽거나 저장하지 않았다.

- subject / issuer: `CN=ORBIT Vault CA`.
- SHA256 지문:
  `AF:3D:80:14:5A:15:7A:09:09:C1:C7:80:63:2C:AC:95:8D:B7:A5:B1:B0:61:BC:60:86:C4:52:62:6E:EB:51:2C`.
- 유효 기간: 2026-11-01 17:37:24 UTC ~ 2036-10-29 17:37:24 UTC.
- ConfigMap에서 추출한 인증서의 지문과 astra 원본의 지문이 일치하며,
  `openssl verify`로 CA 자체 서명 검증에 성공했다.

### 첫 배포와 확인

- Vault 연결 Application에는 `SkipDryRunOnMissingResource=true`를 쓴다. ESO CRD가 아직 없을 때 dry-run만 건너뛰며 실제 적용 실패를 무시하지 않는다.
- ESO의 controller·webhook·cert-controller가 준비되기 전에 Store 적용이 실패하면 제한된 재시도가 돈다. 재시도를 다 썼으면 ESO가 준비된 뒤 그 Application을 다시 Sync한다.

```bash
# astra 개인 계정. 클러스터마다 (ota-main, ota-sub, cdn-main, cdn-sub). Secret 값이나 토큰은 출력하지 않는다
export KUBECONFIG=~/.kube/orbit-ota-main.yaml
kubectl -n argocd get applications
kubectl -n external-secrets rollout status deployment/external-secrets --timeout=300s
kubectl -n external-secrets rollout status deployment/external-secrets-webhook --timeout=300s
kubectl -n external-secrets rollout status deployment/external-secrets-cert-controller --timeout=300s
kubectl wait --for=condition=Ready clustersecretstore/orbit-vault --timeout=300s
```

### Secret 확인

`data` 값 대신 Ready와 키 이름만 본다. 예는 Fluent Bit이고, 다른 앱은 namespace와 이름을 바꾼다.

```bash
kubectl -n fluent-bit wait --for=condition=Ready externalsecret/fluent-bit-elasticsearch --timeout=300s
kubectl -n fluent-bit get externalsecret fluent-bit-elasticsearch \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
kubectl -n fluent-bit get secret fluent-bit-elasticsearch \
  -o go-template='{{.metadata.namespace}}/{{.metadata.name}}{{"\n"}}{{range $key, $value := .data}}{{$key}}{{"\n"}}{{end}}'
```

## 재설계 전 기록 (2026-11-10)

> 단일 클러스터(`clusters/orbit-k3s`, 지금은 없음)에 처음 적용했을 때의 기록이다. polaris, `orbit-k3s-*` Application 이름, `addons/fluent-bit/secrets/`는 그때 값이고 지금 구성과 다르다.

### 렌더링 확인

Application의 `spec.source.helm.valuesObject`를 values 파일로 추출해 Helm 3.19.0으로
실제 렌더링했다. 결과 파일과 다운로드한 도구는 `/private/tmp`에만 두며 Git에 넣지 않는다.

```bash
# 저장소 루트. Ruby YAML로 Application에 실제 작성한 values를 추출한다.
ruby -ryaml -e 'app = YAML.load_file("clusters/common/external-secrets/external-secrets.yaml"); puts app.fetch("spec").fetch("source").fetch("helm").fetch("valuesObject").to_yaml' > /tmp/orbit-eso-values.yaml
curl --fail --location --output /tmp/orbit-external-secrets-2.14.0.tgz \
  https://github.com/external-secrets/external-secrets/releases/download/helm-chart-2.14.0/external-secrets-2.14.0.tgz
helm template external-secrets /tmp/orbit-external-secrets-2.14.0.tgz \
  --namespace external-secrets --kube-version 1.35.9 --include-crds \
  -f /tmp/orbit-eso-values.yaml
kubectl kustomize clusters/ota-main/apps
```

- `helm template`, `helm lint`, `kubectl kustomize`, `git diff --check` 통과.
- Deployment 3개, ServiceAccount 3개, Service 1개, Role/RoleBinding 각 1개.
- 클러스터 리소스: CRD 25개, ClusterRole 5개, ClusterRoleBinding 2개,
  ValidatingWebhookConfiguration 2개. 현재 AppProject가 허용하는 종류에 포함된다.
- controller ClusterRole에 `serviceaccounts/token`의 `create` 권한이 있고,
  controller Deployment의 SA 이름은 `external-secrets`다.
  Vault TokenReview용 `system:auth-delegator` binding은 위 Vault 연결 선언에서 관리한다.
- 세 Deployment 모두 고정 digest를 사용한다.
- chart는 webhook 인증서를 담을 빈 Secret 1개를 렌더링한다.
  이 Secret은 cert-controller가 채우는 내부 TLS용이며 Vault 앱 비밀값이 아니다.
  Git에는 렌더링 결과나 인증서 개인키를 저장하지 않는다.
- ClusterSecretStore와 SecretStore CRD의 JSON 크기는 각각 365,268 / 365,221 bytes로
  262,144 bytes를 초과한다. 따라서 ESO Application은 server-side apply를 사용한다.
- 이 절은 로컬 검증 기록이다. 서버 측 dry-run과 실제 배포 결과는 아래 적용 기록에 구분한다.

### 적용 결과

아래 결과는 `jyvnee`가 polaris에서 실행해 공유한 출력으로 확인했다.
실제 비밀값은 출력하거나 기록하지 않았다. 운영 배포 선언은 PR #49의 머지 커밋
`88e03affb5e62f0eba7b68adcd5ae551fcf012f1` 기준이다.

| 항목 | 결과 |
| --- | --- |
| root 연결 | `orbit-k3s-root` Synced / Healthy |
| ESO 실행 | controller·webhook·cert-controller 3개 Running, sol/luna 워커에 배치 |
| 초기 Store 오류 | Vault `auth/token/lookup-self` 403으로 InvalidProviderConfig |
| 정책 보완 | Vault `eso-orbit`에 `auth/token/lookup-self` read와 `auth/token/revoke-self` update 반영 후 Store Ready. infrastructure 코드 반영은 사용자가 완료했다고 확인 |
| 정식 Store | `ClusterSecretStore/orbit-vault` Ready 조건 충족 |
| 정식 ExternalSecret | `fluent-bit/fluent-bit-elasticsearch` Ready 조건 충족 |
| 정식 Secret | `fluent-bit/fluent-bit-elasticsearch`, 필수 키 `password` 확인. 값은 출력하지 않음 |

이전 수동 로그인·KV 읽기 시험에는 ESO의 자기 토큰 검증·폐기 호출이 포함되지 않았다.
기본 정책을 제외한 현재 구성에서는 위 두 토큰 API 권한을 명시적으로 유지해야 한다.
실제 KV 읽기 범위는 `secret/data/orbit/k3s/*`를 유지한다.

#### 가짜 값 시험

polaris에서 임시 시험 도구로 아래 검증을 실행했다. 시험 도구는 검증 후 삭제했다.
시험 ExternalSecret/Secret은 `fluent-bit/eso-sync-check-de5bfe8cdb00`, Vault 원본은
`secret/orbit/k3s/eso-sync-check-de5bfe8cdb00`이다. 토큰은 터미널에서 비표시 입력했고
시험 결과에는 포함하지 않았다.

| 시험 | 결과 |
| --- | --- |
| 최초 동기화·가짜 값 일치·Owner 참조 | PASS |
| 시험 Secret 삭제 후 자동 재생성·UID 변경 | PASS |
| Vault password patch 후 갱신·keep 키 보존 | PASS |
| 시험 ExternalSecret의 범위 밖 경로 참조 | 해당 시험 ESO 로그의 403 permission denied 확인 |
| 접근 실패 중 기존 시험 Secret 유지 | 값과 UID 유지 확인 |
| 정상 경로 복원 | Ready와 동기화 재개 확인 |
| 시험 ExternalSecret·생성 Secret 정리 | 삭제·GC 확인 |
| 시험 Vault 값·버전 정리 | metadata 삭제와 부재 확인 |

정식 ESO·Store·SA·binding·namespace와 실제 Fluent Bit Secret은 시험 중 수정하지 않았다.
server-side dry-run과 Store 사용 불허 namespace 시험은 별도 최종 검증으로 수행했다.
업그레이드·CA 교체·롤백·전체 복원·삭제는 문서 절차만 작성했으며 실행하지 않았다.

#### 최종 검증

polaris에서 공개 manifest 7개를 대상으로 아래 두 항목의 PASS 출력을 확인했다.

| 항목 | 결과 |
| --- | --- |
| 서버 측 dry-run | 자식 Application 3개, CA ConfigMap, 정식 binding, Store, ExternalSecret의 선언 7개 통과. 실제 저장 없음 |
| Store 사용 불허 namespace | 시험 namespace `eso-ns-check-8292ee6b431f`에서 명시적 거부와 Secret 미생성 확인 |

첫 실행은 시험 namespace 삭제 명령의 잘못된 `-o json` 옵션 때문에 정리 단계에서
중단됐다. 사용자가 아래 명령을 별도로 실행해 시험 namespace 삭제 완료를 확인했다.

```bash
sudo k3s kubectl delete namespace eso-ns-check-8292ee6b431f \
  --ignore-not-found --wait=true --timeout=180s
sudo k3s kubectl -n argocd get applications
```

최종 Application 조회 결과:

| Application | Sync | Health |
| --- | --- | --- |
| `orbit-k3s-root` | Synced | Healthy |
| `orbit-k3s-external-secrets` | Synced | Healthy |
| `orbit-k3s-external-secrets-vault` | Synced | Healthy |
| `orbit-k3s-fluent-bit-secrets` | Synced | Healthy |

정식 Store·ExternalSecret의 Ready와 Secret 필수 키는 앞선 직접 조회로 확인했다.
최종 확인은 위 Application 조회 결과를 기준으로 기록했다.
