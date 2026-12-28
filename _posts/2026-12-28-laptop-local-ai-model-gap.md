---
layout: post
title: "노트북에서 돌리는 로컬 AI 어디까지 왔나, 최신 모델과의 격차와 메모리별로 고를 모델"
date: 2026-12-28 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["로컬AI", "오픈모델", "Ollama", "MuseGlimmer", "맥북"]
permalink: /posts/2026-12-28-laptop-local-ai-model-gap/
description: "노트북에서 돌아가는 공개 AI 모델은 최신 모델보다 얼마나 뒤처질까. 코딩과 지식 질문에서 격차가 다른 이유, 메모리 16·32·48GB에서 고를 모델, Ollama로 돌릴 때 먼저 바꿀 설정을 알 수 있다."
image: /assets/img/posts/2026-12-28-laptop-local-ai-model-gap.png
mermaid: true
---

회사 계약서나 고객 명단을 챗봇에 붙여 넣으려다 멈칫할 때가 있다. 내 노트북 안에서만 도는 AI라면 마음이 놓일 텐데 성능이 걱정이다. 마침 AI 연구 기관 Epoch AI가 노트북용 공개 모델과 최신 모델의 차이를 계산해 내놨다. 이 글을 읽으면 내 일을 로컬 AI에 맡겨도 되는지, 내 노트북 메모리로는 어떤 모델이 맞는지 고를 수 있다.

{: .summary }
> - 노트북용 모델은 최신 모델을 평균 **11.2개월** 뒤에 따라잡았다. 다만 간격이 벌어지는 중이라 지금 최신 모델 수준은 추세대로면 **16.2개월** 뒤에야 노트북에 들어온다.
> - 코딩은 **5~6개월** 차이인데 자료 없이 외운 지식으로 답하는 시험은 **28개월** 차이다. 자료를 주고 시키는 일부터 맡긴다.
> - Ollama는 그래픽 메모리가 24GB보다 작으면 한 번에 **4천 토큰**만 본다. 긴 문서를 넣기 전에 이 값부터 올린다.

## 평균은 11개월, 지금 최신 모델은 16개월 걸린다

Epoch AI는 매개변수 400억 개 미만인 공개 모델을 노트북용으로 잡았다. 메모리 48GB 맥북 프로에 들어가는 크기다. 여러 시험 성적을 하나로 합친 점수(ECI)로 보면 2024년 1월 이후 이 모델들은 평균 11.2개월 늦게 최신 모델 수준에 닿았다.

지금 1등은 메타가 12월 18일에 공개한 Muse Glimmer 1.5다. 156.3점으로 올해 2월에 나온 Claude Opus 4.6, Gemini 3.1 Pro와 비슷하다. 열 달 전 클라우드에서 쓰던 수준이 노트북에 들어온 셈이다.

그사이 최신 모델은 더 빨리 달아났다.

<div class="stat-row">
  <div class="stat"><b>17.2점</b><span>최신 모델이 1년에 올린 점수</span></div>
  <div class="stat"><b>13.5점</b><span>노트북용 모델이 1년에 올린 점수</span></div>
  <div class="stat"><b>6.3 → 16.2개월</b><span>그때의 최신 수준을 노트북용이 따라잡는 데 걸리는 시간(추세선), 2024년 1월 → 2026년 12월</span></div>
</div>

노트북용 모델도 꾸준히 좋아지고 있지만 최신 모델과 나란히 설 날이 가까워지는 흐름은 아니다. Epoch AI는 지금 추세가 이어지면 올해 6월에 나온 Claude Fable 5 수준이 2027년 중반쯤 노트북에 들어온다고 내다봤다. 90% 신뢰구간은 2027년 5월에서 11월이다.

## 코딩은 반년, 외운 지식은 2년 넘게 뒤처진다

합친 점수보다 쓸모 있는 건 분야별 차이다. 12월 21일 기준으로 노트북용 1등 모델이 최신 모델보다 얼마나 늦었는지 비교하면 이렇게 갈린다.

