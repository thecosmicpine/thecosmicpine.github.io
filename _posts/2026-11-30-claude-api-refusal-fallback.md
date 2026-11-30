---
layout: post
title: "Claude API 거절 응답 처리하는 법, stop_reason refusal을 다른 모델로 넘기는 세 가지 방법과 요금"
date: 2026-11-30 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드API", "거절응답", "폴백", "프롬프트캐시", "AI에이전트"]
permalink: /posts/2026-11-30-claude-api-refusal-fallback/
description: "Claude API가 요청을 거절하면 오류 대신 200 응답이 온다. stop_reason refusal을 잡는 법, 서버 fallbacks·SDK 미들웨어·직접 재시도 중 고르는 기준, 거절에도 요금이 나가는 경우를 정리했다."
image: /assets/img/posts/2026-11-30-claude-api-refusal-fallback.png
mermaid: true
---

Claude에 맡긴 야간 배치나 에이전트 작업이 빈 답만 남기고 끝났는데 오류 로그는 깨끗하다면, 요청은 실패한 게 아니라 거절된 것일 수 있다. Claude Fable 5 계열(5·5.1·5.2), Opus 5·5.5, Sonnet 5.5, Haiku 5.5에는 요청을 막는 안전 분류기가 붙어 있고, 막힌 요청은 HTTP 200 응답에 `stop_reason: "refusal"`을 달고 돌아온다. 11월 28일 Anthropic의 에드윈 아버스는 "클로드가 작업을 몰래 방해한다"는 주장에 답하면서, 지금의 안전장치는 요청을 분명히 막거나 다른 모델로 넘기고 사용자가 볼 수 있는 메시지를 남긴다며 이 기능의 문서를 링크했다. 이 글을 읽으면 거절 응답을 코드에서 알아보고, 내 환경에 맞는 방법으로 거절된 요청을 다른 모델이 대신 답하게 만들 수 있다.

{: .summary }
> - 거절은 오류가 아니다. **HTTP 200**에 `stop_reason: "refusal"`이 오니 에러율 모니터링에는 잡히지 않는다.
> - Claude API라면 베타 헤더와 `"fallbacks": "default"` **두 줄**로, 거절된 요청을 같은 호출 안에서 다른 모델이 답한다.
> - **bio·frontier_llm·reasoning_extraction** 거절은 답이 한 글자도 안 나와도 청구된다. reasoning_extraction은 재시도 대신 프롬프트를 고친다.

## 거절은 오류가 아니라 정상 응답으로 온다

분류기가 요청을 막으면 응답은 평소 메시지와 같은 모양으로 오고, `content`는 비어 있으며 `stop_details`에 이유가 붙는다. `category`는 걸린 정책 영역이고 `explanation`은 사람이 읽는 설명인데, 설명 문구는 바뀔 수 있으니 화면에 보여 주기만 하고 코드로 파싱하지 않는다. `category`와 `explanation`이 둘 다 `null`인 거절도 있고, 이것도 정상 값이다. 그래서 분기 조건은 `stop_reason == "refusal"` 하나로 건다.

```json
{
  "model": "claude-fable-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  }
}
```

거절은 답을 쓰기 전에도, 답을 쓰는 도중에도 올 수 있다. 스트리밍 도중에 거절되면 그때까지 받은 부분 출력은 미완성으로 보고 버린다. 거절 갈래는 다섯 가지이고, 정상적인 보안 점검이나 생명과학·머신러닝 작업도 걸릴 수 있다.

| category | 무엇을 막나 | 출력 전 거절도 청구 |
|---|---|---|
| `cyber` | 악성코드·익스플로잇 개발 같은 사이버 피해 | 아니오 |
| `bio` | 위험한 실험 방법 같은 생물학적 피해 | 예 |
| `frontier_llm` | 경쟁 AI 모델 개발 지원(상업 약관상 제한) | 예 |
| `reasoning_extraction` | 모델 내부 추론을 답 본문에 그대로 쓰게 하는 요청 | 예 |
| `general_harms` | 위 넷 밖의 이용 정책 영역 | 아니오 |

{: .interpret }
거절을 예외가 아닌 정상 응답으로 돌려주는 설계는, 거절을 오류 처리 코드가 아니라 응답 처리 코드에서 다루라는 뜻으로 읽힌다. 오류 처리에만 기대 온 서비스라면 사용자에게 빈 답을 보여 주고도 대시보드는 깨끗하게 남을 수 있다.

## 넘기는 방법은 어디서 돌리느냐로 정한다

