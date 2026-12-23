---
layout: post
title: "Claude Sonnet 5.6·Opus 5.6으로 옮기는 법, 단가는 같은데 비용이 달라지는 이유와 먼저 고칠 코드"
date: 2026-12-23 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드API", "소넷5.6", "오퍼스5.6", "구조화출력", "API요금"]
permalink: /posts/2026-12-23-claude-sonnet-opus-5-6-migration/
description: "Claude Sonnet 5.6과 Opus 5.6은 5.5와 토큰 단가가 같다. 그래도 작업당 비용이 달라지는 이유, effort를 고르는 기준, 생각 끄기와 JSON 출력 코드에서 모델 이름을 바꾸기 전에 고칠 곳을 정리했다."
image: /assets/img/posts/2026-12-23-claude-sonnet-opus-5-6-migration.png
mermaid: true
---

고객 문의를 읽고 JSON 한 덩어리로 정리해 주는 서비스를 Claude Sonnet 5.5로 돌리고 있다고 하자. 12월 21일 토큰 단가가 똑같은 Sonnet 5.6과 Opus 5.6이 나왔으니 모델 이름만 바꾸고 싶어진다. 그런데 생각을 꺼 두었거나 스키마에 `nullable`이 들어 있으면 이름만 바꿔도 오류가 난다. 이 글을 읽으면 내 코드에서 먼저 고칠 곳을 찾고, 청구액이 튀지 않게 effort 값을 정할 수 있다.

{: .summary }
> - 단가는 그대로다. 100만 토큰당 Sonnet 5.6은 입력 **$2**·출력 **$10**, Opus 5.6은 **$4**·**$20**이다.
> - Sonnet 5.6은 생각을 끌 수 없다. 끄고 쓰던 코드는 effort를 **low**로 두고 `max_tokens`를 분류·채팅은 약 **1,024**, 코딩·문서는 약 **16,000** 늘린다.
> - JSON 출력을 쓰면 파싱 전에 `stop_reason`이 **end_turn**인지 먼저 본다. 200 응답이어도 쓸 수 있는 JSON이 없을 수 있다.

## 단가가 같아도 작업당 비용은 같지 않다

청구액은 단가에 토큰 수를 곱한 값이라, 모델이 한 작업에 쓰는 토큰이 달라지면 단가가 같아도 비용이 움직인다. 코딩 평가에서는 Sonnet과 Opus가 반대로 움직였다. 아래는 Anthropic이 공개한 코딩 평가 FrontierCode 2.0의 결과다.

| 모델과 effort | 점수 | 한 번 돌리는 비용 |
|---|---|---|
| Sonnet 5.5, medium | 15% | $0.37 |
| Sonnet 5.6, low | 42% | $0.48 |
| Sonnet 5.6, medium | 47% | $0.59 |

같은 medium끼리 견주면 Sonnet 5.6은 점수가 세 배로 뛴 대신 비용도 60%쯤 늘었다. Anthropic은 비용이 중요하면 low로 쓰라고 권하는데, 이 평가에서는 low도 5.5의 medium보다는 비싸다. Opus 5.6은 같은 평가의 medium에서 31%이던 점수를 56%로 올리면서 비용은 오히려 5.5보다 낮았다.

여러 능력을 묶어 재는 Artificial Analysis 지수에서는 결과가 다르다. medium끼리 비교했을 때 두 모델 모두 5.5보다 작업당 비용이 낮았다. 다만 5.6 쪽 비용은 Artificial Analysis가 센 토큰 수로 Anthropic이 추정한 값이다.

기본값이 바뀐 점도 셈에 넣어야 한다. effort를 적지 않은 요청은 Sonnet 5.5에서 high로 돌았지만 5.6에서는 medium으로 돈다. Claude Code에서 기본값끼리 비교하면 Sonnet 5.6이 10%쯤 더 든다.

{: .interpret }
코딩 에이전트를 Sonnet 5.5로 돌리는 팀은 단가가 그대로여도 청구액이 늘 수 있다. Opus는 5.5도 5.6도 기본값이 medium이라, 기본값 그대로 옮기면 비용이 비슷하거나 줄어들 여지가 있다. 어느 쪽이든 공개 평가의 숫자라서, 내 작업 몇십 건으로 완료 건당 비용을 다시 재야 판단이 선다.

