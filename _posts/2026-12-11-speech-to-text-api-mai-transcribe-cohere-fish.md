---
layout: post
title: "회의 녹음 받아쓰기 API 고르는 법, MAI-Transcribe-2.5·Cohere Transcribe 2·Fish Audio의 한국어·화자 구분·요금 차이"
date: 2026-12-11 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["음성인식", "받아쓰기", "회의록", "AI요금", "오픈웨이트"]
permalink: /posts/2026-12-11-speech-to-text-api-mai-transcribe-cohere-fish/
description: "12월 첫 주 마이크로소프트·Cohere·Fish Audio가 낸 음성 인식 모델의 한국어 지원, 화자 구분, 녹음 1시간 요금을 비교하고, 회의 녹음을 어디로 보낼지 고르는 기준과 내 녹음으로 시험하는 순서를 정리했다."
image: /assets/img/posts/2026-12-11-speech-to-text-api-mai-transcribe-cohere-fish.png
mermaid: true
---

사내 회의록 도구나 상담 통화 분석을 직접 만들려면 결국 음성 인식(받아쓰기) API를 하나 골라야 한다. 12월 2일부터 7일 사이에 마이크로소프트, Cohere, Fish Audio가 차례로 새 받아쓰기 모델을 냈고, 셋 다 녹음 1시간에 0.2달러가 안 되는 값을 붙였다. 값이 이만큼 내려오면 고르는 기준은 요금보다 한국어를 받는지, 누가 말했는지 나눠 주는지, 녹음이 어디서 처리되는지로 옮겨 간다. 이 글을 읽으면 세 모델을 이 세 기준으로 나눠 보고, 내 회의 녹음 10분으로 어느 쪽을 쓸지 정할 수 있다.

{: .summary }
> - 녹음 1시간 받아쓰기 값이 **0.1달러 안팎**까지 내려와, 이제는 **한국어·화자 구분·처리 위치**로 고른다.
> - **한국어**는 MAI-Transcribe-2.5(65개 언어)와 Cohere Transcribe 2(14개 언어)가 지원 목록에 적었고, Fish Audio는 발표·문서에 언어 목록이 없다.
> - **누가 말했는지**가 필요하면 MAI·Fish, 녹음을 **회사 밖으로 못 내보내면** Cohere 가중치를 직접 돌린다.

## 일주일 사이 세 회사가 받아쓰기 값을 1시간 0.1달러 근처로 맞췄다

마이크로소프트는 12월 3일 MAI-Transcribe-2.5를 공개 미리보기(public preview)로 내놓았다. 1시간짜리 녹음을 6초 안에 받아쓴다고 밝혔다(마이크로소프트 내부 측정). Microsoft Foundry의 Azure Speech, OpenRouter, Vercel에서 부를 수 있다.

Cohere는 12월 7일 Transcribe 2(20억 매개변수)와 작은 Transcribe 2 Nano(4억 5천만 매개변수)를 오픈 웨이트로 공개했다. Apache 2.0 라이선스로 허깅페이스에 가중치를 올렸고, Cohere API와 OpenRouter로도 부를 수 있다.

Fish Audio는 12월 2일 녹음 파일용 Transcribe 2 Pro와 실시간 통화용 Transcribe Stream 2를 냈다. 연말까지는 할인 값이고, 정가로 돌아가는 때는 미국 태평양 시간 1월 1일 0시, 한국 시간으로 1월 1일 오후 5시다.

<div class="stat-row">
  <div class="stat"><b>$0.10</b><span>MAI-Transcribe-2.5, 녹음 1시간</span></div>
  <div class="stat"><b>약 $0.09</b><span>Cohere Transcribe 2, OpenRouter 초당 요금을 1시간으로 환산</span></div>
  <div class="stat"><b>$0.06→$0.16</b><span>Fish Audio Transcribe 2 Pro, 1월 1일부터 정가</span></div>
</div>