| 시험 | 재는 능력 | 뒤처진 기간 |
|---|---|---|
| FrontierCode 2.0 | 코딩 | 5.0개월 이상 |
| Terminal-Bench 4.1 | 터미널에서 일 끝내기 | 6.4개월 |
| CritPt v2 | 과학·공학 추론 | 6.7개월 이상 |
| SimpleQA Verified | 검색 없이 사실 맞히기 | 28.5개월 |

'이상'이 붙은 두 줄은 성적이 공개되지 않은 최신 모델이 있어서 실제 차이가 더 클 수 있다.

맨 아랫줄은 모델 크기와 관계가 깊다. Epoch AI가 공개 모델 29개를 비교해 보니 이 시험 점수는 출시일과 거의 상관없었고 모델이 클수록 높았다. 노트북용에서 제일 잘한 Qwen4 35B-A3B도 정답률이 12.9%다. 사람 이름이나 연도, 법 조항을 그냥 물었다면 답을 믿기 전에 따로 확인한다.

{: .interpret }
그래서 로컬 AI에는 답이 들어 있는 자료를 같이 준다. 계약서에서 해지 조항 찾기, 회의록에서 할 일 뽑기, 내 코드 고치기는 읽고 처리하는 일이라 작은 모델의 약점이 덜 드러난다. 업체 정보나 최신 규정을 묻는 일은 검색이 되는 클라우드 AI가 낫다.

```mermaid
flowchart TD
  A[맡길 일] --> B{답이 자료에 있나?}
  B -- 없다 --> C[검색되는 AI]
  B -- 있다 --> D{밖에 못 내나?}
  D -- 그렇다 --> E[로컬 AI]
  D -- 상관없다 --> F[둘 다 시험]
```

## 내 노트북 메모리로 고를 모델

모델 파일은 대화하는 동안 통째로 메모리에 올라간다고 생각하면 고르기 쉽다. 여기에 운영체제와 다른 앱, 대화 내용이 쓸 몫까지 남아야 한다. 아래 크기는 Ollama에서 받는 4비트 안팎의 압축판이다.

| 맥 메모리 | 먼저 받아 볼 모델 | 파일 크기 |
|---|---|---|
| 16GB | Gemma 4 12B | 약 8GB |
| 32GB | Muse Glimmer 1.5 또는 Inkling 2 Mini | 19~20GB |
| 48GB | Qwen4 35B-A3B까지 | 37GB |

32GB 줄은 Ollama 모델 안내에 적힌 조건이고 16GB 줄은 파일 크기로 어림했다. 48GB 줄은 Epoch AI가 같은 용량 맥북에서 Qwen4를 돌려 본 결과를 따랐는데, Ollama 파일이 아닌 다른 압축판이었다. 37GB를 올리면 남는 메모리가 적으니 다른 앱을 닫고 시험한다.

Gemma 4 12B는 위 조사의 최고 기록 목록에 없는 더 작은 모델이라 앞의 격차보다 성능을 낮춰 잡아야 한다. 윈도우 PC에서 Muse Glimmer 1.5를 돌리려면 메모리 24GB짜리 그래픽카드가 필요하다.

압축하면 멍청해질까 걱정된다면 Muse Glimmer 1.5는 메타가 직접 만든 4비트판이 154.7점이었다. 원본보다 1.6점 낮고 오차 범위 안이다. 점수가 확인된 건 메타가 올린 이 파일이고, 다른 사람이 다시 압축해 올린 파일까지 이렇다는 보장은 없다.

속도는 모델마다 차이가 컸다. Epoch AI가 48GB 맥북 프로(M5 Pro)에 코딩 작업 하나를 시켰더니 Qwen4는 4분, Muse Glimmer 1.5는 7분, Inkling 2 Mini는 16분쯤 걸렸다. 한 번 돌린 결과이고 Ollama가 아닌 다른 프로그램으로 쟀으니 내 노트북에서는 다르게 나올 수 있다. 이 맥북은 3,299달러라서 로컬 AI만 보고 사기에는 비싸다. 갖고 있는 노트북에 맞는 모델부터 돌려 보는 편이 낫다.

