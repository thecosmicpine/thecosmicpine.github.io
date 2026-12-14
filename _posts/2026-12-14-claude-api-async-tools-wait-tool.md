---
layout: post
title: "Claude API 비동기 도구(async tools) 쓰는 법, 몇 분 걸리는 도구를 running으로 먼저 답하고 결과는 나중에 보내기"
date: 2026-12-14 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드API", "비동기도구", "AI에이전트", "도구호출", "프롬프트캐싱"]
permalink: /posts/2026-12-14-claude-api-async-tools-wait-tool/
description: "12월 9일 Claude Messages API에 비동기 도구가 생겼다. 테스트·빌드처럼 몇 분 걸리는 도구에 running으로 먼저 답하는 법, wait 도구 선언, 늦은 결과를 보낼 때 400 오류를 피하는 규칙을 알 수 있다."
image: /assets/img/posts/2026-12-14-claude-api-async-tools-wait-tool.png
mermaid: true
---

코딩 에이전트에게 테스트를 돌리라고 하면 테스트가 끝날 때까지 에이전트가 멈춰 있다. 그사이 사용자가 지금 어디까지 했느냐고 물어도 답이 없다. 12월 9일 Claude Messages API에 생긴 비동기 도구(async tools)가 이 멈춤을 푼다. 이 글을 읽으면 내 도구 중 무엇을 비동기로 바꿀지 고르고 wait 도구 선언부터 늦은 결과 보내기까지 400 오류 없이 붙일 수 있다.

{: .summary }
> - 몇 분 걸리는 도구 호출에 `status: "running"` 결과로 **먼저 답하면** Claude는 다른 도구를 부르고 사용자 질문에도 답하면서 일을 이어 간다.
> - 대화 첫 요청부터 `tools`에 **wait 도구**(`wait_20261101`)를 넣고 진짜 결과는 나중에 **같은 tool_use_id**로 보낸다.
> - 몇 초면 끝나는 도구에는 쓰지 않는다. 결과를 따로 보낼 때마다 **요청과 응답이 한 번씩** 더 들고 Batch 요청에서는 아예 안 된다.

## 느린 도구 하나가 대화 전체를 붙잡고 있었다

지금까지 도구 호출은 결과를 한 번만 받았고 그 결과가 올 때까지 대화가 멈췄다. 같은 응답에서 빠른 도구를 함께 불렀어도 느린 도구가 끝나기 전에는 빠른 쪽 결과조차 Claude에게 가지 않았다. 이제는 한 호출에 결과를 여러 번 보낼 수 있다. 첫 결과로 아직 돌고 있다는 것만 알려 주면 Claude는 그 호출을 열어 둔 채 다른 일을 하다가 일이 끝나면 진짜 결과를 따로 받는다.

그렇다고 API가 대신 기다려 주지는 않는다. 연결도 열어 두지 않고 시간 제한도 없다. 어떤 작업이 아직 도는지 챙겼다가 끝나면 결과를 넣어 주는 건 앱 몫이다.

쓸 수 있는 모델은 플랫폼마다 조금씩 다르다. 자주 쓰는 세 곳만 추리면 이렇다.

| 어디서 | 되는 모델 | 걸리는 점 |
|---|---|---|
| Claude API | Fable 5·5.1·5.2, Mythos 5·5.1·5.2, Opus 4.8·5·5.5, Sonnet 5·5.5, Haiku 5.5 | 없음 |
| Amazon Bedrock(bedrock-runtime) | Claude API 목록에서 Mythos 5만 빠짐 | InvokeModel로만 됨, Converse·GovCloud 안 됨 |
| Microsoft Foundry(Azure 호스팅) | Opus·Sonnet·Haiku만 | Fable·Mythos 안 됨 |

코드에서 미리 확인하려면 Models API가 돌려주는 `capabilities.async_tools.supported` 값을 보면 된다.

## 어떤 도구를 비동기로 바꿀까

맞는 도구는 테스트 실행, 빌드, 다른 시스템에 맡긴 작업처럼 몇 분씩 걸리는 것이다. 몇 초면 끝나는 도구는 보통 결과로 답하는 편이 낫다. 결과를 나중에 보내면 그때마다 요청과 Claude 응답이 한 번씩 더 오가서 토큰이 더 나간다.