| 모델 | 녹음 1시간 요금 | 한국어 · 화자 구분 |
|---|---|---|
| MAI-Transcribe-2.5 (마이크로소프트, 미리보기) | 0.10달러 | 지원 목록에 한국어 있음 · 화자 구분 있음 |
| Cohere Transcribe 2 (오픈 웨이트) | 약 0.09달러(OpenRouter), 직접 돌리면 서버 비용만 | 한국어 포함 14개 언어 · 발표에 화자 구분 없음 |
| Cohere Transcribe 2 Nano (오픈 웨이트) | 약 0.03달러(OpenRouter) | 같은 14개 언어 · 발표에 화자 구분 없음 |
| Fish Audio Transcribe 2 Pro | 12월 31일까지 0.06달러, 1월 1일부터 0.16달러 | 39개 언어(목록은 문서에 없음) · 화자 구분 포함 |

Fish Audio는 비교 대상으로 ElevenLabs Scribe 1시간 0.20달러, OpenAI 실시간 받아쓰기 약 1.02달러를 들었다(Fish Audio가 적은 12월 정가). 세 회사 모두 '1위'를 내세우지만 마이크로소프트는 다국어 시험(FLEURS), Cohere는 허깅페이스 Open ASR 리더보드의 오픈 웨이트 부문, Fish Audio는 철자로 불러 준 이메일 주소 정확도처럼 서로 다른 시험지를 들었다. 순위만으로는 셋을 견줄 수 없다.

{: .interpret }
1시간에 0.1달러면 1년 동안 매주 다섯 시간씩 회의를 받아써도 25달러 안팎이다. 이 정도 값이면 모델 사이 요금 차이보다, 이름 하나나 화자 하나가 틀린 회의록을 사람이 다시 듣고 고치는 시간이 훨씬 비싸다. 그래서 고르는 기준이 요금표에서 결과물의 품질과 처리 조건으로 넘어간다.

## 한국어를 받는다고 적은 곳은 둘이다

MAI-Transcribe-2.5는 마이크로소프트 문서의 언어 표에 한국어(ko)가 들어 있다. 기본값이 다국어 모드라 언어를 따로 정하지 않아도 알아서 가려내고, 한 녹음 안에서 언어가 바뀌는 경우(code switching)도 받는다. 한국어 회의에 영어 용어가 섞여도 따로 설정할 것이 없다는 뜻이다.

Cohere Transcribe 2는 학습한 14개 언어 가운데 한국어·일본어·중국어·베트남어가 들어 있다. 언어 자동 감지, 단어마다 시각 찍기, 말 그대로 적기(verbatim)와 '음·어'를 덜어 낸 깔끔한 적기(clean)를 고르는 기능이 기본으로 붙었다.

Fish Audio는 Transcribe 2 Pro가 39개 언어에서 이전 모델보다 오류율을 절반으로 줄였다고만 밝혔고, 그 39개가 어떤 언어인지는 발표문과 받아쓰기 문서에 나와 있지 않다(12월 10일 기준). 응답에 감지한 언어 코드(language_code)가 담겨 오니, 한국어 녹음 하나를 보내 ko로 돌아오는지와 결과 문장을 직접 보고 판단해야 한다.

## 누가 말했는지가 필요하면 MAI나 Fish, 녹음을 못 내보내면 Cohere

회의록은 "누가 무엇을 하기로 했나"가 핵심이라 화자 구분이 있어야 쓸모가 있다. MAI-Transcribe-2.5는 화자 구분(diarization)을 켜면 말한 사람별로 구간을 나눠 돌려준다. 다만 문서에는 화자 구분을 켜면 받을 수 있는 녹음 길이가 끈 때보다 짧다고 적혀 있어, 긴 회의는 나눠 보내야 할 수 있다.

Fish Audio Transcribe 2 Pro는 60분까지의 녹음에서 화자별 발언(speaker_turns)을 돌려주고, 화자 수를 알면 num_speakers로 미리 알려 줄 수 있다. 화자 구분과 용어 목록(keyterms)은 따로 돈을 받지 않는다.

Cohere 발표에는 화자 구분 기능이 나오지 않는다. 대신 가중치를 Apache 2.0으로 풀어서, 회사 GPU 서버에 직접 올리면 녹음이 밖으로 나가지 않는다. Cohere는 vLLM에서 높은 처리량을 낸다고 밝혔고, Superwhisper·Handy·Spokenly 같은 받아쓰기 앱에서도 고를 수 있다.

