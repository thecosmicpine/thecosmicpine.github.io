---
layout: post
title: "GitHub App 개인 키 없이 Actions에서 토큰 받는 법, 워크로드 페더레이션 정책 짜는 기준과 워크플로에서 바꿀 세 곳"
date: 2026-12-24 11:50:00 +0900
categories: ["DevOps"]
tags: ["깃허브액션", "깃허브앱", "OIDC", "시크릿관리", "CI보안"]
permalink: /posts/2026-12-24-github-app-workload-federation-actions/
description: "GitHub App 개인 키를 Actions 시크릿에 두지 않고 워크플로의 OIDC 토큰으로 앱 토큰을 받는 법. 12월 18일 공개 미리보기 대상 조건, 정책을 좁게 짜는 기준, 워크플로에서 고칠 세 곳과 401 오류 점검까지."
image: /assets/img/posts/2026-12-24-github-app-workload-federation-actions.png
mermaid: true
---

다른 저장소에 PR을 올리거나 조직 저장소 여러 곳을 한꺼번에 고치는 워크플로는 `GITHUB_TOKEN`만으로는 손이 닿지 않는다. 그래서 GitHub App을 하나 만들어 그 개인 키(.pem)를 Actions 시크릿에 넣어 두는데 이 키는 따로 챙겨 바꾸지 않으면 처음 넣은 그대로 남는다. 12월 18일부터는 이 키 없이 실행마다 새로 나오는 OIDC 토큰으로 앱 토큰을 받을 수 있다(공개 미리보기). 이 글을 보면 우리 앱이 대상인지, 정책을 얼마나 좁게 걸지, 워크플로 어디를 고칠지 바로 정할 수 있다.

{: .summary }
> - 같은 조직 저장소에서 도는 워크플로라면 **조직이 가진 비공개 GitHub App**의 설치 토큰을 개인 키 없이 받을 수 있다.
> - 정책 하나에는 **저장소 1곳·워크플로 파일 1개·브랜치 1개**만 들어간다. 앱 하나에 정책은 **10개**까지다.
> - 워크플로에서는 `private-key`를 지우고 앱을 `client-id`로 가리킨 뒤 **`id-token: write`**를 더하고 액션을 **v3.5.0** 이상으로 올린다.

## 바뀐 것: 시크릿 속 개인 키 대신 실행마다 새로 받는 토큰

지금까지는 워크플로가 시크릿에서 개인 키를 꺼내 서명한 토큰(JWT)을 만들고 그걸로 앱 설치 토큰을 받았다. 이제는 실행마다 GitHub가 새로 내주는 OIDC 토큰이 개인 키 자리를 대신한다. 이 토큰에는 어느 저장소의 어느 워크플로 파일이 어느 브랜치에서 무슨 이벤트로 돌았는지가 적혀 있다. 앱에 걸어 둔 정책 하나와 이 값들이 다 맞아야 설치 토큰이 나온다.

받은 설치 토큰은 1시간 뒤 만료된다. `actions/create-github-app-token` 액션은 잡이 끝나는 시점에 토큰을 바로 회수하기도 한다. 저장소에 오래 머무는 비밀이 하나 줄고 키를 주기적으로 바꾸는 일도 같이 사라진다.

## 먼저 볼 것: 조직이 가진 비공개 앱인가

미리보기라 조건이 좁다. 앱 주인이 조직이어야 하고 설치 범위가 그 조직 안으로 묶인 비공개 앱(설정 이름 'Only on this account')이어야 한다. 워크플로도 같은 조직 저장소에 있어야 한다. 토큰을 내주는 쪽은 아직 GitHub Actions 하나뿐이다.

OIDC 토큰으로 부를 수 있는 API도 설치 토큰 만들기와 앱·설치 정보 조회 몇 가지로 한정된다. 설치 토큰만 받아 쓰는 워크플로라면 걸릴 일이 거의 없다. 앱 자격으로 그 밖의 API를 부르는 단계가 있다면 그 부분에는 여전히 개인 키가 필요하다. 정책이 하나라도 걸려 있는 동안에는 앱을 공개로 바꾸거나 다른 계정에 넘길 수 없다. 그러려면 정책부터 지운다.

```mermaid
flowchart TD
  A[개인 키 쓰는 워크플로] --> B{조직 소유 비공개 앱?}
  B -- 아니오 --> X[개인 키 유지]
  B -- 예 --> C{같은 조직 저장소?}
  C -- 아니오 --> X
  C -- 예 --> D{설치 토큰만 쓰나?}
  D -- 아니오 --> X
  D -- 예 --> E[정책 만들고 옮기기]
```

## 정책은 좁게: 파일 하나, 브랜치 하나, 이벤트는 골라서

정책은 조직 소유자나 앱 관리자가 만든다. 조직 Settings > Developer settings > Registered GitHub Apps에서 앱 옆 Edit를 누른다. 왼쪽 Credentials를 열고 Workload federation 탭에서 New policy를 누르면 된다.

정책 하나에는 저장소 한 곳, 워크플로 파일 하나, 브랜치 하나만 넣는다. 같은 파일을 `main`과 `release`에서 돌리면 정책이 두 개 든다. 정책은 실행을 처음 띄운 파일만 맞춰 보기 때문에 재사용 워크플로 하나를 넣는 걸로는 안 된다. 그걸 부르는 파일마다 정책을 하나씩 만들어야 하니 10개 한도가 생각보다 빨리 찬다.

