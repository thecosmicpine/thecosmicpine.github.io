---
layout: post
title: "Zapier Next Gen Zaps 쓰는 법, 클로드·ChatGPT에 말로 만든 자동화를 채팅 밖에서 돌리는 기준과 요금"
date: 2026-12-07 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["재피어", "업무자동화", "AI에이전트", "MCP", "클로드"]
permalink: /posts/2026-12-07-zapier-next-gen-zaps-agent-built/
description: "Zapier가 12월 1일 AI 에이전트가 만든 자동화를 대신 돌려 주는 Next Gen Zaps를 공개 베타로 열었다. 클로드에서 첫 Zap을 만드는 순서, 채팅 예약 작업 대신 쓸 때, 태스크 계산법과 켜기 전 주의점을 정리했다."
image: /assets/img/posts/2026-12-07-zapier-next-gen-zaps-agent-built.png
mermaid: true
---

매주 월요일 아침 클로드나 ChatGPT에 "지난주 들어온 리드를 시트에 정리해 줘"라고 같은 말을 하고 있다면, 그 일은 내가 채팅 창을 열어야만 돈다. Zapier가 12월 1일 공개 베타로 연 Next Gen Zaps는 이 부탁을 한 번만 하면 AI 에이전트가 자동화를 코드로 짜서 Zapier에 올리고, 그 뒤로는 채팅도 노트북도 닫힌 채 돌게 한다. 이 글을 읽으면 어떤 일을 Zap으로 넘길지 고르고, 클로드에서 첫 Zap을 만들어 켜기까지의 순서와 드는 비용을 판단할 수 있다.

{: .summary }
> - **12월 1일** 무료·유료 모든 Zapier 계정에 공개 베타. 클로드·ChatGPT 같은 AI 도구에 말로 설명하면 에이전트가 **TypeScript 코드**로 짜서 시험하고 Zapier에 올린다.
> - 만들기·초안 시험·게시는 태스크를 쓰지 않는다. 돌 때는 **앱 동작·외부 호출 1건에 1태스크**이고, AI 도구와 잇는 Zapier MCP 호출은 **2027년 1월 5일**까지 무료다.
> - 고장 나면 Zapier가 기본으로 **스스로 고쳐 새 버전**을 올린다. 한 번에 하나만 돌게 막을 수 없어 **중복 실행**에는 따로 대비해야 한다.

## 채팅에서 만든 자동화가 채팅 밖에서 돈다

다리 역할은 Zapier MCP가 한다. AI 도구와 Zapier를 잇는 연결로, 지금까지는 대화 중에 슬랙 메시지를 보내거나 시트를 읽는 식으로 앱 동작을 그때그때 실행하는 데 썼다. Next Gen Zaps가 붙으면서 같은 연결로 워크플로를 만들고 배포하는 데까지 간다. 클로드·ChatGPT·제미나이·Grok Build(옛 Cursor)처럼 MCP를 지원하는 도구면 된다.

만들어진 Zap은 AI 도구 안이 아니라 Zapier에서 돈다. 시작점은 세 가지다. 정해진 일정, 다른 시스템이 보내는 웹훅, 그리고 새 리드·결제 실패·폼 제출 같은 앱 이벤트다. 한 번 올라가면 어느 AI 도구로 만들었든 같은 방식으로 돌고, 실행 기록이 모두 Zapier에 남는다.

기존에 쓰던 Zap(이제 Classic Zap이라 부른다)은 그대로 돌고, 강제로 옮기지 않는다. 앱 연결도 그대로 가져다 쓴다. Classic Zap 안의 코드 단계(Code by Zapier)가 한 단계를 코드로 바꾸는 것이라면, Next Gen Zap은 처음부터 끝까지 전체가 하나의 코드 워크플로라는 점이 다르다.

## AI 도구의 예약 작업과는 깨우는 방식이 다르다

AI 도구에도 정해진 시각에 에이전트를 깨워 일을 시키는 예약 작업이 있다. 차이는 깨우는 방식이다. 예약 작업은 할 일이 있든 없든 타이머가 되면 모델을 깨워 모든 단계를 다시 돌린다. Zap은 대부분 사건이 생겼을 때만 깨어나고, 정해진 단계를 코드로 똑같이 돌리다가 판단이 필요한 단계에서만 AI를 부른다.

Zapier는 360개 회사의 실제 AI 워크플로 2,944개에 값을 매겨 비교했다. 모델이 정해진 시간마다 깨어나 할 일을 확인하는 방식은 같은 일을 Zap으로 돌릴 때보다 약 2.1배 들었고, 한 달에 30번 미만 도는 워크플로에서는 그 차이가 8.3배였다. 예약 방식에 든 돈의 약 60%가 아무것도 찾지 못한 확인에 쓰였다는 것이 Zapier의 설명이다.

