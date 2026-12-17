# 장애 주입 권한

io의 장애 스크립트(orbit-loadtest `infra-fault/orbit-fault.sh`, #96)는 astra에서 클러스터마다 kubeconfig 하나로
파드를 강제 삭제하고 Deployment 개수를 바꾼다(0개 ↔ 원래 개수). 이 문서는 그 kubeconfig에 주는 권한과 발급·폐기 방법을 다룬다.
astra의 `orbit-fault` 계정과 kubeconfig 파일 배치(`/etc/orbit-fault/kube/orbit-<클러스터>.yaml`)는 orbit-infrastructure가 맡는다.

## 구성

| 항목 | 값 |
| --- | --- |
| 선언 | `clusters/<클러스터>/apps/fault-injection.yaml` → `addons/fault-injection/<클러스터>` (프로젝트 `orbit-k3s-addons`) |
| 주체 | ServiceAccount `kube-system/orbit-fault` |
| 권한 | ClusterRole `orbit-fault`를 RoleBinding으로 서비스 namespace와 `kube-system`에만 묶는다 |
| 서비스 namespace | `ota-main`·`ota-sub`는 `ota`, `cdn-main`·`cdn-sub`는 `cdn` |

| 리소스 | 동사 |
| --- | --- |
| `pods` | get, list, watch, delete |
| `deployments` | get, list, watch |
| `deployments/scale` | get, update, patch |

- secret·configmap 조회, 파드 생성, `pods/exec`, Deployment 삭제·수정은 주지 않는다.
- 장애 스크립트가 `kube-system`에서 다루는 것은 `traefik`뿐이다. 그래도 `deployments/scale`을 `resourceNames`로 좁히지 않는다.
  orbit-loadtest 설치 스크립트(`deploy/io/install.sh status --astra`)가 이름 없이 `kubectl auth can-i patch deployments/scale -n kube-system`으로 점검하는데,
  `resourceNames`가 있으면 이 질문에 `no`가 나온다. 그래서 `kube-system`의 다른 Deployment(`coredns` 등)도 개수를 바꿀 수 있다.
  io는 강제 명령으로 장애 스크립트만 부를 수 있고, 스크립트가 대상 목록을 제한한다.
- 업무 앱 Application(`orbit-server`, `cdn-edge`)은 Self Heal이 켜져 있어, 줄인 개수를 Argo CD가 Git 값으로 되돌릴 수 있다([sync-policy.md](sync-policy.md)).

## kubeconfig 발급

토큰은 Secret(`kubernetes.io/service-account-token`)으로 만들지 않는다. TokenRequest(`kubectl create token`)로 기한을 정해 발급하면 클러스터에 저장되지 않는다.
기본 기한은 720h(30일)다. 시험 기간이 더 짧으면 그 기간에 맞춘다. 토큰 값은 문서·이슈·Git에 적지 않는다.

astra에서 클러스터 관리 kubeconfig(아래 예는 `~/.kube/orbit-<클러스터>.yaml`)로 클러스터마다 실행한다.

```bash
c=ota-main                                   # ota-main, ota-sub, cdn-main, cdn-sub
admin=~/.kube/orbit-$c.yaml
out=orbit-$c.yaml                            # orbit-infrastructure가 /etc/orbit-fault/kube/에 배치
umask 077

# 토큰과 실제 만료 시각. API 서버 --service-account-max-token-expiration이 있으면 요청보다 짧아진다
{ read -r exp; read -r token; } < <(kubectl --kubeconfig "$admin" -n kube-system create token orbit-fault \
  --duration=720h -o jsonpath='{.status.expirationTimestamp}{"\n"}{.status.token}{"\n"}')
echo "만료: $exp"

# 서버 주소와 CA는 관리 kubeconfig에서 가져온다
server=$(kubectl --kubeconfig "$admin" config view --minify --raw -o jsonpath='{.clusters[0].cluster.server}')
kubectl --kubeconfig "$admin" config view --minify --raw \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > "ca-$c.crt"

kubectl --kubeconfig "$out" config set-cluster "$c" --server="$server" --certificate-authority="ca-$c.crt" --embed-certs
kubectl --kubeconfig "$out" config set-credentials orbit-fault --token="$token"
kubectl --kubeconfig "$out" config set-context "$c" --cluster="$c" --user=orbit-fault
kubectl --kubeconfig "$out" config use-context "$c"
rm "ca-$c.crt"; unset token
```

`set-credentials --token`은 실행하는 동안 토큰이 프로세스 인자에 보인다. 다른 사용자가 없는 계정에서 실행한다.

## 확인

```bash
ns=ota                                       # cdn 클러스터는 cdn
k() { kubectl --kubeconfig "$out" auth can-i "$@"; }
k delete pods -n $ns                         # yes
k patch deployments/scale -n $ns             # yes
k update deployments/scale -n kube-system    # yes
k get secrets -n $ns                         # no
k delete deployments -n $ns                  # no
k create pods -n $ns                         # no
k create pods/exec -n $ns                    # no
```

io에서는 `./deploy/io/install.sh <io> status --astra <astra>`의 kubeconfig 점검이 모두 `[ok]`여야 한다.

## 재발급과 폐기

- 기한이 끝나기 전에 위 "kubeconfig 발급"을 다시 실행해 파일을 바꾼다. 이전 토큰은 기한까지 유효하다.
- 발급한 토큰을 모두 바로 무효로 하려면 ServiceAccount를 지운다. 토큰은 ServiceAccount UID에 묶여 있어 지우는 즉시 거부된다.
  Argo CD가 다음 동기화 때 새 UID로 다시 만들므로, 계속 쓸 때는 새로 발급한다.

  ```bash
  kubectl --kubeconfig "$admin" -n kube-system delete serviceaccount orbit-fault
  ```

- 시험을 끝내고 반납할 때는 `clusters/<클러스터>/apps/kustomization.yaml`에서 `fault-injection.yaml`을 빼는 PR을 올린다.
  Prune이 꺼져 있어 리소스가 남으므로, 머지 뒤 클러스터마다 손으로 지운다.

  ```bash
  kubectl --kubeconfig "$admin" -n argocd delete application fault-injection
  kubectl --kubeconfig "$admin" delete -k addons/fault-injection/$c
  ```

  astra의 kubeconfig 파일 삭제는 orbit-infrastructure 쪽 반납 절차에서 한다.
