---
layout: post
title: "Gemini 4 Live API로 옮기는 법, thinking_level 고르는 기준과 다시 짜야 하는 함수 호출"
date: 2026-12-04 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["Gemini4Live", "LiveAPI", "음성에이전트", "제미나이", "AI개발"]
permalink: /posts/2026-12-04-gemini-4-live-api-thinking-level-migration/
description: "Gemini 4 Live로 옮길 때 모델 이름만 바꿔도 되는 경우와, thinking_level을 올리면 다시 짜야 하는 턴 처리·함수 호출 설정을 요금·새 기능과 함께 정리했다."
image: /assets/img/posts/2026-12-04-gemini-4-live-api-thinking-level-migration.png
mermaid: true
---

구글이 12월 2일(미국 시간) 실시간 음성 모델 Gemini 4 Live와 통역 모델 Gemini 4 Live Translate를 Gemini Live API에 내놨다. 상담 봇이나 음성 비서를 Gemini 3.8 Live로 만들어 둔 팀이라면 모델 이름만 바꿔도 되는지, 새로 생긴 `thinking_level`을 켜면 무엇이 달라지는지가 먼저 걸린다. 이 글을 읽으면 지금 코드에서 바꿀 줄을 찾고, 빠른 기본 모드와 생각 모드 중 어느 쪽으로 옮길지 정할 수 있다.

{: .summary }
> - 3.8 Live의 두 모델(`gemini-3.8-live`, `gemini-3.8-live-extended-thinking`)이 **`gemini-4-live` 하나**로 합쳐졌다. 토큰 요금은 그대로다.
> - 3.8 Live에서 오면 모델 문자열만 바꾸고 **`thinking_level`을 비워 두면** 지금의 턴 처리와 함수 호출이 그대로 돈다.
> - `thinking_level`을 **LOW·MEDIUM·HIGH**로 올리면 함수를 모두 `NON_BLOCKING`으로 선언하고, 대화가 끝난 시점은 **`interaction_status`가 IDLE**일 때로 잡아야 한다.

## 바뀐 것은 속도와 엔드포인트다, 요금은 그대로다

Gemini 4 Live는 말을 듣고 첫 음성을 내기까지의 시간을 3.8 Live보다 3배 넘게 줄였다. 따로 있던 빠른 모델(3.8 Live)과 생각하는 모델(3.8 Live Extended Thinking)은 `gemini-4-live` 하나로 합쳐졌고, 생각 깊이는 세션 설정의 `thinking_level` 한 칸으로 고른다. 3.8 Live 두 모델은 아직 종료일이 잡히지 않았고, 권장 대체 모델로 `gemini-4-live`가 적혀 있다.

<div class="stat-row">
  <div class="stat"><b>0.39초</b><span>첫 음성까지(이전 세대는 1초 넘음)</span></div>
  <div class="stat"><b>79.6%</b><span>Tau Voice v2, HIGH 기준(3.8 Live 65.1%)</span></div>
  <div class="stat"><b>2,000개+</b><span>기본 제공 음성(이전 모델 30개)</span></div>
</div>

유료 등급 요금은 3.8 Live와 같다. 생각 토큰도 출력 요금으로 센다. 유료 등급의 분당 토큰 한도(TPM)는 올라갔다.

| 항목 | 100만 토큰당 | 1분 환산 |
|---|---|---|
| 입력 텍스트 | 0.75달러 | — |
| 입력 오디오 | 3.00달러 | 0.005달러 |
| 입력 이미지·영상 | 1.00달러 | 0.002달러 |
| 출력 텍스트 | 4.50달러 | — |
| 출력 오디오 | 12.00달러 | 0.018달러 |

무료 등급은 요금이 없는 대신 보낸 내용이 구글 제품 개선에 쓰인다. 유료 등급은 쓰이지 않으니, 실제 고객 통화 음성으로 시험할 때는 유료 키를 쓴다.

## 3.8 Live에서 옮길 때는 어느 모델에서 왔는지부터 본다

바꿀 곳은 지금 쓰는 모델에 따라 다르다. 3.8 Live에서 오면 생각 모드를 켜지 않는 한 모델 문자열 한 줄이고, 3.1 Flash Live는 함수 호출 방식을 하나 더 보고, Extended Thinking은 생각 설정의 허용 값 두 개를 확인한다.