| 정책 칸 | 넣을 값 예 | 왜 |
|---|---|---|
| 저장소·워크플로 파일·브랜치 | `infra` 저장소, `.github/workflows/release.yml`, `main` | 셋이 다 맞는 실행만 토큰을 받는다 |
| 트리거 이벤트 | Selected events에서 `push`, `workflow_dispatch` | 쓰기 권한 없는 사람이 띄우는 이벤트를 뺀다 |
| 추가 클레임 | `environment` = `production` | 그 환경에 승인자를 걸어 두면 승인 뒤에만 토큰이 나온다 |

{: .warning }
브랜치만 맞춰 두면 `pull_request_target`, `issue_comment`, `workflow_run`처럼 쓰기 권한이 없는 사람도 일으킬 수 있는 이벤트가 같은 브랜치 실행으로 들어와 정책을 통과할 수 있다. 트리거 이벤트는 All events 대신 Selected events로 두고 워크플로가 실제로 쓰는 것만 고른다.

정책에 넣은 워크플로 파일이나 그 파일이 돌리는 스크립트를 고칠 수 있으면 누구든 앱 권한을 그대로 쓸 수 있다. 그 브랜치에는 규칙(rulesets)을 걸어 PR 리뷰를 필수로 하고 강제 푸시를 막는다. 정책에 넣은 워크플로는 모두 같은 앱 권한을 함께 쓰니 필요한 권한이나 저장소가 다르면 앱을 따로 만드는 편이 안전하다.

{: .interpret }
앱 하나에 정책 10개, 정책마다 파일 하나·브랜치 하나라는 틀을 보면 이 기능은 앱 하나를 수십 개 저장소가 돌려 쓰는 구조보다 배포·설정 동기화처럼 정해진 몇 개 워크플로만 앱을 쓰는 조직에 더 잘 맞는다.

## 워크플로에서 바꿀 세 곳

앱의 클라이언트 ID는 앱 설정 화면에 있다. 저장소나 조직 변수에 `APP_CLIENT_ID` 같은 이름으로 넣어 두고 아래 세 곳을 고친다.

1. `actions/create-github-app-token`을 `@v3`로 두거나 `v3.5.0` 이상으로 고정한다. 그보다 낮은 버전은 OIDC를 지원하지 않는다.
2. `private-key` 줄을 지운다. 앱을 `app-id`로 가리키고 있었다면 `client-id`로 바꾼다. `app-id`로는 OIDC가 안 된다.
3. 잡의 `permissions`에 `id-token: write`를 넣는다. 원래 `permissions`가 없던 워크플로라면 적지 않은 권한이 모두 막히니 `contents: read`처럼 잡이 쓰던 권한도 같이 적는다.
{: .steps }

```yaml
jobs:
  sync:
    runs-on: ubuntu-latest
    permissions:
      contents: read          # 원래 permissions가 없던 워크플로면 같이 적는다
      id-token: write         # OIDC 토큰 요청용
    steps:
      - id: app-token
        uses: actions/create-github-app-token@v3   # v3.5.0 이상
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}     # private-key 줄은 지운다
          permission-contents: write               # 앱 권한 중 쓸 것만
          permission-pull-requests: write
```

`id-token: write`는 OIDC 토큰을 달라고 할 수 있게 해 줄 뿐 저장소 쓰기 권한과는 상관없다. 넓어지기 쉬운 쪽은 설치 토큰이다. 잡의 `permissions`는 `GITHUB_TOKEN`에만 걸려서 손대지 않으면 앱 설치에 준 권한이 설치 토큰에 다 따라온다. 그래서 위 예처럼 `permission-contents: write` 같은 입력으로 쓸 권한만 적어 둔다.

## 옮긴 뒤 할 일과 401이 날 때

처음에는 위험이 적은 워크플로 하나로 정책과 브랜치 보호가 제대로 걸리는지 보고 나머지를 옮긴다. 개인 키를 쓰던 워크플로를 다 옮겼으면 Actions 시크릿에서 키를 지운다. 앱 설정에서 마지막 개인 키 하나는 지워지지 않는다. 그래도 GitHub에는 공개 키만 남아 있어서 팀이 내려받아 둔 .pem 사본까지 지우면 그 키로 앱 인증을 할 방법이 없어진다.

| 증상 | 먼저 볼 곳 |
|---|---|
| `401 Federated credential authentication failed` | 실행의 저장소·브랜치·워크플로 파일·이벤트 중 정책과 다른 값이 있는지 |
| OIDC 토큰을 못 받는다 | 잡 `permissions`에 `id-token: write`가 있는지 |
| 액션이 개인 키를 달라고 한다 | `app-id` 대신 `client-id`를 썼는지, 액션이 v3.5.0 이상인지 |

키와 사본까지 정리하면 Actions에서 이 앱 토큰을 받을 수 있는 실행은 Workload federation 탭의 정책 목록으로 좁혀진다. 보안 점검에서 "이 앱 권한은 어느 워크플로가 쓰나"를 물으면 그 정책 목록이 답이 된다. 같은 Credentials 화면의 Key pairs 탭에서 개인 키가 다시 늘지 않았는지만 함께 보면 된다.

<details markdown="1">
<summary>출처 5곳</summary>

- GitHub Changelog, 「GitHub Apps now trust Actions workflows as credentials」(2026-12-18): [blog.github.com](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- GitHub Docs, 「Creating a workload federation policy for a GitHub App」: [docs.github.com](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)
- GitHub Docs, 「Configuring workload federation for GitHub Apps」: [docs.github.com](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)
- actions/create-github-app-token, 「README」: [github.com](https://github.com/actions/create-github-app-token)
- actions/create-github-app-token, 「v3.5.0 릴리스 노트」(2026-12-18): [github.com](https://github.com/actions/create-github-app-token/releases/tag/v3.5.0)

</details>