{: .interpret }
이 숫자는 Zapier가 직접 낸 조사라 Zapier에 유리하게 읽힐 수 있다. 다만 "자주 확인하는데 대부분 할 일이 없는 작업"일수록 트리거로 옮길 때 아끼는 몫이 크다는 구조 자체는 어느 도구에나 통한다.

반대로 문서 요약이나 질문 하나처럼 한 번으로 끝나는 일은 그냥 채팅에서 처리하면 된다. Zapier가 꼽는 Zap 후보는 사건이나 일정으로 시작하고, 내가 없을 때도 돌아야 하고, 여러 앱을 거치거나 사람의 승인·감사 기록이 필요한 일이다.

```mermaid
flowchart TD
  A[같은 일을 또 부탁] --> B{반복되는 일인가?}
  B -- 한 번뿐 --> C[채팅에서 끝낸다]
  B -- 반복 --> D{무엇이 시작하나?}
  D -- 앱의 새 기록 --> E[앱 이벤트 트리거]
  D -- 정해진 시각 --> F[일정 트리거]
  D -- 다른 시스템 알림 --> G[웹훅 트리거]
  E --> H[Next Gen Zap]
  F --> H
  G --> H
```

## 클로드에서 첫 Zap은 다섯 단계로 만든다

클로드는 무료 요금제에서도 Zapier 커넥터를 붙일 수 있다. Team·Enterprise 요금제는 Owner가 조직 설정에서 Zapier를 먼저 켜야 하고, Zapier 쪽이 Enterprise 요금제면 계정 소유자나 슈퍼 관리자가 Admin Center의 Beta features 페이지에서 Next Gen Zaps를 켜야 한다.

1. 클로드 메시지 창에 Zapier MCP에 연결해 달라고 부탁한다(Zapier 문서에 붙여 넣을 영어 문장이 있다). Zapier 카드에서 **Connect**를 누르고, 권한 화면의 **Copy prompt** → **Continue** → **Allow** 순서로 진행한 뒤, 클로드로 돌아와 복사한 문장을 붙여 넣으면 온보딩이 돈다.
2. "zapier:build-workflows 스킬을 써서"라고 말한 뒤 할 일을 설명한다. 쓸 앱, 시작점(일정·앱 이벤트·직접 실행), 단계별로 할 일을 넣는다. 예: "zapier:build-workflows 스킬로 Zap을 만들어 줘. 매주 월요일 아침 지난주 세일즈포스에 들어온 리드 수를 세서 구글 시트에 한 줄 추가해."
3. 에이전트가 빌드 계획을 보여 준다. 찾은 앱 연결, 쓸 트리거, 단계 순서를 확인하고 승인한다.
4. 에이전트가 TypeScript 코드를 짜서 초안으로 저장하고 샘플 입력으로 시험한다. 초안 시험은 게시된 워크플로에 영향을 주지 않고 태스크도 쓰지 않는다. 실패하면 에이전트가 고쳐 다시 시험한다.
5. 시험이 통과하면 게시하고, 트리거가 active로 잡혔는지 확인받는다. 직접 보고 싶으면 편집기 링크를 달라고 해 Workflow Manager에서 흐름도와 코드를 본다.
{: .steps }

2번에서 에이전트가 계획 대신 앱 동작 하나만 실행하겠다고 하면 스킬 이름을 다시 말해 준다. 그래도 안 되면 도구 목록이 오래된 것이다. 클로드는 목록을 스스로 새로 고치는 데 3~12시간이 걸릴 수 있어서, 클로드 데스크톱이면 앱을 껐다 켜는 편이 빠르다. 스킬을 아예 못 찾으면 그 Zapier 계정에 아직 Next Gen Zaps 권한이 없다는 뜻이다.

AI 도구 없이 만들 수도 있다. Zapier 왼쪽 사이드바에서 **Automations** → **Zaps** → **+ Create** → **Next Gen Zap**을 고르면 Workflow Manager에서 Zapier가 설명을 듣고 직접 짜 준다. 기존 Classic Zap을 가져와 고치는 것도 여기서 한다.

## 요금은 실제로 돈 동작 수만큼 나간다

요율은 Classic Zap과 같다. 실행 한 번에 실제로 돈 앱 동작과 외부 호출만큼 태스크가 빠진다. 예를 들어 폼이 들어오면 허브스팟 연락처를 만들고, 구글 시트에 한 줄 넣고, 슬랙에 글을 올리는 Zap은 한 번 돌 때 3태스크다.

