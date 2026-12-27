---
layout: post
title: "Claude API 응답이 max_tokens에서 끊겼을 때 이어 받는 법, Resumable Messages 자동 재개와 재개 토큰이 안 나오는 요청"
date: 2026-12-27 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드API", "ResumableMessages", "max_tokens", "스트리밍", "API비용"]
permalink: /posts/2026-12-27-claude-api-resumable-messages/
description: "Claude API 긴 응답이 max_tokens나 60분 제한에 걸려 끊겼을 때 멈춘 자리부터 이어 받는 법. SDK 자동 재개 설정, 직접 이어 받는 순서, 재개 비용 계산, 재개 토큰이 안 나오는 요청을 알 수 있다."
image: /assets/img/posts/2026-12-27-claude-api-resumable-messages.png
mermaid: true
---

긴 문서를 Claude API로 뽑다 보면 문장 한가운데서 글이 뚝 끊기고 `stop_reason`에 `max_tokens`가 찍혀 있을 때가 있다. 처음부터 다시 돌리자니 이미 받은 분량 값이 아깝고 "이어서 써 줘"라고 하자니 앞뒤를 직접 붙여야 한다. 12월 22일 베타로 나온 Resumable Messages를 켜면 멈춘 자리부터 이어 받는다. 이 글을 읽으면 내 코드에 SDK 자동 재개를 붙일지 직접 이어 받을지 고르고 재개할 때 드는 돈도 미리 계산할 수 있다.

{: .summary }
> - SDK 클라이언트에 **자동 재개 미들웨어 한 줄**을 넣으면 여러 번 나눠 받은 응답이 하나로 합쳐져 돌아온다.
> - 재개할 때마다 **앞서 나온 출력이 입력 요금으로** 다시 붙는다. Opus 5.6에서 3만 2,768토큰 뒤에 한 번 이으면 프롬프트를 빼고 약 0.13달러다.
> - **strict 도구나 출력 형식(JSON 스키마)을 건 요청**은 글 중간에서 끊기면 재개 토큰이 나오지 않는다.

## 멈춘 자리는 토큰 하나에 담겨 돌아온다

이 기능을 켠 요청이 길이 제한(`max_tokens`)이나 서버 시간 제한에 걸리거나 `pause_turn`으로 멈추면 API가 재개 토큰을 함께 줄 수 있다. 다음 요청에 이 토큰과 이미 완성된 블록을 넣어 보내면 Claude가 쓰던 문장을 마저 쓴다. 쓰다 만 블록은 API가 다시 채워 주므로 앱에서 글 조각을 이어 붙일 일이 없다.

서버 시간 제한은 기본 60분이다. 예전 같으면 오류로 끝났을 긴 작업도 이 기능을 켜 두면 대개 `stop_reason: "server_timeout"`이 담긴 정상 응답(200)으로 멈춘다.

Claude API에서는 Opus 4.8과 Claude 5 이후 모델에서 된다. Bedrock·Google Cloud·Foundry에서도 베타로 열렸지만 되는 모델이 더 적을 수 있다. 예를 들어 Bedrock의 공식 표에는 아직 Opus 5.6과 Sonnet 5.6이 없다. Google Cloud의 Anthropic 관리형은 요청이 30분 만에 재개 토큰 없이 끝날 수 있어서 `server_timeout_minutes`를 15~29로 줄여 둔다.

## 먼저 max_tokens부터 올려 본다

재개에는 돈이 든다. 이어 받는 요청마다 앞서 나온 출력을 Claude가 다시 읽고 그만큼 입력 요금이 붙는다. Opus 5.6 단가(100만 토큰에 입력 4달러, 출력 20달러)로 3만 2,768토큰에서 끊긴 경우를 계산하면 이렇다.

| 방법 | 더 드는 돈(계산값) |
|---|---|
| 재개 토큰으로 한 번 이어 받기 | 약 0.13달러(입력) |
| 처음부터 다시 쓰게 하기 | 약 0.66달러(출력) |
| 세 번 이어 받기(매번 3만 2,768토큰을 다 쓸 때) | 약 0.79달러(입력 합계) |

프롬프트 요금과 캐시 할인은 뺀 값이다. 프롬프트도 요청마다 다시 입력으로 잡히니 긴 문서를 붙였다면 그 몫을 횟수만큼 더해야 한다. 세 번째 줄이 비싼 건 이어 받을수록 다시 읽을 앞부분이 1배, 2배, 3배로 불어나기 때문이다.

