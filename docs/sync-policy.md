# 자식 Application Sync 정책

클러스터마다 Argo CD가 있고, root Application `orbit-k3s-root`가 이 저장소 `main`의
`clusters/<클러스터 이름>/apps/`를 읽는다. root와 AppProject는 orbit-infrastructure에서 관리한다.
저장소는 공개라서 Argo CD는 인증 없이 읽는다(Deploy Key 없음).

| 클러스터 | 자식 Application | 프로젝트 | 읽는 경로 |
| --- | --- | --- | --- |
| `ota-main`, `ota-sub` | `orbit-server` | `orbit-k3s-workloads` | `ota/main`, `ota/sub` (캠페인 대시보드 포함) |
| `cdn-main`, `cdn-sub` | `cdn-edge` | `orbit-k3s-workloads` | `cdn/main`, `cdn/sub` |
| 4개 모두 | `external-secrets` | `orbit-k3s-addons` | ESO Helm chart (`clusters/common/external-secrets`) |
| | `external-secrets-vault` | `orbit-k3s-addons` | `addons/external-secrets/<클러스터>` |
| | `kube-state-metrics` | `orbit-k3s-addons` | kube-state-metrics Helm chart (`clusters/common/monitoring`) |
| | `monitoring-agent` | `orbit-k3s-addons` | `addons/monitoring/<클러스터>` |
| | `fluent-bit`, `fluent-bit-events` | `orbit-k3s-addons` | Fluent Bit Helm chart (`clusters/common/fluent-bit`), `addons/fluent-bit/<클러스터>` ([fluent-bit.md](fluent-bit.md)) |
| | `fault-injection` | `orbit-k3s-fault-injection` | `addons/fault-injection/ota`, `addons/fault-injection/cdn` ([fault-injection.md](fault-injection.md)) |
| | `query-access` | `orbit-k3s-addons` | `addons/query-access` (`clusters/common/query-access`, [query-access.md](query-access.md)) |

자식 Application은 다음을 기본으로 한다.

| 항목 | 애드온 (ESO, Fluent Bit, 지표 수집, 장애 주입·분석 권한) | 업무 앱 (`orbit-server`, `cdn-edge`) |
| --- | --- | --- |
| 자동 Sync | `automated.enabled: true` | `automated.enabled: true` |
| Prune | `false` | `false` |
| Self Heal | `false` | `true` |
| 실패 재시도 | 5회, 5초부터 2배씩 증가, 최대 간격 3분 | 같음 |
| 삭제 연쇄 finalizer | 추가하지 않음 | 추가하지 않음 |
| Namespace 생성 | infrastructure가 생성. `CreateNamespace=true` 사용하지 않음 | 같음 |

Git 변경은 자동 배포된다. 업무 앱은 클러스터에서 직접 바꾼 값(replica 등)을 Self Heal로
Git 값으로 되돌린다. 애드온은 Self Heal을 켜지 않아 다음 동기화 때 Git 값으로 돌아갈 수 있다.
Prune이 꺼져 있으므로 Git에서 파일을 지워도 기존 리소스가 자동 삭제되지는 않는다. 수동 삭제는 별도 작업이다.

ESO Helm Application은 큰 CRD의 client-side apply annotation 한도를 피하도록
`ServerSideApply=true`를 사용한다. `Replace=true`나 `Force=true`는 사용하지 않는다.
이 옵션을 모든 자식 Application에 일괄 적용하지는 않는다.

자동 Sync를 멈출 때는 해당 자식 Application의 Git 선언에서 `enabled: false`로
변경한다. root만 멈춰도 이미 생성된 자식의 자동 Sync는 계속될 수 있다.

한 PR에 ESO와 연결 선언을 함께 담을 수 있다. 별도 Application 간 sync-wave만으로
ESO CRD·webhook·Store가 준비됐다고 판단하지 않는다. 첫 배포 결과는 ESO 준비 →
ClusterSecretStore `Ready=True` → ExternalSecret `Ready=True`와 Secret 생성 순으로
확인하고, CRD가 없어 실패한 동기화는 CRD 준비 후 재시도한다.

## 롤백

롤백은 `main`에서 되돌릴 커밋을 Git revert하는 PR로 한다. 머지되면 Main·Sub의 자동 Sync가 되돌린 선언을 적용한다.
Prune이 꺼져 있으므로 되돌린 선언에서 빠진 리소스는 별도로 정리한다.
Argo CD 화면의 History·Rollback은 쓰지 않는다. 자동 Sync가 켜져 있어 다음 동기화에서 Git 값으로 다시 바뀌고,
Git과 클러스터가 어긋난 상태가 남는다.

운영 버전 표시용 GHCR `prod` 태그는 Sync에 쓰이지 않는다. 움직이는 방식은 [prod-tag.md](prod-tag.md).

### CDN Edge HPA 롤백

HPA는 CDN Sub에만 있다. CDN Main은 Edge마다 파드 2개 고정이라 이 절차의 대상이 아니다.

1. `cdn/sub`에서 HPA 선언(`hpa.yaml`)을 빼고 엣지별 고정 `replicas: 2`를 넣는 PR을 머지한다.
2. cdn-sub의 Argo CD `cdn-edge`에서 되돌린 Git 리비전이 적용됐는지 확인한다.
   HPA는 `prune: false` 때문에 남아 있을 수 있으므로, 해당 리비전의 렌더링에 아래 HPA 3개가 없는지 확인한다.
3. cdn-sub의 kubeconfig context 이름을 `cdn_sub_context`에 지정하고 다음 명령을 실행한다.

   ```bash
   kubectl --context "${cdn_sub_context:?cdn-sub context를 지정하세요}" -n cdn \
     delete hpa edge-seoul edge-daejeon edge-busan --ignore-not-found
   ```

4. cdn-sub에서 위 HPA 3개가 사라졌고, 서울·대전·부산 Deployment의 `spec.replicas`가 2이며
   각 Deployment의 `READY`가 `2/2`인지 확인한다. 파드 수가 남아 있던 HPA에 의해 바뀌었다면
   HPA를 정리한 후 Argo CD에서 되돌린 리비전을 다시 Sync한다.
