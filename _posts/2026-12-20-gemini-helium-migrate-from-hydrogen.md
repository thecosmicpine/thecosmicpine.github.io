---
layout: post
title: "제미나이 헬륨으로 옮기는 법, 하이드로젠과 단가는 같은데 비용이 줄어드는 이유와 바뀐 PDF·영상 기본값"
date: 2026-12-20 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["제미나이", "GeminiAPI", "AI모델", "API비용", "코딩에이전트"]
permalink: /posts/2026-12-20-gemini-helium-migrate-from-hydrogen/
description: "제미나이 헬륨은 하이드로젠과 토큰 단가가 같은데 출력 토큰은 40% 넘게 적다. 모델 ID를 바꾸기 전에 PDF·영상 기본값과 새 생각 단계 minimal에서 무엇을 손봐야 하는지 정리했다."
image: /assets/img/posts/2026-12-20-gemini-helium-migrate-from-hydrogen.png
mermaid: true
---

한 달 전에 `gemini-4-hydrogen`으로 옮긴 서비스가 있다면 이번 소식이 반가우면서도 번거롭다. 구글이 미국 시각 12월 18일 하이드로젠 뒤를 잇는 제미나이 헬륨(Gemini Helium)을 내놨는데 요금표를 열어 보면 토큰 단가가 하이드로젠과 똑같다. 그래도 비용은 줄어든다고 하니 그 차이가 어디서 나오는지부터 볼 만하다. 읽고 나면 모델 ID 한 줄만 바꿔도 되는 서비스인지 PDF·영상 설정부터 손봐야 하는 서비스인지 가를 수 있다.

{: .summary }
> - 헬륨(`gemini-helium`)은 하이드로젠과 같은 100만 토큰당 **입력 $1.50·출력 $7.50**이다. 비용은 **출력 토큰 수**가 줄어서 내려간다.
> - 모델 ID만 바꿔도 호출은 되지만 옵션을 비우면 헬륨이 **PDF는 페이지 그림으로만** 읽고 **동기 영상은 길이에 맞춰** 처리 방식을 고른다.
> - 생각 단계에 **minimal**이 새로 생겼다. 하이드로젠은 이 값을 받으면 **오류**를 낸다.

## 단가는 그대로인데 청구서가 가벼워지는 까닭

출력 요금에는 모델이 답하기 전에 속으로 생각한 토큰까지 들어간다. 그래서 단가가 같아도 생각을 짧게 끝내는 모델이면 청구서가 바로 가벼워진다. 구글 발표로는 헬륨이 기본 설정 그대로 하이드로젠 최고 성능만큼 답하는데 출력 토큰은 40% 넘게 적다.

<div class="stat-row">
  <div class="stat"><b>40%↓</b><span>기본 생각 단계의 출력 토큰(구글 발표)</span></div>
  <div class="stat"><b>20~30%↓</b><span>medium 단계 코딩 예상 비용(구글 사내 시험)</span></div>
  <div class="stat"><b>절반</b><span>배치로 돌릴 때 단가(입력 $0.75·출력 $3.75)</span></div>
</div>

무료 등급에서도 쓸 수 있지만 무료 등급으로 보낸 요청은 구글 제품 개선에 쓰인다. 회사 데이터가 들어가는 요청은 유료 등급으로 돌린다.

| 항목 | 하이드로젠 | 헬륨 |
|---|---|---|
| 모델 ID | `gemini-4-hydrogen` | `gemini-helium` |
| 공개일 | 2026-11-12 | 2026-12-18 |
| 표준 단가(100만 토큰) | 입력 $1.50·출력 $7.50 | 같음 |
| 생각 단계 | low·medium·high(기본)·xhigh | 맨 아래 minimal 추가, 기본 high |
| 컨텍스트 | 입력·생각·출력 합쳐 100만 토큰 | 같음 |
| 종료 일정 | 발표 없음 | 발표 없음 |

{: .interpret }
단가가 같으니 토큰 수와 답만 견주면 된다. 지금 하이드로젠에 보내는 요청 몇백 건을 헬륨으로 다시 돌려 출력 토큰과 답을 나란히 놓으면 40%라는 구글 숫자가 내 일에도 맞는지 보인다. 하이드로젠은 아직 종료 일정이 잡히지 않아 급하게 옮길 일은 없다.

## 모델 ID만 바꿨을 때 결과가 달라지는 곳

하이드로젠을 비롯한 제미나이 4 모델에서 넘어오면 요청 형식이 같아서 `model` 값만 `gemini-helium`으로 바꿔도 호출은 된다. 결과가 달라질 수 있는 건 옵션을 비워 둔 PDF와 영상 요청이다. 헬륨은 이 둘의 기본값을 새로 정했다.

### PDF는 페이지 그림으로만 넘긴다

처리 옵션을 비우면 헬륨은 PDF 각 쪽을 288 DPI 그림으로 바꿔 보내고 파일 속 텍스트를 따로 뽑아 붙이지 않는다. 모델은 그림 속 글자를 보고 읽는다. 뽑아낸 원문 텍스트를 같이 받아야 하는 작업이면 `content_layers`에 `["page_image", "page_text"]`를 넣는다. `page_text`만 넣으면 그림이 빠지고 `page_text`를 적으면 뽑은 텍스트만큼 토큰 값이 더 나온다.