비동기로 만들 수 있는 건 내가 정의하고 내 앱이 실행하는 사용자 정의 도구뿐이다. 웹 검색 같은 서버 도구, MCP 커넥터 도구, bash·텍스트 편집기·메모리·컴퓨터 사용처럼 Anthropic이 형식을 정해 둔 도구, Claude가 짠 코드 안에서 나온 호출은 안 된다. 에이전트가 오래 걸리는 명령을 bash 도구로 돌리고 있다면 그 명령만 따로 사용자 정의 도구로 빼야 한다.

도구 정의에는 비동기 표시가 없어서 호출이 올 때마다 내 앱이 정한다. 느린 도구는 늘 running으로 답해도 된다. 몇 초 기다려 보고 안 끝났을 때만 running으로 넘기는 방법도 있다. `run_in_background` 같은 입력 칸을 만들어 Claude에게 고르게 해도 된다.

```mermaid
flowchart TD
  A{몇 분 걸리나?} -- 아니오 --> B[보통 결과로 답하기]
  A -- 예 --> C{내가 만든 도구?}
  C -- 아니오 --> D[명령만 따로 빼기]
  C -- 예 --> E{Batch 요청?}
  D --> E
  E -- 예 --> B
  E -- 아니오 --> F[running으로 먼저 답]
```

## 붙이는 순서: wait 도구 선언에서 늦은 결과까지

1. 대화 첫 요청의 `tools`에 wait 도구를 넣고 이후 요청마다 그대로 둔다. 중간에 넣으면 `tools`가 바뀌어 프롬프트 캐시가 깨진다. `wait`라는 이름의 내 도구가 이미 있으면 그 도구 이름부터 바꾼다.
2. 느린 호출이 오면 작업을 시작하고 첫 결과로 `status: "running"`을 보낸다. 내용은 짧게 쓰고 작업 번호(job ID)는 꼭 넣는다. 여기에 다 끝났다는 듯한 말을 쓰면 Claude가 정말 끝난 줄 알 수도 있다.
3. Claude가 `wait`를 부르면 결과가 나올 때, 사용자가 말을 걸 때, 시간 제한이 될 때 중 먼저 오는 때까지 답을 미룬다. 돌고 있는 호출이 없거나 같은 응답에서 다른 도구도 불렀다면 바로 답한다.
4. 작업이 끝나면 다음 user 메시지에 처음 호출의 `tool_use_id`로 결과를 넣는다. `status`를 안 쓰면 끝난 것으로 처리되고 실패했다면 `"failed"`를 넣는다.
5. Claude가 턴을 끝내도(`end_turn`) 루프를 닫지 않는다. 결과가 나오면 그 결과를 담은 user 메시지로 대화를 이어 간다.
{: .steps }

1번과 2번에 들어가는 블록은 이렇게 생겼다.

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Started job 12. The tests are still running.",
  "status": "running"
}
```

`max_wait_seconds`에는 1부터 86400(하루)까지 넣을 수 있다. 이 값은 Claude에게 알려 주기만 하고 API가 지켜 주지는 않으니 실제 제한은 내 앱이 건다. wait 호출 하나를 붙잡아 둘 수 있는 시간은 Claude가 그 호출에 적은 `timeout_seconds`와 `max_wait_seconds` 중 작은 쪽이다.

4번은 wait 호출에 대한 답과 늦은 결과를 한 메시지에 함께 보낸다. 결과 블록은 메시지 맨 앞, 사용자 글보다 먼저 둔다.

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
    { "type": "tool_result", "tool_use_id": "toolu_01", "content": "227 passed, 1 failed: test_login" }
  ]
}
```

wait 호출에 답하는 문구는 Anthropic이 권하는 것이 있다. 결과가 왔으면 `A result arrived.`, 결과 없이 시간만 지났으면 `No news. The wait ended after {seconds} seconds.`, 돌고 있는 호출이 없으면 `No call is running.`이다. API가 문구를 검사하지는 않는다.

## 400 오류가 나는 자리

늦은 결과는 보통 결과보다 지킬 규칙이 많다. 오류 문서에 있는 것 중 자주 걸릴 만한 것만 추렸다.

| 이렇게 하면 | 결과 |
|---|---|
| 끝난 호출의 도구를 `tools`에서 뺀다 | 400 오류 |
| running·늦은 결과가 남은 대화에서 wait 도구를 뺀다 | 400 오류 |
| Claude 응답 없이 한 호출에 결과 두 개를 잇달아 보낸다 | 400 오류(연달아 보낸 user 메시지는 하나로 합쳐진다) |
| 최종 결과 뒤에 같은 호출 결과를 또 보낸다 | 400 오류 |
| 늦은 결과가 있는 대화에 `compaction` 파라미터를 쓴다 | 400 오류 |
| Message Batches에 wait 도구나 `status`를 넣는다 | 그 요청은 errored로 끝난다 |