| 지금 쓰는 모델 | 바꿀 것 | 그대로 둘 것 |
|---|---|---|
| `gemini-3.8-live` | 모델 문자열, `thinking_level`은 빼거나 MINIMAL | `turnComplete` 흐름, 함수 호출 동작 |
| `gemini-3.8-live-extended-thinking` | 모델 문자열, `thinking_budget`·XHIGH 쓰던 곳 | LOW·MEDIUM·HIGH, `NON_BLOCKING`, `interaction_status` 확인 |
| `gemini-3.1-flash-live-preview` | 모델 문자열, 기다려야 하는 함수에 `BLOCKING` 명시 | `turnComplete` 흐름 |

연결 코드는 그대로 두고 설정 메시지의 모델 이름만 바꾼다.

```json
{
  "setup": {
    "model": "models/gemini-4-live"
  }
}
```

3.1 Flash Live는 함수 호출이 동기 전용이라 모델이 도구 결과를 받은 뒤에야 말했다. Gemini 4 Live 기본 모드는 `behavior`를 적지 않은 함수를 `NON_BLOCKING`으로 다룬다. 결과를 받기 전에 말하면 안 되는 함수(주문 조회, 결제 확인)에는 `behavior: "BLOCKING"`을 적어 둬야 예전처럼 동작한다.

## thinking_level을 올리면 코드 세 곳을 다시 짠다

LOW·MEDIUM·HIGH 중 하나를 고르면 모델이 뒤에서 생각하고 도구를 돌리는 동안 "항공편을 찾아보는 중이에요" 같은 중간 말을 한다. 한 요청에 여러 번 말하게 되니, 말 한 마디가 끝났다는 신호와 일이 끝났다는 신호가 갈린다. 3.8 Live 코드를 그대로 두고 생각 모드만 켜면 아래 세 곳에서 어긋난다.

1. 턴 끝 판단을 바꾼다. `turnComplete: true`는 말 한 마디의 끝이다. `server_content.interaction_status`가 `IN_PROGRESS`면 아직 일하는 중이고, `IDLE`이 와야 마이크를 다시 연다.
2. 함수 선언을 모두 `behavior: "NON_BLOCKING"`으로 바꾼다. `BLOCKING` 함수나 응답 스케줄링(`SILENT`·`WHEN_IDLE`·`INTERRUPT`)을 쓰면 오류가 난다.
3. 세션 설정의 `thinking_config`에 `thinking_level`을 넣는다. `include_thoughts`는 되고, `thinking_budget`과 XHIGH는 받지 않는다.
{: .steps }

```python
search_flights = types.FunctionDeclaration(
    name="search_flights",
    description="Searches for available flights.",
    behavior="NON_BLOCKING",
    parameters={"type": "OBJECT",
                "properties": {"destination": {"type": "STRING"}},
                "required": ["destination"]},
)
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    thinking_config=types.ThinkingConfig(thinking_level="low"),
    tools=[types.Tool(function_declarations=[search_flights])],
)

# 받는 쪽: turnComplete가 아니라 interaction_status로 화면 상태를 바꾼다
if message.server_content:
    status = message.server_content.interaction_status
    if status == types.InteractionStatus.IDLE:
        set_ui_state("listening")
    elif status == types.InteractionStatus.IN_PROGRESS:
        set_ui_state("thinking")
```

{: .warning }
기본 모드에서 쓰던 `BLOCKING` 함수가 하나라도 남아 있으면 생각 모드 세션은 오류를 낸다. 턴 끝을 `turnComplete`로만 보면 모델이 아직 도구를 돌리는 중에 사용자 마이크가 열려 말이 겹친다.

## 어느 모드로 갈지는 도구가 얼마나 오래 걸리는지로 정한다

빠른 기본 모드는 상담 분류, 언어 연습, 음성 검색처럼 바로 주고받는 대화와 센서 값 읽기·기기 제어처럼 밀리초 안에 끝나는 도구에 맞는다. 생각 모드는 로그와 오류 코드를 여러 개 맞춰 보는 장애 진단, 항공편·호텔을 동시에 조회해 비교하는 예약, 수식과 코드를 확인한 뒤 설명하는 튜터링처럼 단계가 많거나 도구가 몇 초씩 걸리는 일에 맞는다.

