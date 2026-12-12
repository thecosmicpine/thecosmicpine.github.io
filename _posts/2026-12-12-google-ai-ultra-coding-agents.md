---
layout: post
title: "구글 AI Ultra 요금제를 OpenCode·Pi에 연결하는 법, 1월 9일까지 되는 계정과 회사 코드를 넣으면 안 되는 이유"
date: 2026-12-12 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["제미나이", "구글AI울트라", "코딩에이전트", "OpenCode", "AI요금제"]
permalink: /posts/2026-12-12-google-ai-ultra-coding-agents/
description: "구글 AI Ultra 구독으로 OpenCode·Pi 등 7개 코딩 에이전트에서 Gemini 4를 쓰는 방법과 되는 계정, 보낸 코드가 학습에 쓰이는 조건, ChatGPT·Copilot·Claude 구독과 다른 점을 정리했다."
image: /assets/img/posts/2026-12-12-google-ai-ultra-coding-agents.png
mermaid: true
---

OpenCode나 Pi 같은 코딩 에이전트에서 제미나이를 쓰려면 AI 구독료를 내고 있어도 API 키를 따로 만들어야 했다. 12월 9일(미국 시각)부터는 구독을 앱에 바로 연결해 쓸 수 있게 됐다. 구글이 시범으로 연 기능이라 2027년 1월 9일까지만 되고 그동안 Google AI Ultra 구독자는 정해진 앱 7개에서 Gemini 4를 월 한도 안에서 추가 요금 없이 쓸 수 있다. 이 글을 읽으면 내 계정도 되는지, 어떤 코드는 보내면 안 되는지 알고 연결할 수 있다.

{: .summary }
> - 본인이 결제하는 **개인 Ultra 계정**(@gmail.com)만 된다. Pro·Plus, 가족에게 공유받은 Ultra, 회사 Workspace 계정은 안 된다.
> - OpenCode는 `/connect`, Pi는 `/login google-ai-ultra`로 연결한다. 로그인은 **7일**마다 다시 해야 한다.
> - 보낸 코드에는 **무료 API 약관**이 적용된다. 구글이 제품을 개선하는 데 쓰거나 사람이 열어 볼 수 있으니 회사 코드는 유료 API 키로 돌린다.

<div class="stat-row">
  <div class="stat"><b>7개</b><span>연결할 수 있는 코딩 에이전트</span></div>
  <div class="stat"><b>30일</b><span>시범 기간(1월 9일까지)</span></div>
  <div class="stat"><b>7일</b><span>다시 로그인하는 주기</span></div>
</div>

## 한국에서도 되지만, 본인이 결제한 개인 Ultra 계정이어야 한다

연결할 수 있는 앱은 Amp, fx(Vercel), Hermes Agent, omp, OpenClaw, OpenCode, Pi 일곱 개다. Google AI Ultra와 Gemini API를 둘 다 쓸 수 있는 나라에서만 되는데 한국도 들어간다. 나이도 봐서 만 18세 이상으로 확인된 계정이어야 한다.

| 계정 | 연결 | 대신 쓸 방법 |
|---|---|---|
| 개인 Ultra(본인 결제, 가족 요금제 관리자 포함) | 된다 | 필요 없음 |
| 가족에게 공유받은 Ultra | 안 된다 | 자기 Ultra를 따로 구독한 다른 계정 또는 API 키 |
| Google AI Pro·Plus | 안 된다 | Gemini API 키 |
| Workspace·교육용·Ultra for Business | 안 된다 | 유료 Gemini API 키 |

가족 요금제에 일반 구성원으로 들어가 있으면 내 돈으로 Ultra를 따로 결제했어도 동의 단계에서 막힐 수 있다. 그럴 때는 가족 공유를 받지 않는 다른 개인 계정으로 연결하면 된다.

## 연결은 앱 안에서 시작하고, 동의 화면의 이름을 확인한다

