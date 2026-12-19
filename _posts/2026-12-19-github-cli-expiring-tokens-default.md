---
layout: post
title: "GitHub CLI 토큰 만료 대응, gh 2.108로 다시 로그인하기 전에 스크립트·Git·코딩 에이전트에서 확인할 것"
date: 2026-12-19 11:50:00 +0900
categories: ["DevOps"]
tags: ["깃허브CLI", "토큰만료", "OAuth", "코딩에이전트", "보안운영"]
permalink: /posts/2026-12-19-github-cli-expiring-tokens-default/
description: "GitHub CLI 2.108부터 새 로그인은 몇 시간 뒤 만료되는 토큰을 받는다. 토큰을 복사해 쓰는 스크립트·Git·코딩 에이전트가 끊기지 않게 점검하는 순서와 만료 없는 토큰을 남길 환경을 고르는 기준."
image: /assets/img/posts/2026-12-19-github-cli-expiring-tokens-default.png
mermaid: true
---

`gh auth login`은 한 번 해 두면 몇 달이고 다시 할 일이 없었다. 그런데 12월 16일 나온 GitHub CLI 2.108부터는 새로 로그인할 때 받는 토큰이 달라진다. 몇 시간 뒤 만료되는 토큰을 받고 gh가 뒤에서 새것으로 갈아 끼운다. 다시 로그인하기 전에 무엇을 점검하고 어떤 환경은 예전처럼 만료 없는 토큰으로 남길지 이 글을 보고 정할 수 있다.

{: .summary }
> - gh **2.108**부터 브라우저로 새로 로그인하면 **몇 시간짜리 토큰**을 받고 gh가 알아서 새로 받는다. 이미 해 둔 로그인은 그대로 동작한다.
> - 토큰을 한 번 복사해 두고 쓰는 스크립트·도구는 만료되면 멈춘다. 쓸 때마다 **`gh auth token`**을 다시 부르게 바꾼다.
> - 같은 설정을 여러 컨테이너가 나눠 쓰면 **곳마다 따로 로그인**하고 토큰을 오래 쥐어야 하는 도구가 있는 환경만 **`--no-expiring`**으로 로그인한다.

## 새 토큰은 짧게 쓰고 뒤에서 갈아 끼운다

이번 변화는 브라우저로 `gh auth login`을 새로 할 때만 적용된다. 이미 로그인해 둔 토큰은 그대로 쓸 수 있고 `--with-token`으로 넣은 토큰이나 `GH_TOKEN` 같은 환경변수 토큰도 그대로다. 10월에 나온 2.103부터 `--expiring`을 붙이면 쓸 수 있던 방식이 이번에 기본값이 됐다.

새 토큰은 두 개가 한 쌍이다. 요청에 쓰는 접근 토큰은 몇 시간 안에 만료되고 gh는 그 전에 갱신용 토큰(refresh token)으로 새 쌍을 받아 온다. 한 번 갱신하면 이전 쌍은 곧바로 못 쓴다. 그래서 접근 토큰 하나가 새어 나가도 금방 쓸모가 없어진다.

<div class="stat-row">
  <div class="stat"><b>8시간</b><span>만료형 OAuth 토큰의 접근 토큰 수명(GitHub 문서)</span></div>
  <div class="stat"><b>6개월</b><span>안 쓰면 갱신용 토큰도 만료</span></div>
  <div class="stat"><b>3.23</b><span>만료 토큰을 주는 GHES 최소 버전</span></div>
</div>

github.com과 ghe.com은 바로 적용되고 GitHub Enterprise Server는 3.23부터 만료 토큰을 준다. 그보다 낮은 서버에서는 경고만 띄우고 예전처럼 로그인된다. 2.108에는 보안 취약점 두 건 수정도 들어 있으니 로그인 방식을 바꾸지 않더라도 버전은 올려 두는 편이 낫다.

## 토큰을 복사해 둔 곳이 먼저 끊긴다

gh가 직접 쥐고 있는 토큰은 알아서 새로 받으니 평소 쓰는 명령은 달라질 게 없다. `gh auth token` 결과를 한 번 받아 환경변수나 시크릿에 넣어 두고 계속 쓰는 스크립트는 사정이 다르다. 그 사본은 gh가 대신 갱신해 줄 수 없어서 만료되는 순간 인증 오류가 난다. 토큰이 필요할 때마다 `gh auth token`을 다시 부르게 고치면 gh가 그때그때 살아 있는 토큰을 건네준다.

환경변수 쪽은 하나 더 볼 게 있다. `GH_TOKEN`이 설정돼 있으면 gh는 저장된 로그인 대신 그 값을 쓴다.

{: .interpret }
셸 시작 파일에 `export GH_TOKEN=$(gh auth token)`처럼 적어 두었다면 터미널을 오래 열어 둔 날 gh 명령까지 같이 막힐 수 있다.

Git도 같은 일을 겪는다. HTTPS로 push·pull을 한다면 `gh auth setup-git`으로 gh를 Git 자격 증명 도우미(credential helper)로 지정해 둬야 Git이 만료된 사본 대신 gh에게서 새 토큰을 받는다. Git은 2.46 이상으로 올려 둔다. 그래야 gh가 만료될 토큰에 표시를 해 둬서 다른 캐시 도우미가 수명이 끝난 토큰을 붙잡고 있지 않는다.

그래도 push가 계속 막히면 맥 키체인이나 Git Credential Manager 같은 다른 도우미가 옛 토큰을 들고 있을 수 있다. 아래 명령은 그 호스트에 저장된 자격 증명을 설정된 모든 도우미에서 지운다.

