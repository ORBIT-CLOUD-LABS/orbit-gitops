# 배포 PR 봇 머지

orbit-server·orbit-visualization·orbit-cdn-edge 릴리스 봇(GitHub App `orbit-cloud-gitops-bot`)이 연 배포 PR은 `manifest-checks`가 통과하면 봇이 머지한다.
배포의 사람 승인은 각 앱 저장소 `develop` → `main` PR 한 번이다. 그 PR 머지가 배포 승인이다.

| 앱 | 배포 브랜치 | 바꾸는 이미지 항목 |
| --- | --- | --- |
| orbit-server | `release/orbit-server-<버전>` | `ghcr.io/orbit-cloud-labs/orbit-server` |
| orbit-visualization (캠페인 대시보드) | `release/orbit-visualization-<버전>` | `ghcr.io/orbit-cloud-labs/orbit-visualization` |
| orbit-cdn-edge (CDN Edge) | `release/orbit-cdn-edge-<버전>` | `ghcr.io/orbit-cloud-labs/orbit-cdn-edge` (`cdn/base`) |

- 사람이 연 PR, 사람이 커밋을 더한 배포 PR은 지금처럼 승인 1명이 있어야 머지된다. 그때는 그 승인이 배포 승인이다.
- `manifest-checks`가 실패한 배포 PR은 봇도 머지할 수 없다. 이 검사는 누구도 우회하지 않는다.

## 흐름

워크플로 `.github/workflows/deploy-pr-merge.yml`

1. 배포 PR에서 `Manifest Checks`가 끝나면 `workflow_run`으로 돈다. `release/orbit-server-*`·`release/orbit-visualization-*`·`release/orbit-cdn-edge-*` 브랜치이고 검사가 성공했을 때만 잡이 실행된다.
2. App 토큰을 만들고 아래를 모두 확인한다. 하나라도 아니면 머지하지 않고 끝난다(실패가 아니라 건너뜀, 실행 요약에 이유가 남는다).
   - 그 브랜치의 `main` 대상 PR이 열려 있다
   - PR 머리가 검사한 커밋과 같다 (검사 뒤 push가 있으면 새 검사가 다시 이 워크플로를 부른다)
   - PR을 연 사람과 모든 커밋 작성자가 `orbit-cloud-gitops-bot[bot]`이다
   - 바뀐 파일이 `ota/base/kustomization.yaml`(CDN Edge는 `cdn/base/kustomization.yaml`) 하나이고, 바뀐 줄이 이미지 `newTag`·`digest`뿐이다
3. 검사한 커밋(`sha`)을 지정해 Merge commit으로 머지한다. 머지 커밋 제목은 `<PR 제목> (#번호)`다.
4. `main`이 바뀌면 Argo CD가 자동 Sync하고, `prod-tag.yml`이 `prod` 태그를 옮긴다.

PR 코드를 체크아웃하지 않고 GitHub API만 쓴다. `workflow_run`은 `main`에 있는 워크플로 파일로 돈다.

## 설정 (관리자, 한 번)

비밀값은 저장소 설정에만 두고 문서·이슈에 적지 않는다.

1. 이 저장소 변수 `GITOPS_APP_CLIENT_ID`, 시크릿 `GITOPS_APP_PRIVATE_KEY`
   - orbit-server에 넣은 것과 같은 App 값이다 (Settings → Secrets and variables → Actions)
2. App 권한은 orbit-server 릴리스와 같다: Contents, Pull requests 모두 Read and write
3. `main` ruleset을 둘로 나눈다 (Settings → Rules → Rulesets). 자세한 항목은 [manifest-checks.md](manifest-checks.md)의 "Ruleset 설정"
   - 승인 규칙 ruleset: Bypass list에 `orbit-cloud-gitops-bot`, 모드는 **For pull requests only**
   - `manifest-checks` 필수 검사 ruleset: Bypass list 비움
4. 배포 브랜치 ruleset: 대상 `release/orbit-server-*`, `release/orbit-visualization-*`, `release/orbit-cdn-edge-*`, Restrict creations·Restrict updates 켜기, Bypass list에 `orbit-cloud-gitops-bot`(Always)
   - 봇만 배포 브랜치를 만들고 고칠 수 있게 한다. 사람이 배포 PR을 고쳐야 하면 `task/*` 브랜치로 따로 PR을 연다

## 설정 뒤 확인

1. orbit-server·orbit-visualization 릴리스 → 배포 PR에서 `manifest-checks` 통과 → `Deploy PR merge`가 PR을 머지하고, Argo CD에서 OTA Main·Sub가 새 digest로 바뀌는지 (orbit-cdn-edge는 CDN Main·Sub)
2. 사람이 연 PR → `Deploy PR merge` 잡이 건너뛰어지고, 승인 없이는 머지 버튼이 막혀 있는지
3. 실행 요약에서 머지한 PR 번호와 커밋을 확인한다
