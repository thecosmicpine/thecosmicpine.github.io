---
layout: post
title: "Cursor가 Grok Build로 바뀐 점, 12월 7일부터 @Build로 부를 곳과 기존 요금제를 지킬지 고르는 기준"
date: 2026-12-06 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["그록빌드", "커서", "코딩에이전트", "AI요금제", "개발도구"]
permalink: /posts/2026-12-06-cursor-grok-build-changes/
description: "Cursor가 11월 30일 Grok Build로 이름을 바꿨다. 12월 7일부터 @Build로 바꿔 불러야 할 곳, CLI 업데이트와 되돌리는 법, 기존 요금제를 지킬지 X 구독으로 옮길지 고르는 기준을 정리했다."
image: /assets/img/posts/2026-12-06-cursor-grok-build-changes.png
mermaid: true
---

슬랙에서 `@Cursor`를 불러 버그 수정을 맡기던 팀이라면 12월 7일부터 이 호출을 바꿔야 한다. Cursor가 11월 30일 SpaceX의 AI 조직 SpaceXSI의 코딩 제품과 합쳐 이름을 Grok Build로 바꿨기 때문이다. 에디터와 지금 내는 요금제는 그대로 쓸 수 있지만, 새 요금제로 옮기면 Claude·GPT 같은 외부 모델 값을 내는 방식이 달라진다. 이 글을 읽으면 이번 주에 고칠 호출과 CLI를 정리하고, 기존 요금제를 지킬지 옮길지 판단할 수 있다.

{: .summary }
> - **12월 7일**부터 슬랙·깃허브·리니어·지라에서 `@Cursor` 대신 **`@Build`**로 부른다. CLI·API로 에이전트를 부르는 자동화는 그대로 돈다.
> - 기존 **Pro($20)·Pro+($60)·Ultra($200)** 요금제는 바꾸지 않는 한 그대로 이어진다. X 구독으로 옮기면 **되돌릴 수 없다**.
> - X 구독은 자체 모델 사용량이 **2배 이상**이지만, Claude·GPT·Gemini 같은 외부 모델은 포함분 없이 **API 정가를 선불 크레딧**으로 낸다.

## 이름만 바뀌고 에디터는 그대로다

SpaceX는 8월에 Cursor 인수를 마쳤고, 이번에 두 팀의 코딩 제품을 Grok Build 하나로 묶었다. Cursor 데스크톱 앱은 Grok Build 데스크톱 앱이 되고, 원래 있던 Grok Build 터미널 앱(TUI)은 그 짝이 되는 터미널 제품으로 남는다. 터미널 앱 안에서는 Cursor의 에이전트 실행 구조와 외부 모델이 돈다. IDE, 진행 중이던 에이전트 세션, 외부 모델은 전처럼 동작한다.

달라진 건 에이전트를 다루는 창이다. 에이전트 대화 화면(Agents Window)을 VS Code 내부 구조 위에 짓지 않고 새로 만들었고, 반응 속도는 3배 빨라졌다. 수십~수백 개 에이전트를 동시에 관리하는 쓰임을 염두에 둔 설계다. 새 창은 공개 베타로 나왔고 몇 주에 걸쳐 넓게 배포된다. 그 밖에 여럿이 한 공간에서 에이전트와 일하는 Projects, 만든 결과를 주소 하나로 공유하는 Apps, 같은 실행 구조로 자기 에이전트를 만드는 Agents SDK가 최근 몇 주 사이 붙었다.

## 12월 7일 전에 바꿀 곳: @Build 호출과 CLI

슬랙·깃허브·리니어·지라 같은 앱에서 `@Cursor`를 태그하던 곳은 12월 7일부터 `@Build`로 부른다. 명령줄이나 API로 에이전트를 부르는 자동화는 손대지 않아도 그대로 돈다. 바뀌는 건 사람이 태그하는 호출이다.

터미널에서 Cursor CLI(`agent`)를 쓰던 사람은 새 CLI로 넘어갈 수 있다. 순서는 이렇다.

1. `grok --version`을 친다. 2.으로 시작하면 이미 새 CLI다
2. 아니면 `cursor-agent update --channel grok`으로 업데이트한다
3. 회사가 관리하는 팀 계정이면 관리자가 요금제 통합을 먼저 끝내야 한다
4. 문제가 생기면 `cursor-agent update --channel cursor`로 되돌린다. 설정·세션·로그인은 디스크에 남는다
{: .steps }

12월 3일 나온 2.0.9부터는 설치 프로그램이 `cursor-agent` 이름이 비어 있으면 그 명령을 만들어 준다. 새 CLI는 Claude Code나 Codex에서 넘어오는 길도 열어 뒀다. 세션 안에서 `/import-claude`를 치면 Claude Code의 권한·환경 변수·MCP 서버·훅 설정을 한 번에 가져오고, `/resume-claude`·`/resume-codex`로 하던 세션을 이어받는다.

{: .tip }
> - [ ] 슬랙·깃허브·리니어·지라에서 `@Cursor`를 부르던 채널과 저장소 목록 만들기
> - [ ] PR 템플릿·팀 위키·온보딩 문서에 적힌 `@Cursor` 안내 고치기
> - [ ] 터미널에서 `grok --version` 확인, 팀 계정이면 관리자에게 통합 일정 묻기

## 요금제: 그대로 둘까, X 구독으로 옮길까