그래서 `max_tokens`를 낮게 잡아 둔 코드라면 그 값부터 올리는 편이 낫다. Opus 5.6은 한 요청에 12만 8천 토큰까지 쓸 수 있다. 재개는 그 한도나 60분을 넘길 만큼 긴 작업에, 또는 언제 끊길지 모르는 작업의 보험으로 켜 두면 된다.

## SDK에 맡기면 한 줄, 대신 재개가 실패하면 처음부터다

파이썬이라면 SDK를 2.25.0 이상으로 올리고 클라이언트를 만들 때 미들웨어를 넣는다. 베타 헤더와 `resumption` 설정은 SDK가 알아서 붙인다.

```python
from anthropic import Anthropic, BetaAutoResumeMiddleware

client = Anthropic(middleware=[BetaAutoResumeMiddleware(max_resumes=3)])

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=32768,
    messages=[{"role": "user", "content": "SQL 인덱스 안내서를 길게 써 줘."}],
) as stream:
    response = stream.get_final_message()

print(response.stop_reason, response.stop_details)
```

`client.messages`로 부르면 적용되지 않는다. `client.beta.messages`로 불러야 한다. `max_resumes`는 한 턴에서 이어 받는 횟수의 상한이라 비용이 끝없이 불어나는 것도 막아 준다.

이 횟수를 다 쓰거나 중간에 재개 토큰을 못 받으면 미완성 응답이 그대로 돌아온다. 쓰다 만 블록은 `content`가 아니라 `incomplete_content`에 들어 있고 `content`는 비어 있을 수도 있다. 결과를 저장하기 전에 `stop_reason`을 꼭 확인한다.

자동 재개에는 약점이 하나 있다. 이어 받던 요청이 실패하면 오류만 돌아오고 토큰은 안 돌아와서 그 턴을 처음부터 다시 해야 한다. 몇십 분씩 걸리는 작업이라면 토큰을 직접 저장하는 쪽이 안전하다.

```mermaid
flowchart TD
  A{한도 안에 끝나나?} -- 예 --> B[max_tokens 올리기]
  A -- 아니오 --> C{다시 해도 되나?}
  C -- 예 --> D[SDK 자동 재개]
  C -- 아니오 --> E[재개 토큰 저장]
```

## 직접 이어 받는 순서

1. 베타 헤더 `resumption-2026-10-08`을 붙이고 본문에 `"resumption": {"type": "enabled"}`를 넣어 스트리밍으로 보낸다.
2. 응답의 `stop_details.resumption.type`이 `available`이면 그 안의 `token`을 저장한다. 스트림에서는 `message_delta` 이벤트에 들어 있다. 원래 요청과 완성된 블록, `container` ID가 있었다면 그것도 같이 저장한다.
3. `content`에 든 완성된 블록을 `messages` 맨 끝 assistant 메시지에 넣는다. 완성된 블록이 없으면 `messages`는 그대로 둔다. SDK 없이 스트림을 직접 읽는다면 `incomplete: true`로 닫힌 블록은 뺀다.
4. `resumption`에 토큰을 넣고 나머지는 그대로 둔 채 다시 보낸다. `container` ID가 있었다면 가장 최근 것도 넣는다.
5. 또 멈추면 새 블록을 같은 assistant 메시지에 더하고 새 토큰으로 바꿔 되풀이한다. 횟수나 비용 상한은 직접 정해 둔다. `available` 토큰이 없으면 멈추고 `stop_reason`을 본다.
{: .steps }

4번에서 보내는 `resumption` 값은 이런 모양이다.

```json
{ "resumption": { "type": "enabled", "token": "Er0BCkYIBxgC..." } }
```

`incomplete_content`에는 쓰다 만 글이 들어 있는데 화면에 보여 주는 용도다. 이걸 `messages`에 넣어 돌려보내면 안 된다. 도구 호출이 중간에 끊겼을 때도 반쪽짜리 호출은 실행하지 않고, 완성된 `tool_use`는 결과 없이 블록만 돌려보낸다. 실행은 `stop_reason`이 `tool_use`로 나온 뒤에 앞선 응답들에 있던 호출까지 모아서 한다.

실시간으로 글을 보여 주는 화면이라면 손볼 곳이 하나 더 있다. 직접 이어 받은 스트림은 쓰다 만 블록을 처음부터 다시 흘려보낸다. 이미 보여 준 부분에는 `replayed: true`가 붙으니 화면에서만 건너뛰고 블록을 조립할 때는 전부 쓴다.