거절된 요청을 다른 모델에 다시 맡기는 길은 세 가지다. Claude API나 Anthropic이 운영하는 Google Cloud의 Claude를 쓰면 서버 쪽 fallback(베타), Amazon Bedrock·Microsoft Foundry 같은 다른 플랫폼이라도 Anthropic SDK를 쓰면 SDK 미들웨어, raw HTTP나 자체 재시도 로직이면 직접 재시도에 fallback 크레딧을 붙인다. Haiku 5.5는 서버 쪽 fallback이 없어서 SDK 미들웨어나 직접 재시도로 간다. reasoning_extraction 거절은 추천 fallback 모델이 없으니 다시 보내기보다 프롬프트를 고친다.

```mermaid
flowchart TD
  A[거절 응답 받음] --> B{추론 노출 거절?}
  B -- 예 --> C[프롬프트 고치기]
  B -- 아니오 --> D{Claude API?}
  D -- 예 --> E[서버 fallbacks]
  D -- 아니오 --> F{SDK 쓰나?}
  F -- 예 --> G[SDK 미들웨어]
  F -- 아니오 --> H[직접 재시도+크레딧]
```

## 서버 쪽 fallback은 요청에 두 줄을 더한다

가장 간단한 방법이다. `anthropic-beta: server-side-fallback-2026-07-01` 헤더를 보내고 본문에 `"fallbacks": "default"`를 넣으면, 주 모델이 거절했을 때 API가 그 거절 갈래에 Anthropic이 추천하는 모델로 같은 요청을 다시 돌리고 응답 하나로 돌려준다. 추천 모델은 서버가 관리하니 코드에 모델 이름을 적어 둘 필요가 없고, 추천 모델이 없는 갈래는 거절이 그대로 온다.

```python
from anthropic import Anthropic

client = Anthropic()
response = client.beta.messages.create(
    model="claude-fable-5-2",
    max_tokens=1024,
    messages=[{"role": "user", "content": "..."}],
    fallbacks="default",
    betas=["server-side-fallback-2026-07-01"],
)
print(response.model)  # 실제로 답한 모델
```

모델을 직접 정하고 싶으면 `fallbacks`에 `[{"model": "claude-opus-4-8"}]`처럼 최대 세 개까지 목록으로 적는다. 앞에서부터 차례로 시도하고, 각 항목은 요청한 모델이 허용하는 대상(Models API의 `allowed_fallback_models`)이어야 하며, 항목마다 `max_tokens`·`thinking`·`output_config`·`speed`를 따로 줄 수 있다. fallback은 안전 분류기 거절에만 움직인다. 원래 모델의 속도 제한·과부하·서버 오류는 그대로 돌아오고, fallback 모델이 속도 제한에 걸리면 앞의 거절이 다시 시도해 볼 모델 힌트(`recommended_model`)와 함께 온다.

응답에서는 세 곳을 본다. 최상위 `model`은 실제로 답한 모델, `content` 맨 앞의 `fallback` 블록은 어느 모델에서 어느 모델로 왜 넘어갔는지(`from`·`to`·`trigger`), `usage.iterations`는 시도마다의 토큰 기록이다. 다음 턴에는 받은 `content`를 그대로 돌려보내되 `fallback` 블록 자리를 옮기지 않는다. 스트리밍에서 답을 쓰기 전에 거절되면 첫 바이트까지 걸리는 시간에 거절된 시도가 더해지고, 쓰는 도중에 거절되면 `fallback` 블록이 경계를 표시한 뒤 fallback 모델이 이어서 쓴다.

한 번 넘어간 대화는 약 1시간 동안 조직 단위로 기억된다. 대화 앞부분의 해시와 답한 모델만 저장되고, 그 뒤 `fallbacks`를 단 요청은 원래 모델을 건너뛰고 바로 fallback 모델로 가서 매 턴 같은 거절 비용을 내지 않게 한다. 이 기억은 최선 노력이라 원래 모델이 언제든 다시 시도될 수 있다는 전제로 짠다. Message Batches에는 `fallbacks`를 쓸 수 없다.

## 다른 플랫폼은 SDK 미들웨어, 직접 짤 땐 크레딧을 챙긴다

서버 쪽 fallback이 없는 플랫폼에서는 SDK의 거절 fallback 미들웨어를 클라이언트에 한 번 끼운다. 파이썬은 `BetaRefusalFallbackMiddleware`(타입스크립트는 `betaRefusalFallbackMiddleware()`)에 fallback 모델 목록을 넘기고, 한 대화의 요청들이 `BetaFallbackState` 하나를 같이 쓰게 한다. 그러면 `client.beta.messages`로 보낸 요청이 거절될 때 목록 순서대로 재시도하고, 받아 준 모델에 다음 턴을 고정한다. 목록의 모델이 모두 거절하면 오류를 던지지 않고 마지막 거절 응답을 돌려준다.

```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
)
state = BetaFallbackState()  # 대화 하나에 하나

with state:
    message = client.beta.messages.create(
        model="claude-fable-5-2",
        max_tokens=1024,
        messages=[{"role": "user", "content": "..."}],
    )
print(message.model)
```

