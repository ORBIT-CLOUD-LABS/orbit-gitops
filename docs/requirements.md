# 요구사항 참조

요구사항의 원본(source of truth)은 orbit 레포 `docs/`에 있다. 이 레포에 복사하지 않는다.

## 위치

| 항목 | 값 |
| --- | --- |
| 레포 | https://github.com/ORBIT-CLOUD-LABS/orbit |
| 경로 | `docs/` |

## 읽는 방법

1. 로컬에 있으면 읽기 전에 `git -C ../orbit pull`로 최신화한다.
2. 로컬에 없으면 GitHub에서 읽는다.

   ```bash
   # 파일 목록
   gh api repos/ORBIT-CLOUD-LABS/orbit/contents/docs --jq '.[].name'
   # 파일 내용
   gh api repos/ORBIT-CLOUD-LABS/orbit/contents/docs/<파일명> -H 'Accept: application/vnd.github.raw'
   ```

3. 둘 다 안 되면 추측해서 작성하지 말고 사용자에게 요구사항을 요청한다.

## Phase2 문서

| 문서 | 이 레포에서 보는 내용 |
| --- | --- |
| `flow.md` | Edge 구성·Edge 목록·서버 설정 키(`orbit.cdn.*`, `orbit.signing.*`)·S3·RDS(§0), Edge 헬스체크(§2 ⑤ 아래), Edge nginx 설정(§2 ⑥), 다운로드 차단과 퍼지(§2 ⑥ 아래), 인증·비밀값(§5), 정해진 값(§7) |
| `infrastructure.md` | 노드·배치(§1~2), 모니터링 VM(§3), Vault(§4), 리버스 프록시 nginx(§5), 네트워크·방화벽·VIP(§7) |
| `api.md`, `api-spec.md` | Edge가 부르는 내부 API(차단 목록, 퍼지 목록)와 서버 내부 작업(Edge 목록 설정, 헬스체크, URL 서명)처럼 배포 설정과 닿는 부분만 참고 |
| `전체구성.md` | 클러스터 안팎 구성 요약 |

- 앱 흐름·설정 값은 `flow.md`, 노드·네트워크·외부 서비스 배치는 `infrastructure.md`를 따른다.
- 두 문서가 서로 다르거나 이 레포의 선언과 다르면 임의로 고르지 말고 질문한다.

## 값이 정해진 곳

처음에 미확정으로 두었던 값은 모두 정해졌다. 실제 값은 이 레포의 선언에 있다.

| 값 | 선언 | 설명 |
| --- | --- | --- |
| Edge 이름·좌표·`base-url`, 기본 Edge | `ota/base/cdn-edges.yaml` | [ota.md](ota.md) |
| S3 버킷·리전 | `ota/base/kustomization.yaml`, `cdn/base/kustomization.yaml` | [ota.md](ota.md), [cdn.md](cdn.md) |
| RDS 주소, S3 인터페이스 엔드포인트 | Vault. 이 레포에 두지 않는다 | [ota.md](ota.md#비밀값-vault) |
| 앱 namespace | `ota`, `cdn` | [ota.md](ota.md), [cdn.md](cdn.md) |
| 외부 노출 | 클러스터 VIP의 Traefik NodePort 30080과 Ingress | [ota.md](ota.md#요청-흐름), [cdn.md](cdn.md#요청-경로) |

헬스체크 주기, `fallback-count`, `signed-url-ttl`처럼 이 레포에서 바꾸지 않은 값은 orbit-server 기본값을 쓴다.

## 규칙

- 배포 선언을 작성하기 전에 관련 요구사항을 먼저 읽는다.
- 요구사항 문서는 읽기만 한다. orbit 레포를 수정하지 않는다. 오류를 발견하면 orbit 레포에 Issue로 올린다.
- 요구사항이 모호하거나 이 레포의 선언과 다르면 임의로 해석하지 말고 질문한다.
- Phase1 선언과 기록은 이전 이력에서 참고만 한다. Phase2 값의 근거로 쓰지 않는다.