### 영상은 길이를 보고 처리 방식을 고른다

동기 요청에서 영상에 `processing`을 안 적으면 `"auto"`로 돌아간다. 짧은 클립은 1초에 한 장씩 프레임을 보는 `static`으로, 긴 영상은 모델이 필요한 프레임을 골라 자세히 보는 `agentic`으로 처리해서 긴 녹화는 토큰을 최대 88%까지 아낀다. `background=true`로 맡기는 비동기 작업은 다르다. 비워 두면 `static`으로 돌아가니 `"processing": "auto"`를 직접 적는다.

## minimal을 쓰기 전에 볼 것

새로 생긴 minimal은 생각을 거의 하지 않고 바로 답하는 단계다. 빠른 채팅이나 분류처럼 짧게 끝나는 요청에 맞는다. 처음엔 기본값 high로 두고 답이 넉넉하면 한 단계씩 내린다. xhigh는 high로도 안 풀리는 어려운 여러 단계 문제에 남겨 둔다.

```mermaid
flowchart TD
  A[새 요청] --> B{여러 단계 추론?}
  B -- 아니오 --> C{속도가 급함?}
  C -- 예 --> D[minimal]
  C -- 아니오 --> E[low·medium]
  B -- 예 --> F{high로 충분?}
  F -- 예 --> G[high 기본]
  F -- 아니오 --> H[xhigh]
```

단계를 견줄 때는 `max_output_tokens`를 넉넉히 잡는다. 한도에 걸려 답이 중간에 끊기면 생각을 많이 하는 높은 단계가 실제보다 못해 보인다.

헬륨에 문제가 생겨 하이드로젠으로 돌아가야 할 때도 minimal이 걸린다. 하이드로젠은 minimal을 받으면 오류를 내서 모델 ID만 되돌리면 minimal을 넣은 요청이 한꺼번에 실패한다. 생각 단계를 모델 ID 바로 옆에 적어 두고 늘 같이 바꾸면 이 사고를 피할 수 있다.

## 에이전트에 붙일 때

구글이 헬륨을 소개하며 내세운 쓰임새 하나는 여러 개를 동시에 띄우는 서브에이전트다. 계획은 `gemini-4-neon`에 묻고 파일 찾기나 범위가 좁은 수정은 헬륨 여러 개에 나눠 넘기는 식이다. 한 세션 안에서 턴마다 모델을 바꿔도 `previous_interaction_id`로 이어진다.

구글 사내 시험에서는 시키지 않은 일을 벌이는 횟수가 하이드로젠 때보다 반 넘게 줄었다. 외부 문서에 숨긴 지시로 모델을 속이는 공격(간접 프롬프트 인젝션)도 보안 업체 Gray Swan의 시험에서 1.3%만 통했고 하이드로젠은 3.7%였다.

## 옮기는 순서

1. 코드와 설정에서 `gemini-4-hydrogen`을 찾아 모델 ID와 생각 단계를 한곳에 모은다
2. 추출 텍스트가 필요한 PDF 호출에 `content_layers`를 적는다
3. `background=true` 영상 작업에 `"processing": "auto"`를 적는다
4. 평소 요청 몇백 건을 두 모델로 돌려 출력 토큰과 답을 비교한다
5. 답이 쓸 만한 선에서 제일 낮은 생각 단계를 고른 뒤 모델을 바꾼다
{: .steps }

{: .note }
Antigravity처럼 스킬을 쓰는 코딩 에이전트라면 `gemini-api-dev` 스킬을 설치하고 `/gemini-api-dev migrate my app to Gemini Helium`이라고 시켜 이 과정을 맡길 수 있다. 제미나이 앱은 무료 사용자 질문에도 맞으면 헬륨을 골라 쓰게 되고 며칠 앞서 나온 제미나이 에이전트도 기본 모델을 헬륨으로 바꿨다.

하이드로젠이 나오고 한 달 만에 뒤를 잇는 모델이 나왔다. 이번에 만든 비교용 요청 묶음을 버리지 말고 남겨 두면 다음 모델이 나온 날은 같은 묶음을 한 번 더 돌리는 것으로 끝난다.

<details markdown="1">
<summary>출처 5곳</summary>

- Google, 「Introducing Gemini Helium」(2026-12-18): [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- Google AI Studio 문서, 「What's new in Gemini Helium」: [aistudio.google.com](https://aistudio.google.com/docs/whats-new-gemini-helium)
- Google AI Studio 문서, 「What's new in Gemini Hydrogen」: [aistudio.google.com](https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen)
- Google AI Studio 문서, 「Gemini Helium」 모델 페이지: [aistudio.google.com](https://aistudio.google.com/docs/models/gemini-helium)
- Google AI Studio 문서, 「Gemini deprecations」: [aistudio.google.com](https://aistudio.google.com/docs/deprecations)

</details>