미들웨어와 서버 쪽 `fallbacks`는 같은 일을 하니 한 요청에 둘 다 걸지 않는다. 미들웨어를 끼운 앱에서 서버 쪽 fallback 요청을 보내려면 미들웨어 없는 클라이언트를 따로 만든다. cURL과 `ant` CLI에는 미들웨어가 없다.

raw HTTP로 직접 재시도를 짠다면 fallback 크레딧을 꼭 붙인다. 프롬프트 캐시는 모델마다 따로라서, 다른 모델로 다시 보내면 이미 캐시해 둔 대화 앞부분을 새 모델 캐시에 처음부터 다시 쓰게 되고 캐시 쓰기는 읽기보다 비싸다. 거절 응답에 붙어 오는 크레딧 토큰을 재시도에 실으면 처음부터 그 모델로 대화한 것처럼 청구된다. 서버 쪽 fallback과 SDK 미들웨어는 이 처리를 알아서 하고, Haiku 5.5 거절에는 크레딧이 없다.

1. 거절될 수 있는 요청에 `anthropic-beta: fallback-credit-2026-07-01` 헤더를 붙여 보낸다
2. `stop_reason`이 `"refusal"`이면 `stop_details.fallback_credit_token`과 `fallback_has_prefill_claim`을 읽는다
3. 거절된 요청 본문에서 `model`만 fallback 모델로 바꾸고 토큰을 최상위 `fallback_credit_token`으로 넣어, 같은 헤더로 5분 안에 보낸다(본문 모양은 `fallback_has_prefill_claim` 값에 따라 크레딧 문서의 표를 따른다)
4. 그 대화의 다음 턴부터는 원래 모델로 돌아가지 않고 fallback 모델을 계속 쓴다
{: .steps }

배치에서 거절된 항목은 `result.type: "succeeded"`에 `stop_reason: "refusal"`로 온다. 배치 거절에는 크레딧도 나오지 않으니, 거절된 항목만 모아 fallback 모델로 새 배치나 직접 요청을 다시 보낸다.

## 요금과 모니터링에서 놓치기 쉬운 것

답이 나오기 전의 거절은 대부분 청구되지 않지만, 위 표에서 "예"인 세 갈래는 그 모델 요금으로 청구된다. 대규모 우회 시도를 막으려는 조치로, 2026년 9월 기준 오탐이 적게 측정된 갈래들이고 청구 갈래는 바뀔 수 있다. 답을 쓰다 거절되면 입력 토큰과 이미 나온 출력이 정상 요금으로 나간다. fallback을 쓰면 이 거절 비용에 fallback 요청 비용이 더해지고, 시도마다 그 모델의 속도 제한에서 빠지며, 시도별 청구 기록은 최상위 `usage`가 아니라 `usage.iterations`에 남는다.

reasoning_extraction은 프롬프트에서 생기는 경우가 많다. 시스템 프롬프트·스킬·도구 설명이 `<thinking>`이나 스크래치패드 칸을 먼저 채우게 하거나, JSON 출력이나 도구 입력에 `reasoning`·`trace` 필드를 두면 이 거절이 나온다. 앞선 턴이나 예시에 `<thinking>` 태그로 추론을 보여 준 대목이 있어도 걸릴 수 있다. 추론을 보고 싶으면 `thinking: {"type": "adaptive", "display": "summarized"}`로 요약을 받고, 답에는 짧은 설명이나 근거, 한 일의 요약만 요청한다.

{: .tip }
> - [ ] 응답 처리 코드가 `content`보다 `stop_reason == "refusal"`을 먼저 확인한다
> - [ ] 재시도 핸들러·오류 복구 분기·백그라운드 작업에도 fallback을 건다
> - [ ] 도구 실행 안에서 부르는 하위 에이전트 호출에 따로 fallback을 건다(`fallbacks`는 넘어가지 않는다)
> - [ ] 거절 건수와 fallback으로 답한 건수(`fallback_message`)를 따로 세어 그 차이에 알림을 건다
> - [ ] 프롬프트와 출력 스키마에 `reasoning` 필드나 `<thinking>` 칸이 남아 있지 않은지 본다

fallback은 거절을 사용자 눈에서 가려 주는 만큼, 거절이 늘어도 알아채기 어렵게 만든다. 어느 한 경로에서만 fallback으로 답한 건수가 늘면 모델을 바꾸기 전에 그 경로의 시스템 프롬프트와 도구 설명부터 읽어 보는 편이 빠르다.

<details markdown="1">
<summary>출처 3곳</summary>

- Anthropic, 「Refusals and fallback」: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- Anthropic, 「Fallback credit」: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/fallback-credit)
- 에드윈 아버스(Anthropic), X 글(2026-11-28): [x.com](https://x.com/edwinarbus/status/2126507795642187855)

</details>