새로 가입하는 사람은 X 구독(The X Subscription)으로 시작한다. Grok 채팅, Grok Build, X를 하나로 묶은 구독이다. 기존 Cursor 요금제는 바꾸거나 해지하지 않는 한 같은 값, 같은 기능으로 이어진다. 가장 가까운 짝은 아래와 같다(달러 기준, X 구독 요금은 세금 별도).

| 기존 요금제 | 월 요금 | 가까운 X 구독 |
|---|---|---|
| Pro | $20 | Premium $30 |
| Pro+ | $60 | Super $100 |
| Ultra | $200 | Ultra $200 |
| Teams Standard | 1인 $40 | Premium 좌석 1인 $30 |
| Teams Premium | 1인 $120 | Super 좌석 1인 $100 |

갈리는 곳은 사용량을 담는 그릇이다. 기존 요금제는 매달 두 그릇을 채운다. 하나는 Grok·Composer 같은 자체 모델용이고, 다른 하나(Other Models)는 외부 모델용이라 Pro 이상이면 Claude·GPT 사용분이 요금에 들어 있다. X 구독은 자체 모델 그릇 하나를 매주 다시 채우고, 이 그릇을 Grok 앱과 같이 쓴다. 자체 모델 사용량은 기존 요금제의 2배 이상이지만 외부 모델 포함분은 없다. 외부 모델은 Premium 이상에서 API 정가로 선불 크레딧에서 빠지고, 팀·기업 요금제는 대상 모델에 Grok Build 토큰 수수료가 더 붙는다.

가장 싼 Plus($8)는 자체 모델(Grok 4.7·4.6·4.5, Composer 2.5)만 고정 설정으로 쓴다. 자동 모델 선택(Auto), 클라우드 에이전트, 자동화, 코드 리뷰 봇(Bugbot), 외부 모델, 내 API 키 연결이 모두 빠진다. 팀에는 Plus가 없다.

{: .warning }
X 구독 전환은 선택이지만 되돌릴 수 없다. 옮기면 기존 요금제의 남은 기간은 일할 환불로 원래 결제 수단에 따로 들어오고 새 요금제는 전액 결제된다. 아이폰 앱스토어로 결제한 Cursor 구독은 전환해도 해지되지 않으니 아이폰 설정에서 직접 해지하고 환불은 애플에 요청해야 한다.

## 고르는 기준은 외부 모델을 얼마나 쓰느냐다

```mermaid
flowchart TD
  A[유료 요금제 사용 중] --> B{팀 관리 계정?}
  B -- 예 --> C[관리자 결정 확인]
  B -- 아니오 --> D{외부 모델 비중?}
  D -- 높다 --> E[기존 요금제 유지]
  D -- 낮다 --> F[X 구독 비교]
```

판단 재료는 grok.com/dashboard/usage의 사용량 화면에 있다. 지난 몇 달 Other Models 그릇을 얼마나 썼는지가 X 구독으로 옮긴 뒤 크레딧으로 새로 낼 돈의 대략적인 크기다.

{: .interpret }
Pro에서 Premium으로 옮기면 월 10달러를 더 내고 자체 모델 사용량은 두 배 넘게 받는다. 그 대신 Claude·GPT로 돌리던 작업은 크레딧으로 따로 낸다. 외부 모델을 매일 쓰는 사람에게는 전체 비용이 오르는 쪽이고, Composer·Grok 위주로 쓰면서 X 프리미엄 혜택도 쓸 사람에게는 남는 쪽일 수 있다. 되돌릴 수 없는 결정이니 서두를 이유는 없다.

새 요금제는 자체 모델 몫을 늘리고 외부 모델 몫을 뺐다. 코딩 도구가 모델 회사 안으로 들어간 뒤 요금표가 그 회사 모델 쪽으로 기운 셈이다. 지금 쓰는 코딩 도구마다 어느 회사 모델에 기대고 있는지 적어 두면, 다른 도구가 비슷한 개편을 할 때도 같은 표로 바로 따져 볼 수 있다.

<details markdown="1">
<summary>출처 7곳</summary>

- Grok, 「Cursor is now Grok Build」(2026-11-30, 브랜드 통합·Agents Window 공개 베타·12월 7일 @Build·/import-claude): [grok.com](https://grok.com/news/cursor-is-now-grok-build)
- Cursor, 「Cursor is now a part of SpaceX」(2026-08-14, 인수 완료): [cursor.com](https://cursor.com/blog/joining-spacex)
- Grok Build 문서, 「What's new」(새 CLI 업데이트·되돌리기·팀 계정 조건, 2026-12-02 갱신): [docs.grok.com](https://docs.grok.com/build/whats-new)
- Grok Build 변경 기록(2.0.9, 2026-12-03, cursor-agent 명령 생성): [grok.com](https://grok.com/product/build/changelog)
- Grok Build 문서, 「Models and pricing」(X 구독 요금제별 포함 범위·외부 모델 과금): [docs.grok.com](https://docs.grok.com/build/agents-window/models-and-pricing)
- Grok Build 문서, 「Legacy Grok Build plans」(기존 요금제 유지·대응표·전환은 영구): [docs.grok.com](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans)
- X Subscription 문서, 「Pricing」(월·연 요금, 전환 시 환불, 앱스토어 결제): [docs.grok.com](https://docs.grok.com/x-subscription/pricing)

</details>