1. 쓰는 앱을 최신 버전으로 올린다
2. OpenCode는 `/connect`에서 **Google AI Ultra plan** → **Sign in with Google (AI Ultra)** 항목을 고른다. Pi는 `/login google-ai-ultra`를 친다
3. 브라우저가 열리면 Ultra를 결제한 구글 계정을 고른다
4. 동의 화면에 그 앱의 이름과 로고가 보이는지 확인하고 **Connect**를 누른다
5. 앱으로 돌아와 OpenCode는 `/models`, Pi는 `/model`에서 Gemini 4 모델을 고른다
{: .steps }

4번 화면에 앱 이름 대신 Antigravity가 떠 있으면 거기서 멈춘다. Antigravity는 구글이 직접 만든 코딩 도구인데, 그 로그인을 다른 앱에서 돌려쓰게 해 주는 비공식 플러그인이 있다. 이런 플러그인을 쓰면 약관 위반이라 Antigravity 이용이 정지될 수 있다. 위 일곱 개에 없는 앱이나 프록시에 Ultra를 연결하는 것도 금지돼 있다.

원격 서버나 컨테이너에서 쓸 거라면 연결 명령도 그 안에서 쳐야 한다. 다른 컴퓨터에 있던 로그인 파일을 복사해 와도 작동하지 않는다.

## 유료 구독이어도 보낸 코드는 무료 API 약관을 따른다

이렇게 연결해서 보낸 요청은 Gemini API를 무료로 쓸 때와 같은 약관을 따른다. 프롬프트와 코드는 물론 도구 호출과 응답까지 기록에 남고 구글이 제품과 모델을 개선하는 데 쓸 수 있다. 사람이 직접 읽어 볼 수도 있는데 그 전에 구글 계정과의 연결은 끊어 둔다.

{: .warning }
회사 코드나 고객 정보, 비밀 키가 든 저장소에서는 이 연결을 쓰지 않는다. 구글도 기밀이거나 규제를 받는 기업 코드는 여기로 보내지 말고 Google Cloud 결제를 붙인 유료 API 키로 돌리라고 안내한다.

대신 앱이 가져가는 권한은 좁다. 연결한 앱은 모델만 불러 쓸 수 있고 지메일이나 드라이브, 제미나이 앱 대화에는 접근하지 못한다.

{: .interpret }
매달 돈을 내니까 내 코드도 유료 약관으로 보호받겠거니 생각하기 쉽다. 그런데 이번 시범에서는 돈을 냈어도 코드가 학습에 쓰일 수 있다. 공개 저장소나 혼자 연습하는 프로젝트라면 부담이 작다.

어느 쪽을 써야 할지 헷갈리면 이 순서로 고르면 된다.

```mermaid
flowchart TD
  A{회사 코드인가} -- 그렇다 --> B[유료 API 키]
  A -- 아니다 --> C{개인 Ultra인가}
  C -- 맞다 --> D[Ultra로 연결]
  C -- 아니다 --> E[다른 구독·API 키]
```

## 한도는 앱과 모델이 함께 쓰니 모델부터 낮춘다

앱 일곱 개와 모델 네 개가 월 한도 하나를 같이 쓴다. 어느 앱에서 어느 모델을 쓰든 여기서 깎인다. 제미나이 앱이나 Antigravity에서 원래 쓰던 한도는 줄지 않는다. 다만 이 월 한도가 얼마인지는 공개된 숫자가 없고 남은 양을 보여 주는 화면도 아직 준비 중이다.

| 모델 | 맡길 일 |
|---|---|
| Gemini 3.5 Flash-Lite | 파일 찾기, 가벼운 백그라운드 작업 |
| Gemini 4 Hydrogen | 평소 코딩 |
| Gemini 4 Neon | 깊이 따져야 하는 기능 구현 |
| Gemini 4 Carbon | 오래 걸리는 작업, 어려운 디버깅 |

큰 모델을 쓸수록 한도가 빨리 닳는다. 평소에는 Hydrogen으로 두고 다른 일로 넘어갈 때 새 세션을 열면 더 오래 쓸 수 있다. 쓰다가 `429` 오류가 뜨면 15~60초 기다려 본다. 그사이 풀리면 1분 단위 속도 제한에 걸렸던 것이고 계속 뜨면 월 한도를 다 쓴 것이라 모델을 바꿔도 소용없다.