## 받은 다음 읽는 길이부터 늘린다

Ollama를 설치했다면 16GB 맥 기준으로 이렇게 시작한다.

1. 터미널에서 `ollama run gemma4:12b`를 입력해 모델을 받는다.
2. Ollama 앱 설정에서 한 번에 읽는 길이(context length) 막대를 조금 올린다. Ollama는 웹 검색·에이전트·코딩 도구에 6만 4천 토큰 이상을 권하지만 16GB 맥에서는 메모리가 모자랄 수 있다.
3. 대화를 한 번 한 뒤 다른 터미널 창에서 `ollama ps`를 입력한다. `CONTEXT`가 올린 값인지, `PROCESSOR`가 `100% GPU`인지 본다.
4. `100% GPU`가 아니면 일부를 CPU가 맡아 느려진 상태다. 길이를 줄이거나 더 작은 모델로 바꾼다.
{: .steps }

2번을 건너뛰면 긴 회의록을 넣었을 때 모델이 전체를 보지 못한 채 답할 수 있다. Ollama 기본값이 그래픽 메모리 24GB 미만에서 4천 토큰, 24~48GB에서 3만 2천 토큰이기 때문이다. 16GB 맥은 4천 토큰 쪽이다. 길이를 늘리면 메모리도 더 먹으니 한 번에 끝까지 올리지 말고 `ollama ps`를 보면서 조금씩 올린다.

{: .warning }
Ollama 목록에는 `gemma4:31b-cloud`처럼 이름에 cloud가 붙은 모델도 있다. 이런 모델은 내 노트북이 아니라 서버에서 돌아 입력한 글이 밖으로 나간다. 밖에 내면 안 되는 자료를 다룬다면 `~/.ollama/server.json`에 `{"disable_ollama_cloud": true}`를 넣고(이미 내용이 있으면 중괄호 안에 항목만 더한다) Ollama를 다시 켜서 클라우드 기능을 막아 둔다. 웹 검색도 같이 꺼진다.

명령어가 낯설다면 LM Studio처럼 화면에서 모델을 고르는 앱도 있다. 모델을 한 번 받아 두면 인터넷 없이 대화할 수 있고, 내려받은 모델과 나눈 대화나 넣은 문서는 기기 밖으로 나가지 않는다.

이번 조사에 한국어 성적은 따로 없다. 내용을 잘 아는 우리말 문서 하나를 넣고 요약을 시켜 본다. 빠뜨린 게 몇 개인지 세어 보면 내 일에 써도 될지 점수표보다 빨리 알 수 있다.

<details markdown="1">
<summary>출처 9곳</summary>

- Epoch AI, 「Frontier AI performance arrives in laptop-sized open models approximately 11 months later」(Avery Yen, 2026년 12월, 맨 위 차트도 같은 글, CC BY): [epoch.ai](https://epoch.ai/data-insights/laptop-open-models-eci-gap)
- Meta, 「Muse Glimmer 1.5」 발표: [research.meta.ai](https://research.meta.ai/blog/muse-glimmer-1-5)
- Ollama, 「muse-glimmer-1.5」(크기, 32GB 맥·24GB 그래픽카드 조건): [ollama.com](https://ollama.com/library/muse-glimmer-1.5)
- Ollama, 「inkling-2-mini」(크기, 32GB 맥 조건): [ollama.com](https://ollama.com/library/inkling-2-mini)
- Ollama, 「qwen4」(크기): [ollama.com](https://ollama.com/library/qwen4)
- Ollama, 「gemma4」(크기, cloud 모델 이름): [ollama.com](https://ollama.com/library/gemma4)
- Ollama 문서, 「Context length」(기본값, 권장값, ollama ps): [docs.ollama.com](https://docs.ollama.com/context-length)
- Ollama 문서, 「FAQ」(로컬 실행과 클라우드 기능 끄기): [docs.ollama.com](https://docs.ollama.com/faq)
- LM Studio 문서, 「Offline Operation」: [lmstudio.ai](https://lmstudio.ai/docs/app/offline)

</details>