```shell
printf 'protocol=https\nhost=github.com\n\n' | git credential reject
```

## 코딩 에이전트와 컨테이너에서 gh가 끊기는 세 경우

첫째는 시간 제한이다. 갱신용 토큰은 쓸 때마다 바뀌어서 gh가 새 토큰을 받는 도중에 꺼지면 서버 쪽은 이미 새 토큰으로 넘어갔을 수 있다. 그러면 gh에는 못 쓰는 옛 토큰만 남아 다시 로그인해야 한다. 에이전트가 gh 명령에 짧은 시간 제한을 걸어 두면 이런 일이 생길 수 있으니 쓰는 에이전트를 최신판으로 유지한다.

둘째는 샌드박스다. gh는 받은 토큰을 설정 폴더와 상태 폴더, 시스템 키체인에 적어 둬야 하는데 코딩 에이전트 샌드박스 중에는 이런 쓰기를 막는 것이 많다. 토큰을 갱신하거나 저장하지 못했다는 경고가 보이면 에이전트 설정에서 그 폴더 쓰기를 열어 준다. 그게 안 되면 gh만 샌드박스 밖에서 돌린다.

개발 컨테이너마다 같은 gh 설정 폴더를 복사해 쓰는 것도 탈이 난다. 이러면 제일 먼저 새 토큰을 받은 곳만 살고 나머지는 다시 로그인해야 한다. 컨테이너마다 따로 로그인해 두고 그게 번거로운 곳만 만료 없는 토큰을 쓴다.

## 다시 로그인하기 전에 토큰 사본부터 찾는다

기존 로그인은 만료가 없는 토큰이라 그대로 둬도 돌아가지만 GitHub은 한 번 로그아웃했다가 다시 로그인하라고 권한다. 예전 토큰은 직접 폐기하기 전까지 새어 나가면 계속 쓰일 수 있다. `gh auth logout`은 지금 토큰을 폐기하고 Git 도우미에 저장된 그 호스트 자격 증명까지 지운다.

{: .warning }
로그아웃하는 순간 예전 토큰을 복사해 둔 스크립트, CI 시크릿, 클라우드 코딩 에이전트 연결이 한꺼번에 끊긴다. 어디에 붙여 두었는지 먼저 적어 두고 다시 연결할 준비를 마친 뒤 로그아웃한다.

1. `gh --version`으로 2.108 이상인지 보고 낮으면 쓰던 설치 방법으로 올린다
2. 예전 토큰을 복사해 둔 곳(스크립트·시크릿·에이전트 설정)을 적어 둔다
3. `gh auth logout` 뒤 `gh auth login`으로 다시 로그인한다
4. `gh auth status`에 "Expiring token that gh refreshes automatically"와 만료 시각이 보이는지 확인한다
5. HTTPS로 Git을 쓰면 `gh auth setup-git`을 돌리고 적어 둔 곳은 `gh auth token`을 매번 읽게 고쳐 다시 연결한다
{: .steps }

## 만료 없는 토큰으로 남길 환경 고르기

토큰을 한 번 읽어 오래 쥐고 있는 도구가 있으면 만료 토큰이 오히려 번거롭다. 설정을 여러 곳이 나눠 쓰는데 곳마다 로그인하기 어려울 때도 마찬가지다. 그런 환경에서만 `gh auth login --no-expiring`으로 로그인하고 매번 붙이기 싫으면 `gh config set expiring_credentials disabled`로 기본값을 끈다. 이미 만료 토큰으로 로그인했다면 `gh auth refresh --expiring=false`로 바꿀 수 있다. 10월에 쓰던 `gh auth login --expiring` 옵션은 이제 붙여도 달라지는 게 없다.

```mermaid
flowchart TD
  A[새로 로그인] --> B{토큰 복사해 쓰나}
  B -- 아니오 --> C{설정 여러 곳 공유}
  B -- 예 --> D{매번 읽게 고치나}
  D -- 예 --> C
  D -- 아니오 --> E[만료 끄고 로그인]
  C -- 예 --> F[곳마다 로그인]
  C -- 아니오 --> G[만료 토큰 그대로]
```

gh 밖에서도 만료 토큰이 기본이 된다. 2027년 1월 5일부터 GitHub.com에 새로 등록하는 GitHub 앱과 OAuth 앱은 만료되는 사용자 토큰만 쓸 수 있다. 토큰을 필요할 때마다 새로 받아 쓰는 구조로 지금 스크립트를 고쳐 두면 내년에 직접 만드는 GitHub 연동 도구도 같은 방식으로 바로 맞출 수 있다.

<details markdown="1">
<summary>출처 7곳</summary>

- GitHub Changelog, 「GitHub CLI: Expiring tokens by default for new sign-ins」(2026-12-16): [github.blog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
- GitHub Changelog, 「GitHub CLI: Opt in to expiring, auto-refreshing OAuth tokens」(2026-10-21): [github.blog](https://github.blog/changelog/2026-10-21-github-cli-opt-in-to-expiring-auto-refreshing-oauth-tokens/)
- GitHub CLI, 「v2.108.0 릴리스 노트」: [github.com](https://github.com/cli/cli/releases/tag/v2.108.0)
- GitHub CLI, 「Expiring tokens are becoming the default for gh auth login」 고정 이슈: [github.com](https://github.com/cli/cli/issues/15361)
- GitHub Docs, 「Authenticating with GitHub CLI」: [docs.github.com](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)
- GitHub Docs, 「Authorizing OAuth apps」: [docs.github.com](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)
- GitHub CLI 매뉴얼, 「gh auth login」·「gh auth refresh」: [cli.github.com](https://cli.github.com/manual/gh_auth_login)

</details>