진행 상황도 running 결과로 보낼 수 있다. 다만 보낼 때마다 요청과 응답이 한 번씩 더 든다. 그러니 쌓인 출력은 모아서 한 블록으로 보낸다. 기다림이 길어 프롬프트 캐시 수명을 넘기면 캐시도 날아간다. 캐시를 지키려면 만료 전에 직전 요청, 그러니까 Claude가 wait로 답한 요청을 `max_tokens: 0`으로 한 번 더 보내 둔다.

{: .note }
Haiku 5.5는 늦은 결과와 사용자 말이 한 메시지에 같이 있으면 결과를 더 자주 놓친다. 이 모델에서는 결과를 먼저 따로 보내고 Claude 응답을 받은 뒤 사용자 말을 보낸다.

## 결제·배포 도구는 Claude 판단에 맡기지 않는다

Claude는 기다리는 동안에도 일을 하니까 승인이 나기 전에 배포나 환불 도구부터 부를 수도 있다. 결과가 한참 뒤에 들어오는 만큼 다른 도구가 가져온 이메일이나 빌드 로그 속 가짜 문장이 결과 행세를 하기도 쉬워진다.

{: .warning }
되돌리기 어려운 도구는 내 코드에 남은 승인 기록이 없으면 호출을 `failed`로 돌려준다. 받는 사람·주소·URL은 Claude가 보낸 값을 쓰지 말고 ID만 받아 내 기록에서 찾는다.

늦은 결과만 담아 보낸 user 메시지는 사용자가 쓴 말이 아니다. 그 뒤에 Claude가 위험한 도구를 부르더라도 사용자 승인으로 치면 안 된다. 바깥에서 온 글을 결과에 담을 때는 어디서 온 글인지 함께 적고 `<`, `>`를 `&lt;`, `&gt;`로 바꿔 넣는다. 고칠 소스 코드처럼 Claude가 원문 그대로 봐야 하는 글은 예외다.

드물지만 Claude가 늦은 결과를 놓치고 같은 도구를 또 부를 때도 있다. 두 번 돌면 돈이 들거나 무언가 바뀌는 도구라면 이미 도는 작업이나 저장해 둔 결과를 돌려주게 만든다. 사용자가 취소해서 작업을 접을 때는 호출을 running으로 남기지 않는다. 작업 번호와 `This tool call was stopped before it finished. Its outcome is unknown.`을 담은 `failed` 결과로 닫는다. HIPAA 설정을 켠 조직에서는 이 기능을 쓸 수 없다.

{: .interpret }
비동기 도구는 Claude를 더 똑똑하게 만들기보다 기다리는 시간을 쓸모 있게 만드는 기능이다. 그 대신 돌고 있는 작업 목록과 대기 시간 제한, 중복 실행 막기는 앱이 맡는다. 도구 루프를 직접 고치기 부담스럽다면 Anthropic이 루프를 대신 돌리는 Claude Managed Agents에서 세션을 만들 때 `async_tools`를 `{"type": "enabled"}`로 켜는 쪽(베타)이 손이 덜 갈 수 있다.

비동기로 바꿀 첫 도구는 가장 오래 걸리는 도구보다 두 번 불려도 탈이 없는 도구가 낫다. 테스트는 두 번 돌면 시간만 버리지만 배포는 두 번 나가면 사고가 된다.

<details markdown="1">
<summary>출처 7곳</summary>

- Anthropic, 「Claude Platform release notes」 2026-12-09 항목(Messages API 비동기 도구, Managed Agents 비동기 도구 베타): [platform.claude.com](https://platform.claude.com/docs/en/release-notes/overview)
- Anthropic 문서, 「Async tools」(동작 방식, 쓸 수 있는 플랫폼·모델): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)
- Anthropic 문서, 「Make tool calls async」(wait 도구, running 결과, 늦은 결과 규칙): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async)
- Anthropic 문서, 「Manage async tool calls」(진행 상황 보내기, 호출 일찍 끝내기): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls)
- Anthropic 문서, 「Handle async tool output safely」(위험한 단계, 신뢰할 수 없는 출력): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely)
- Anthropic 문서, 「Async tools with other features」(프롬프트 캐싱, Batch, compaction): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features)
- Anthropic 문서, 「Async tool errors」(400 오류 목록, HIPAA 조직): [platform.claude.com](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors)

</details>