```mermaid
flowchart TD
  A[음성 에이전트] --> B{수 초 걸리는 도구?}
  B -- 아니다 --> C{여러 단계 판단?}
  C -- 아니다 --> D[MINIMAL 기본 모드]
  C -- 그렇다 --> E[LOW부터 시험]
  B -- 그렇다 --> E
  E --> F[함수·턴 처리 수정]
```

{: .interpret }
어느 단계부터 시작하라는 기준은 문서에 없다. 생각 토큰도 출력 요금으로 세니, LOW로 시작해 지연과 작업 완료율을 재 보고 모자랄 때만 올리는 편이 비용을 예측하기 쉽다.

## 새로 생긴 것: 음성 2,000개, 음성 복제, 화면을 보고 먼저 말하기

기본 음성은 30개에서 2,000개 넘게 늘었다. Google AI Studio에서 들어 보고 고르거나 `GET /v1beta/voices?type=prebuilt`로 목록을 받아 `speech_config.voice_config.prebuilt_voice_config`에 이름을 넣는다. 브랜드 목소리를 그대로 쓰는 음성 복제는 Tier 3 프로젝트만 쓸 수 있고, 말로 하는 동의 확인을 거친다. 새로 디자인하는 음성(designed voices)은 지원하지 않는다.

Proactive video는 카메라나 화면 프레임을 보내는 동안 조용히 있다가, 장면이 바뀌고 도움이 될 때 먼저 말을 거는 기능이다. 기본으로 꺼져 있어 `proactivity`에 `proactive_video=True`를 넣어야 하고, Live API에서는 미리보기 단계다. 보내는 프레임이 많을수록 생성 횟수가 늘어 토큰도 늘어난다.

세션을 끊지 않고 시스템 지시나 도구 목록을 바꾸는 `send_context_update`도 생겼다. 통화 중에 상담 단계가 바뀌면 다시 연결하지 않고 쓸 수 있는 도구만 바꿔 끼울 수 있다. 잡음 많은 8kHz 전화 음성에 맞춘 음성 감지(VAD)도 개선됐다.

{: .note }
통역 모델 `gemini-4-live-translate`는 첫 통역까지의 대기를 3초 넘던 것에서 2초 아래로 줄였다. 요금은 오디오 1분에 입력 약 0.0053달러, 출력 약 0.0315달러다.

모델이 하나로 합쳐졌다는 건 세션마다 생각 깊이를 따로 고를 수 있다는 뜻이기도 하다. 인사·안내처럼 짧은 통화는 MINIMAL로, 예약 조회처럼 도구가 오래 걸리는 통화만 LOW 이상으로 열면 클라이언트 코드는 두 갈래가 되지만 모델 관리와 요금표는 하나로 남는다.

<details markdown="1">
<summary>출처 7곳</summary>

- Google, 「Introducing Gemini 4 Live and Gemini 4 Live Translate」(첫 음성 0.39초, Tau Voice v2, 음성 2,000개, Proactive video 미리보기, 통역 대기): [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- Google AI for Developers, 「Gemini 4 Live」 모델 페이지(옮기는 법, 요금 동일·TPM 상향, 토큰 한도): [ai.google.dev](https://ai.google.dev/gemini-api/docs/models/gemini-4-live)
- Google AI for Developers, 「Thinking in the Live API」(thinking_level, interaction_status, NON_BLOCKING): [ai.google.dev](https://ai.google.dev/gemini-api/docs/live-api/thinking)
- Google AI for Developers, 「Live API capabilities」(모델 비교표, Proactive video): [ai.google.dev](https://ai.google.dev/gemini-api/docs/live-api/capabilities)
- Google AI for Developers, 「Live API」(입력·출력 형식, 연결 방식): [ai.google.dev](https://ai.google.dev/gemini-api/docs/live-api)
- Google AI for Developers, 「Gemini Developer API pricing」(Gemini 4 Live·Live Translate·3.8 Live 요금): [ai.google.dev](https://ai.google.dev/gemini-api/docs/pricing)
- Google AI for Developers, 「Gemini deprecations」(Live API 모델 출시일·종료일·대체 모델): [ai.google.dev](https://ai.google.dev/gemini-api/docs/deprecations)

</details>