한도를 다 썼다면 API 키로 이어서 쓰면 된다. Ultra를 구독하면 API에 쓸 수 있는 Google Cloud 크레딧도 매달 받을 수 있다. 5배 요금제는 40달러, 20배 요금제는 100달러다. 저절로 들어오지는 않으니 Google AI Studio 왼쪽 메뉴의 **Claim monthly credits**에서 직접 받아야 한다. 선불 결제 계정이라면 그 전에 5달러 이상 충전해 둬야 한다.

구글 검색 연동, 이미지 생성, 음성 생성은 Ultra를 연결해도 안 된다. 이런 작업도 API 키로 돌려야 한다.

## ChatGPT·Copilot·Claude 구독은 조건이 다르다

Ultra가 없어도 이미 돈을 내고 있는 다른 구독이 있다면 그걸 같은 앱에 연결할 수 있는지부터 보면 된다.

| 구독 | 다른 에이전트에서 | 한도 |
|---|---|---|
| ChatGPT | OpenCode·Pi·OpenClaw·T3, 그리고 Amp·Hermes Agent 같은 제휴 앱(제휴 상용 앱은 Go 이상) | 원래 한도에서 차감. 앱별 주간 상한을 정할 수 있다 |
| GitHub Copilot | OpenCode 공식 지원(Pro·Pro+·Business·Enterprise) | Copilot 구독으로 쓰고 AI 라이선스를 따로 사지 않는다 |
| Claude | 다른 앱이 Claude 로그인을 직접 넣는 것은 금지 | 구독 한도에서 차감 |

그런데 OpenCode에는 Claude 구독을 쓰는 'Claude Agent' 항목이 있다. 내 컴퓨터에 설치하고 로그인해 둔 Claude Code를 OpenCode가 불러다 쓰는 방식이다. 앤트로픽 문서를 보면 수정하지 않은 Claude Code에 본인 구독으로 로그인하는 건 막지 않는다. 다만 OpenCode처럼 쓰는 것도 된다고 콕 집어 적어 두지는 않았다.

시범은 1월 9일에 끝난다. 지금 연결하는 김에 API 키도 하나 등록해 두면 그 뒤에도 작업을 이어 갈 수 있다.

<details markdown="1">
<summary>출처 12곳</summary>

- Google, 「Try your Google AI Ultra plan in eligible coding agents」(2026-12-09): [blog.google](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
- Google AI Studio 문서, 「Use your Google AI Ultra plan in eligible coding agents」: [aistudio.google.com](https://aistudio.google.com/docs/google-ai-plan-in-other-apps)
- Google AI Studio 문서, 「Google AI plans」(월 API 크레딧): [aistudio.google.com](https://aistudio.google.com/docs/google-ai-plans)
- Google, 「Gemini API Additional Terms of Service」(무료 서비스 약관): [aistudio.google.com](https://aistudio.google.com/docs/terms)
- Google 고객센터, Google AI Ultra 사용 가능 지역: [support.google.com](https://support.google.com/gemini/answer/16275805?hl=ko)
- OpenCode 문서, 「Providers」: [opencode.ai](https://opencode.ai/docs/providers/)
- OpenCode 문서, 「Claude Agent」: [opencode.ai](https://opencode.ai/docs/claude-agent)
- Pi 문서, 「Subscriptions」: [docs.pi.dev](https://docs.pi.dev/latest/subscriptions)
- OpenAI, 「Sign in with ChatGPT」: [learn.chatgpt.com](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
- GitHub, 「GitHub Copilot now supports OpenCode」(2026-01-16): [github.blog](https://github.blog/changelog/2026-01-16-github-copilot-now-supports-opencode/)
- Claude Code 문서, 「Legal and compliance」: [code.claude.com](https://code.claude.com/docs/en/legal-and-compliance)
- Claude 고객센터, 「Use the Claude Agent SDK with your Claude plan」(다른 앱 사용량은 구독 한도에서 차감): [support.claude.com](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)

</details>