{: .warning }
토큰은 응답이 끝날 때 나온다. 첫 요청 도중에 네트워크가 끊기면 토큰이 없어서 이 방법으로 이어 받을 수 없다. 받은 토큰도 24시간이 지나면 못 쓴다. 요청 전체에 시간 제한을 거는 클라이언트라면 그 값을 서버 시간 제한(기본 60분) 이상으로 잡는다.

## 재개 토큰이 안 나오거나 400이 뜰 때

기능을 켰는데도 `resumption.type`이 `unavailable`이면 요청 종류부터 본다. strict 도구, 출력 형식, 일부 `stop_sequences`를 쓴 요청은 서버 도구 호출이나 그 결과 바로 뒤에서 멈췄을 때만 재개 토큰이 나온다. 짧은 응답도 토큰이 없을 수 있고 Message Batches에서는 아예 안 나온다.

| 증상 | 할 일 |
|---|---|
| `resumption_request_changed` | 바뀐 값을 되돌려 같은 토큰으로 다시 보낸다 |
| `resumption_token_unusable` | 다른 워크스페이스 키로 보냈다면 원래 키로 다시, 만료됐다면 맨 아랫줄대로 한다 |
| 429·5xx 오류 | 같은 토큰으로 다시 보낸다 |
| 재개 토큰 없음 | 처음부터 다시 하거나, 쓰다 만 글을 assistant 메시지 끝에 `text` 블록으로 옮기고 user 메시지로 이어 달라고 한다 |

첫 줄은 의외의 곳에서 걸린다. `tools`와 `output_config`는 JSON 키 순서만 달라져도 바뀐 요청으로 볼 수 있다. 요청을 DB에 넣었다 꺼낼 때 키 순서를 바꾸는 저장소가 있으니 원문 문자열 그대로 보관하는 편이 안전하다. 쓰다 만 블록이 길수록 토큰도 길어지므로 길이 제한이 있는 칸에는 넣지 않는다.

반대로 `max_tokens`, `stream`, `server_timeout_minutes`는 이어 받을 때 바꿔도 된다. 모델과 시스템 프롬프트, 도구는 그대로 둔다. 또 `max_tokens`를 너무 낮추면 첫 줄과 같은 오류가 난다. 다시 보낸 요청도 처리되면 요금이 붙고 웹 검색 같은 서버 도구가 한 번 더 돌 수 있다.

{: .interpret }
출력 형식을 걸고 JSON을 길게 뽑는 작업은 이 기능의 덕을 보기 어렵다. 이런 작업은 한 번에 받을 항목 수를 줄여 여러 요청으로 나누는 쪽이 여전히 낫다.

붙이기 전에 최근 로그에서 `stop_reason`이 `max_tokens`인 응답이 몇 건인지부터 세어 본다. 그 요청들의 `max_tokens`가 모델 한도보다 한참 낮게 잡혀 있었다면 재개 코드를 붙이기 전에 그 값부터 올린다.

<details markdown="1">
<summary>출처 9곳</summary>

- Anthropic, 「Claude Platform release notes」 2026-12-22 항목(Resumable Messages 베타), 12-21 항목(Opus 5.6 단가): [platform.claude.com](https://platform.claude.com/docs/en/release-notes/overview)
- Anthropic 문서, 「Resumable Messages」(동작 방식, SDK 자동 재개, 이어 받는 순서, 쓸 수 있는 모델): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption)
- Anthropic 문서, 「Resumable Messages pricing」(입력·출력 계산 방식): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption-pricing)
- Anthropic 문서, 「Resumable Messages requests and limits」(바꿀 수 있는 필드, 토큰 수명, 서버 시간 제한, 토큰이 없는 경우): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption-requests)
- Anthropic 문서, 「Resumable Messages responses and streams」(응답 필드, replayed): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption-responses)
- Anthropic 문서, 「Resumable Messages with other features」(SDK 도우미, 도구, Batches): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption-special-cases)
- Anthropic 문서, 「Resumable Messages troubleshooting」(오류 코드와 대처): [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/resumption-troubleshooting)
- Anthropic 문서, 「Claude Opus 5.6」(최대 출력 128K, 단가): [platform.claude.com](https://platform.claude.com/docs/en/models/opus-5-6/overview)
- Anthropic, 「anthropic-sdk-python CHANGELOG」 2.25.0(BetaAutoResumeMiddleware 추가): [github.com](https://github.com/anthropics/anthropic-sdk-python/blob/main/CHANGELOG.md)

</details>