## 생각을 끄고 쓰던 Sonnet 코드는 바로 막힌다

Sonnet 5.5에서는 `thinking: {"type": "between_tools"}`로 답하기 전의 생각을 끌 수 있었다. Sonnet 5.6은 이 설정에 400 오류를 돌려준다. `thinking` 항목을 빼거나 `adaptive`로 바꾸고, 생각을 줄이고 싶으면 effort를 low로 둔다.

설정을 고친 뒤에는 `max_tokens`를 본다. 생각도 출력 토큰으로 계산되고 `max_tokens`에 포함되니, 한도를 빠듯하게 잡아 둔 코드는 답을 쓰기도 전에 멈출 수 있다. low 기준으로 늘릴 폭은 용도마다 다르다.

| 생각을 끄고 쓰던 용도 | `max_tokens`에 더할 값 |
|---|---|
| 코딩·에이전트·문서 작성 | 약 16,000 |
| 분류기 | 약 1,024 |
| 채팅·고객 상담 | 약 1,024 |

응답의 첫 블록이 생각 블록일 수도 있다. `content[0].text`로 답을 꺼내던 코드는 여기서 깨지므로 블록의 `type`을 보고 골라야 한다. 채팅은 첫 글자가 늦게 뜰 수 있으니 먼저 시험해 본다. low로도 느리고 프롬프트로 생각을 줄여도 모자라면, 그 기능만 Sonnet 5.5에 남겨 두면 된다.

## JSON 출력은 200 응답도 믿지 말고 멈춘 이유부터 본다

구조화 출력(structured outputs)은 정해 둔 스키마에 맞춰 JSON을 받는 기능이다. 5.6 두 모델에서는 끝내 스키마에 맞는 답이 나오지 않으면 `schema_enforcement_failed`라는 이유로 응답이 끝난다. 상태 코드는 200이고 내용은 비었거나 중간에 잘려 있을 수 있다. HTTP 오류만 잡던 코드는 이걸 정상 응답으로 여기고 파싱하다가 예외를 낸다. Amazon Bedrock에서는 같은 일이 400 오류로, 스트리밍이면 오류 이벤트로 돌아온다.

스키마도 손봐야 한다. OpenAPI에서 흔히 쓰는 `nullable`처럼 JSON Schema 표준이 아닌 키워드는 대부분 400 오류를 낸다. 단순한 문자열 항목이라면 `"type": ["string", "null"]`로 바꾸고, `enum`이나 `const`가 붙은 항목은 `anyOf`에 `{"type": "null"}`을 한 갈래로 넣는다. 아래 코드는 멈춘 이유 확인, `null` 허용, 생각 블록 처리를 함께 담은 예다.

```python
import json
import anthropic

client = anthropic.Anthropic()

SCHEMA = {
    "type": "object",
    "properties": {
        "category": {"type": "string"},
        # nullable 대신 null을 타입에 넣는다
        "order_id": {"type": ["string", "null"]},
    },
    "required": ["category", "order_id"],
    "additionalProperties": False,
}

def extract(text, tries=2):
    for _ in range(tries):
        res = client.messages.create(
            model="claude-sonnet-5-6",
            max_tokens=4096,
            output_config={
                "effort": "low",
                "format": {"type": "json_schema", "schema": SCHEMA},
            },
            messages=[{
                "role": "user",
                "content": f"문의 종류(category)와 주문번호(order_id)를 뽑아 줘. 주문번호가 없으면 null.\n\n{text}",
            }],
        )
        if res.stop_reason == "end_turn":
            texts = [b.text for b in res.content if b.type == "text"]
            return json.loads(texts[-1])
        print("쓸 수 없는 응답:", res.stop_reason)
        if res.stop_reason != "schema_enforcement_failed":
            break  # max_tokens면 한도를 늘리고, refusal이면 따로 처리한다
    return None  # 사람에게 넘긴다
```

주문번호를 `null`로 열어 둔 데에는 이유가 있다. 원문에 없는 값을 스키마가 꼭 달라고 하면 모델이 값을 지어내거나 스키마를 못 맞출 수 있다. 이런 실패는 다시 보내도 잘 풀리지 않으니, 재시도 횟수를 늘리기보다 `null`을 허용하는 편이 낫다. `max_tokens`는 생각까지 합쳐 예상 출력의 두 배쯤 잡는다.