처리 위치는 MAI 쪽에서 따로 확인할 것이 있다. 12월 10일 문서 기준 MAI-Transcribe-2.5를 쓸 수 있는 Azure 지역은 centralindia, centralus, eastus, northeurope, southeastasia, swedencentral, westeurope, westus, westus2 아홉 곳이고 한국 지역은 없다. 기본 한도는 분당 요청 600건, 하루 녹음 100시간이다.

업계 용어가 많다면 MAI-Transcribe-2.5가 용어 목록을 1만 개까지 받는다는 점도 볼 만하다(이전 MAI-Transcribe-2는 200개). 목록은 힌트일 뿐 그대로 적힌다는 보장은 없다.

```mermaid
flowchart TD
  A[받아쓸 녹음] --> B{밖으로 보내도 되나?}
  B -- 안 된다 --> C[Cohere 직접 설치]
  B -- 된다 --> D{화자 구분 필요?}
  D -- 아니다 --> E[Cohere API]
  D -- 필요하다 --> F{한국어 녹음?}
  F -- 한국어 --> G[MAI 2.5]
  F -- 영어 위주 --> H[Fish와 MAI 비교]
```

## 내 회의 녹음 10분으로 고르는 순서

발표문의 순위는 회사가 고른 시험지 결과라, 내 녹음에서 어떤지는 직접 넣어 봐야 안다. 10분이면 고유명사와 화자 전환이 충분히 나온다.

1. 실제 회의에서 사람 이름·제품명·숫자·영어 용어가 섞인 10분을 잘라 WAV나 MP3로 저장한다
2. Cohere는 허깅페이스 Space에 올려 바로 보거나, 무료 체험 API 키(호출 수 제한)로 `language=auto`를 넣어 보낸다
3. MAI-Transcribe-2.5는 지원 지역에 Microsoft Foundry Speech 리소스를 만들고, Fast Transcription 요청에 `enhancedMode.enabled`를 true, `enhancedMode.model`을 "MAI-Transcribe-2.5"로, 화자 구분은 `diarization.enabled`를 true로 넣는다
4. Fish Audio는 `POST /v1/asr`에 `model: transcribe-2-pro` 헤더를 붙이고, 화자 수를 알면 `num_speakers`를 넣는다
5. 세 결과에서 틀린 이름·숫자 개수와 화자가 바뀐 지점이 맞는지만 세어, 적게 틀린 쪽을 고른다
{: .steps }

{: .warning }
허깅페이스 Space나 체험 키에 올리는 시험 녹음에는 고객 이름, 계좌·주민등록번호, 계약 금액이 나오는 구간을 넣지 않는다. 공개해도 되는 회의나 직접 읽어 녹음한 원고로 시험한다.

## 마무리

받아쓰기 값이 이만큼 내려오면 회의록 도구에서 따져 볼 곳은 모델보다 그 앞뒤다. 사람이 고친 이름과 용어를 다음 회의의 용어 목록에 다시 넣는 고리를 만들어 두면, 나중에 어느 모델로 바꿔도 고친 만큼의 정확도를 그대로 들고 갈 수 있다.

<details markdown="1">
<summary>출처 5곳</summary>

- Microsoft Foundry Blog, 「MAI-Transcribe-2.5: #1 on multilingual accuracy and speed, at $0.10 per hour of audio」(2026-12-03): [techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/mai-transcribe-2-5-1-on-multilingual-accuracy-and-speed-at-0-10-per-hour-of-audi/4578746)
- Microsoft Learn, 「MAI-Transcribe」(언어 표·지원 지역·매개변수·한도): [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/mai-transcribe)
- Cohere, 「Introducing Transcribe 2 — the new frontier for open-weight speech recognition」(2026-12-07): [cohere.com](https://cohere.com/blog/transcribe-2)
- Fish Audio, 「Fish Audio Transcribe Stream 2: The Speech-to-Text Model Built for Voice Agents」(2026-12-02): [fish.audio](https://fish.audio/blog/fish-audio-transcribe-2/)
- Fish Audio Docs, 「Speech to Text」: [docs.fish.audio](https://docs.fish.audio/features/speech-to-text)

</details>