| 무엇 | 태스크 |
|---|---|
| 만들기·초안 시험·게시 | 쓰지 않음 |
| 앱 동작 1건, 코드가 Zapier를 거쳐 부르는 외부 API 1건 | 각 1 |
| 데이터 모양만 바꾸는 코드, 필터에 걸려 동작 전에 멈춘 실행 | 쓰지 않음 |
| Zapier Tables 같은 무료 앱 동작 | 쓰지 않음 |
| AI by Zapier 같은 특수 동작 | 따로 정한 요율 |
| Zapier MCP 도구 호출(만들 때 샘플 읽기 포함) | 2027-01-05 정오(미 동부)까지 무료, 이후 1 |

여기에 AI 도구 쪽 토큰 값은 따로 든다. 무료 Zapier 계정은 12월 31일까지 Pro 체험이 붙는다.

## 켜기 전에 정할 것은 자동 수정과 중복 실행이다

새 Zap에는 에이전트 관리(agentic management)가 기본으로 켜진다. 실행이 실패하면 에이전트가 원인을 찾아 고친 초안을 시험하고 새 버전으로 올리는데, 처음 설정은 묻지 않고 고치는 "Automatically fix"다. 다른 시트나 채널로 대상을 바꾸는 수정, 앱 연결을 더하거나 바꾸는 수정, 데이터를 쓰는 곳이나 읽는 범위를 바꾸는 수정, 추측에 기대는 수정은 자동 수정 상태에서도 승인을 먼저 묻는다. Workflow Manager의 **Settings** → Agentic management에서 "Suggest fixes"로 바꾸면 모든 수정을 승인 뒤에 올린다.

{: .warning }
수정본 시험은 실제 데이터와 앱 연결로 돈다. 메일을 보내거나 레코드를 만드는 Zap이면 시험 중에도 진짜 메일이 나가고 진짜 레코드가 생길 수 있다.

중복도 챙길 곳이다. Next Gen Zap은 한 번에 하나만 돌게 제한할 수 없어서, 같은 레코드를 빠르게 여러 번 고치면 실행이 겹쳐 같은 메일이 두 번 나갈 수 있다. Classic Zap을 가져오면 복사본이 생길 뿐 원본은 계속 돌기 때문에, 원본을 끄지 않으면 같은 일이 두 번 실행된다.

그 밖의 제한은 다음과 같다. 베타라 바뀌거나 중단될 수 있다고 Zapier가 밝혀 둔 점도 함께 본다.

- 코드는 20만 자까지, 트리거는 하나만
- 한 실행의 단계 합계가 30분을 넘으면 실패(대기 시간은 빼고, 대기는 최대 1년)
- 다른 Zap을 부르는 Sub-Zap과 변수 기능은 아직 없음
- 공유는 보기 권한만, 편집·게시·실행은 소유자만
- 앱이 새 버전을 내도 동작 단계는 자동으로 옮겨 주지 않음

{: .tip }
> - [ ] 처음엔 민감한 데이터가 없는 계정·앱으로 위험이 낮은 일부터 만든다
> - [ ] 수정 방식을 "Automatically fix"로 둘지 "Suggest fixes"로 바꿀지 정한다
> - [ ] Classic Zap을 가져왔다면 원본을 끈다
> - [ ] 메일 발송처럼 두 번 돌면 곤란한 단계에는 중복을 막는 확인을 넣어 달라고 한다

자동화를 손수 짜던 사람에게 이 베타가 덜어 주는 일은 서버·API 키·재시도 관리이고, 대신 남는 일은 검토다. 팀에 들이기 전에 에이전트가 짠 코드와 Zapier가 스스로 고친 버전을 누가 볼지, 편집 권한이 소유자 한 명에게만 있다는 빈틈을 어떻게 메울지부터 정해 두면 된다.

<details markdown="1">
<summary>출처 7곳</summary>

- Zapier 블로그, Wade Foster 「Your agent builds it. Zapier keeps it running. Agent-built Zaps are now in public beta.」(2026-12-01): [zapier.com](https://zapier.com/blog/agent-built-zaps/)
- Zapier 도움말, 「Get started with Next Gen Zaps」(2026-12-01 수정): [help.zapier.com](https://help.zapier.com/hc/en-us/articles/48391476448141-Get-started-with-Next-Gen-Zaps)
- Zapier 문서, 「Connect Claude to Zapier MCP」: [docs.zapier.com](https://docs.zapier.com/mcp/get-started/connect/claude)
- Zapier 문서, 「How Next Gen Zaps and the Zapier SDK are billed」: [docs.zapier.com](https://docs.zapier.com/zaps/how-zaps-and-the-zapier-sdk-are-billed)
- Zapier 문서, 「Agentic management in Next Gen Zaps」: [docs.zapier.com](https://docs.zapier.com/zaps/agentic-management-in-zaps)
- Zapier 문서, 「Next Gen Zap limitations」: [docs.zapier.com](https://docs.zapier.com/zaps/zap-limitations)
- Zapier 제품 페이지, 「Next Gen Zaps」(만들기·시험 무료 FAQ): [zapier.com](https://zapier.com/workflows)

</details>