## 대화 앞부분을 고치는 코드는 두 모델 모두에서 막힌다

여러 번 주고받는 챗봇이나 에이전트라면 대화 기록을 쌓는 방식도 봐야 한다. 대화 중간에 시스템 프롬프트나 도구 목록, 앞선 메시지를 고친 뒤 생각 블록을 다시 보내면 기본으로 400 오류가 난다. 지시를 바꿔야 할 때는 앞을 그대로 두고 뒤에 덧붙이거나 새 대화를 연다. 앞의 예제처럼 한 번 묻고 끝나는 요청은 해당하지 않는다.

## Opus 5.6은 데이터 보존 계약부터 확인한다

Opus 5.6에는 Sonnet 5.6에 없는 조건이 하나 붙는다. 자격을 갖춘 조직이 아니면 30일 데이터 보존이 필수다. Claude API를 표준 보존 계약으로 쓰는 조직은 이미 조건을 채우고 있어서 바꿀 것이 없다. 데이터를 남기지 않는 계약(ZDR)을 맺은 회사는 400 오류가 날 수 있으니, 코드보다 계약을 먼저 확인한다. Google Cloud의 Google 관리형에서는 데이터 공유를 켜기 전까지 403 오류가 나고, 다른 클라우드에서도 보존 설정을 따로 켜야 할 수 있다.

```mermaid
flowchart TD
  A[5.6으로 교체] --> B{어느 모델?}
  B -- Sonnet --> C[생각 끄기 확인]
  B -- Opus --> D[보존 계약 확인]
  C --> E[JSON 처리 점검]
  D --> E
  E --> G[대화 기록 점검]
  G --> F[effort별 비용]
```

## 옮기는 순서

1. Claude Code가 있으면 `/claude-api list what breaks moving to claude-sonnet-5-6. Don’t edit code.`를 실행해 깨질 곳만 먼저 뽑는다. Opus라면 이름을 `claude-opus-5-6`으로 바꾼다
2. 코드에서 `between_tools`, `content[0].text`, `nullable`을 검색해 고치고, 대화 중간에 `system`이나 `tools`를 바꾸는 곳이 있는지 본다
3. JSON을 파싱하거나 도구를 실행하기 전에 `stop_reason`을 확인하는 분기를 넣는다
4. 실제 작업 몇십 건을 low와 medium으로 돌려 완료 건당 비용과 품질을 적는다
5. 트래픽은 조금씩 넘긴다. Claude API에서 5.6은 같은 계열 5.5와 속도 제한을 나눠 쓰고, 급히 늘릴 때 걸리는 한도(ramp limit)는 따로 있다
{: .steps }

{: .warning }
Sonnet 4.6이나 Opus 4.6처럼 더 오래된 모델에서 바로 건너오면 고칠 곳이 늘어난다. `temperature`·`top_p`·`top_k`, 생각 예산(`budget_tokens`), 도구 강제 호출(`tool_choice`의 any·tool)도 400 오류를 낸다. 앞의 세 값은 API 버전에 따라 기본값을 보내도 막힌다.

이번에 넣은 `stop_reason` 분기와 effort별 비용표는 다음에도 쓸 수 있다. 새 모델이 나오면 발표문의 점수표보다 이 작업 몇십 건을 먼저 돌려 보면 된다.

<details markdown="1">
<summary>출처 7곳</summary>

- Anthropic, 「Introducing Claude Opus 5.6 and Claude Sonnet 5.6」(2026-12-21): [anthropic.com](https://www.anthropic.com/news/claude-opus-5-6-and-sonnet-5-6)
- Claude Platform Docs, 「What's new in Claude Sonnet 5.6」: [platform.claude.com](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6)
- Claude Platform Docs, 「Claude Sonnet 5.6 migration guide」: [platform.claude.com](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)
- Claude Platform Docs, 「What's new in Claude Opus 5.6」·「Claude Opus 5.6 migration guide」: [whats-new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6), [migration-guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
- Claude Platform Docs, 「Handling output that never matches a schema」·「Structured outputs on later models」: [output-that-never-matches](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches), [later-models](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)
- Claude Platform Docs, 「Pricing」: [platform.claude.com](https://platform.claude.com/docs/en/about-claude/pricing)
- Claude Platform Docs, 「API and data retention」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)

</details>
