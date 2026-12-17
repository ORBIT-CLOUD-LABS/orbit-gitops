# 분석용 읽기 전용 권한

io의 분석 계정(orbit-loadtest #107)은 조회 래퍼를 거쳐 클러스터에 `kubectl get`·`logs`만 한다.
이 문서는 그 kubeconfig에 주는 권한과 발급·폐기 방법을 다룬다.
astra의 `orbit-query` 계정과 kubeconfig 파일 배치(`/etc/orbit-query/kubeconfig`)는 orbit-infrastructure가 맡는다.

## 구성

| 항목 | 값 |
| --- | --- |
| 선언 | `clusters/common/query-access/query-access.yaml` → `addons/query-access` (프로젝트 `orbit-k3s-addons`, 클러스터 4개 같음) |
| 주체 | ServiceAccount `monitoring/orbit-query` |
| 권한 | ClusterRole `orbit-query`를 ClusterRoleBinding으로 묶는다 (모든 namespace 조회) |

| 리소스 | 동사 |
| --- | --- |
| `pods`, `services`, `endpoints`, `nodes`, `events`, `namespaces` | get, list, watch |
| `pods/log` | get |
| `deployments`, `replicasets`, `statefulsets`, `daemonsets` | get, list, watch |
| `horizontalpodautoscalers`, `endpointslices`, `events.k8s.io` events | get, list, watch |
| `metrics.k8s.io` pods, nodes (`kubectl top`) | get, list |

- secret·configmap, `pods/exec`·`attach`·`portforward`, 쓰기 동사는 주지 않는다. 기본 `view` ClusterRole은 configmap을 읽을 수 있어 쓰지 않는다.
- 완료 기준이 `kubectl get pods -A`라 namespace를 좁히지 않는다. 그래서 `argocd`·`external-secrets`·`kube-system` 등의 파드 spec(환경 변수에 직접 적은 값 포함)과 로그도 읽힌다.
  비밀값은 Secret으로만 넘기고 파드 spec에 직접 적지 않는다는 저장소 규칙을 전제로 한다.
- ServiceAccount는 애드온 프로젝트가 허용하는 `monitoring`에 둔다. 장애 주입 프로젝트(`orbit-k3s-fault-injection`)는 ClusterRoleBinding을 허용하지 않는다.

## kubeconfig 발급

토큰은 Secret으로 만들지 않고 TokenRequest(`kubectl create token`)로 기한을 정해 발급한다. 기본 기한은 720h(30일)다.
토큰 값은 문서·이슈·Git에 적지 않는다. 클러스터마다 발급한 뒤 context `ota-main`·`ota-sub`·`cdn-main`·`cdn-sub`로 파일 하나에 묶는다.

astra에서 클러스터 관리 kubeconfig(아래 예는 `~/.kube/orbit-<클러스터>.yaml`)로 실행한다.

```bash
umask 077
work=$(mktemp -d)
for c in ota-main ota-sub cdn-main cdn-sub; do
  admin=~/.kube/orbit-$c.yaml
  # 실제 만료 시각. API 서버 --service-account-max-token-expiration이 있으면 요청보다 짧아진다
  { read -r exp; read -r token; } < <(kubectl --kubeconfig "$admin" -n monitoring create token orbit-query \
    --duration=720h -o jsonpath='{.status.expirationTimestamp}{"\n"}{.status.token}{"\n"}')
  { read -r server; read -r ca; } < <(kubectl --kubeconfig "$admin" config view --minify --raw \
    -o jsonpath='{.clusters[0].cluster.server}{"\n"}{.clusters[0].cluster.certificate-authority-data}{"\n"}')
  echo "$c 만료: $exp"
  # 토큰이 명령 인자에 드러나지 않도록 파일로 바로 쓴다. user 이름은 파일을 합칠 때 겹치지 않게 클러스터마다 다르게 둔다
  cat > "$work/$c.yaml" <<EOF
apiVersion: v1
kind: Config
clusters:
  - name: $c
    cluster:
      server: $server
      certificate-authority-data: $ca
users:
  - name: orbit-query-$c
    user:
      token: $token
contexts:
  - name: $c
    context:
      cluster: $c
      user: orbit-query-$c
EOF
done
unset token
KUBECONFIG="$work/ota-main.yaml:$work/ota-sub.yaml:$work/cdn-main.yaml:$work/cdn-sub.yaml" \
  kubectl config view --flatten > kubeconfig   # orbit-infrastructure가 /etc/orbit-query/kubeconfig에 배치
rm -r "$work"
```

## 확인

`kubectl auth can-i`에서 `pods/exec`처럼 쓰면 이름이 `exec`인 파드를 묻는다. 하위 리소스는 `--subresource`로 묻는다.

```bash
for c in ota-main ota-sub cdn-main cdn-sub; do
  k() { kubectl --kubeconfig kubeconfig --context "$c" "$@"; }
  k get pods -A > /dev/null && echo "$c get pods -A ok"
  k auth can-i get pods --subresource=log -n monitoring    # yes
  k auth can-i get secrets -A                              # no
  k auth can-i get configmaps -A                           # no
  k auth can-i delete pods -A                              # no
  k auth can-i create pods --subresource=exec -A           # no
done
```

## 재발급과 폐기

- 기한이 끝나기 전에 위 "kubeconfig 발급"을 다시 실행해 파일을 바꾼다. 이전 토큰은 기한까지 유효하다.
- 발급한 토큰을 모두 바로 무효로 하려면 ServiceAccount를 지운다. 토큰은 ServiceAccount UID에 묶여 있어 지우는 즉시 거부된다.
  Self Heal이 꺼져 있어 자동으로 다시 만들어지지 않는다. 계속 쓸 때는 Argo CD에서 `query-access`를 Sync한 뒤 새로 발급한다.

  ```bash
  kubectl --kubeconfig ~/.kube/orbit-<클러스터>.yaml -n monitoring delete serviceaccount orbit-query
  ```

- 반납할 때는 `clusters/<클러스터>/apps/kustomization.yaml`에서 `../../common/query-access`를 빼는 PR을 올린다.
  Prune이 꺼져 있어 리소스가 남으므로, 머지 뒤 클러스터마다 손으로 지운다.

  ```bash
  kubectl --kubeconfig ~/.kube/orbit-<클러스터>.yaml -n argocd delete application query-access
  kubectl --kubeconfig ~/.kube/orbit-<클러스터>.yaml delete -k addons/query-access
  ```

  astra의 kubeconfig 파일 삭제는 orbit-infrastructure 쪽 반납 절차에서 한다.
