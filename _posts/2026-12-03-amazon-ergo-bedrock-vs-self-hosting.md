---
layout: post
title: "Amazon Ergo 쓰는 법, Bedrock으로 부를지 직접 돌릴지 고르는 기준과 코딩 에이전트 연결"
date: 2026-12-03 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["AmazonErgo", "Bedrock", "오픈웨이트", "AI코딩", "AWS"]
permalink: /posts/2026-12-03-amazon-ergo-bedrock-vs-self-hosting/
description: "아마존이 12월 1일 공개한 오픈 웨이트 코딩 모델 Ergo를 Bedrock으로 부를 때의 요금·서울 리전 조건, 직접 돌릴 때 드는 장비와 라이선스, Codex·OpenCode·Claude Code 연결법을 정리했다."
image: /assets/img/posts/2026-12-03-amazon-ergo-bedrock-vs-self-hosting.png
mermaid: true
---

아마존이 re:Invent 2026 기간인 12월 1일(미국 시간) 자체 개발한 오픈 웨이트 모델 Amazon Ergo를 내놨다. 코딩과 에이전트 작업에 맞춘 모델로, Amazon Bedrock에서 API로 부를 수도 있고 허깅페이스에서 가중치를 받아 우리 장비에 올릴 수도 있다. 팀에서 써 보려 하면 어느 길로 쓸지, 지금 쓰는 코딩 도구에 붙는지가 먼저 걸린다. 이 글을 읽으면 데이터 위치와 장비 조건으로 두 길 중 하나를 고르고, Codex CLI·OpenCode·Claude Code에서 Ergo를 부르는 설정까지 할 수 있다.

{: .summary }
> - Bedrock 요금은 100만 토큰당 입력 **1달러**, 출력 **3달러**(global 프로필). 서울 리전에서는 **global.amazon.ergo-1.0** 프로필로만 부를 수 있다.
> - 직접 돌리면 가장 작은 MXFP4 가중치만 **626GB**, vLLM 기본 구성은 **GB300 4장**이다. 라이선스는 무료이고 상업적 사용도 되지만, 모델 API 사업으로 연매출 **2천만 달러**를 넘기면 별도 계약이 필요하다.
> - Ergo는 추론을 끌 수 없다. 출력 한도를 **8,192 토큰 이상**으로 잡지 않으면 빈 답이 온다.

## Ergo는 코딩·에이전트용 오픈 웨이트 모델이다, 최상위 닫힌 모델보다는 한 단계 아래

Ergo는 전문가 혼합(MoE) 구조라, 토큰 하나를 처리할 때 전체 파라미터 중 일부만 쓴다. 한 번에 내는 출력은 최대 128K(131,072) 토큰이고, 이번 버전은 글만 다룬다. 이미지, 스크린숏, 도표는 읽지 못한다.

<div class="stat-row">
  <div class="stat"><b>1.1조</b><span>전체 파라미터(MoE)</span></div>
  <div class="stat"><b>550억</b><span>토큰마다 쓰는 파라미터</span></div>
  <div class="stat"><b>100만 토큰</b><span>입력 창</span></div>
</div>

성능 수치는 대부분 아마존이 직접 잰 값이다. 공개 벤치마크와 학습에서 뺀 아마존 내부 과제(AI SWE)에서 나온 숫자를 옮기면 다음과 같다.

| 측정(아마존 발표) | Ergo | 비교 |
|---|---|---|
| DeepSWE | 74.2% | 미국 오픈 웨이트 중 1위, 전체 오픈 웨이트 1위는 Kimi K3.1 Pro 77.9% |
| 내부 과제 AI SWE | 65.4점 | 오픈 웨이트 중 1위, Claude Opus 5.5 85.3점, GPT-6 Astra 80.8점 |
| 과제당 평균 | 14.3분, 1.41달러 | Kimi K3.1 Pro보다 50% 빠르고 약 10% 쌈 |

아마존도 모델 카드에 첫 시도 정확도는 가장 강한 닫힌 모델에 못 미친다고 적었고, 긴 에이전트 작업에서는 에이전트가 스스로 테스트하고 확인하게 하라고 권한다. 일반 지식과 과학 추론 점수도 상대적으로 낮을 수 있다고 밝혔다.

{: .interpret }
지금 쓰는 최상위 모델을 통째로 바꾸는 용도보다는, 테스트로 결과를 확인할 수 있는 반복 작업을 싸고 빠르게 넘기는 자리에 먼저 맞는 모델이다.

## Bedrock으로 부르면 설치는 없지만, 서울에서는 global 프로필뿐이다

Bedrock의 Ergo는 리전 안 추론(In-Region)을 지원하지 않는다. 미국 리전에서만 처리하는 us 프로필(`us.amazon.ergo-1.0`)과 전 세계 리전으로 요청을 보낼 수 있는 global 프로필(`global.amazon.ergo-1.0`) 두 가지뿐이고, 서울(ap-northeast-2)에서는 global만 된다. 기본 모델 ID `amazon.ergo-1.0`을 그대로 넣으면 400 오류가 나므로 호출에는 프로필 ID를 쓴다.

Bedrock은 Ergo의 프롬프트와 출력을 저장하지 않고 학습에도 쓰지 않는다(zero data retention). 다만 global 프로필은 거주지 제약이 없을 때 요청을 세계 어느 리전으로든 보내는 방식이다. 고객 데이터나 사내 코드를 국내에서만 처리해야 하는 팀이라면 이 조건부터 사내 규정과 맞춰 봐야 한다.

| 100만 토큰당 | global 프로필 | us 프로필 |
|---|---|---|
| 입력 | 1.00달러 | 1.10달러 |
| 출력 | 3.00달러 | 3.30달러 |
| 캐시 읽기 | 0.03달러 | 0.033달러 |
| 캐시 쓰기(30분 유지) | 1.25달러 | 1.375달러 |

Standard 말고 Flex·Batch 티어도 같은 요율이라, 일괄 처리로 돌려도 값은 그대로다. 출력 속도는 Trainium3 위에서 초당 400토큰이 넘고, Trainium3SR에서 도는 터보 모드(초당 2,200토큰)는 제한 미리보기 단계로 요금이 아직 나오지 않았다. 스트리밍, 프롬프트 캐시, 클라이언트 도구 호출, 구조화된 출력, Guardrails, 배치 추론은 되고 Knowledge Bases, 지능형 프롬프트 라우팅, 토큰 세기(Count tokens)는 지원하지 않는다.

## 가중치를 직접 돌리면 데이터는 밖으로 안 나가지만, GPU 노드 한 대가 필요하다

가중치는 허깅페이스 Amazon-FMR 조직에 세 가지 정밀도로 올라와 있다. 가장 가벼운 MXFP4(`Amazon-FMR/Ergo`)가 626GB, MXFP8이 1.17TB, BF16이 2.22TB다. 추론 서버는 vLLM과 SGLang이 첫날부터 지원하고, Hugging Face Transformers로 추론하거나 미세조정하려면 BF16 체크포인트를 쓴다.

vLLM 레시피의 기본 구성은 GB300 4장에 MXFP4 가중치를 텐서·전문가 병렬로 나눠 올리는 것이고, H200이나 B300이면 8장짜리 노드 한 대 구성이 따로 있다. 정식 vLLM 릴리스에 Ergo 지원이 들어가기 전까지는 전용 이미지 `vllm/vllm-openai:amazon-fmr-ergo`를 쓴다. 도구 호출과 추론 내용을 제대로 나누려면 `vllm serve`에 `--tool-call-parser ergo`와 `--reasoning-parser ergo`를 붙인다.

라이선스(Amazon Ergo Open-Weights License)는 무료다. 실행, 미세조정, 수정, 재배포, 상업 제품에 넣는 것까지 허용하고, 사본에 라이선스 문서를 함께 넣고 허용 사용 정책을 지키는 것이 조건이다.

따로 걸리는 경우는 두 가지다. 남에게 모델을 API로 제공하는 사업(Model as a Service)을 하면서 계열사 포함 12개월 매출이 2천만 달러를 넘으면 아마존과 별도 계약을 맺어야 하고, 학습 데이터를 거꾸로 복원하려는 사용은 금지다. 사내에서 쓰거나 우리 제품 기능 안에 넣는 것은 매출 조건에 걸리지 않는다.

{: .warning }
직접 호스팅하면 Bedrock의 데이터 보호와 Guardrails가 따라오지 않는다. 자체 호스팅하거나 미세조정한 배포의 안전 평가, 실행 중 데이터 보호, 런타임 통제는 운영하는 쪽 책임이라고 아마존이 분명히 적었다. 명령을 실행하는 에이전트로 쓸 거라면 파일 삭제나 자격 증명 노출을 막을 격리 환경부터 갖춘다.

## 우리 팀은 어느 쪽인가, 데이터 위치와 장비로 가른다

```mermaid
flowchart TD
  A[Ergo 써 보기] --> B{국내 처리 필수?}
  B -- 예 --> C{H200 8장급 장비?}
  C -- 있다 --> D[가중치 직접 운영]
  C -- 없다 --> E[다른 모델 검토]
  B -- 아니오 --> F{미국 처리만 허용?}
  F -- 예 --> G[us 프로필]
  F -- 아니오 --> H[global 프로필]
```

데이터를 국내에서만 처리해야 하는데 GPU 노드가 없다면 Ergo는 아직 맞는 선택이 아니다. 리전 안 추론이 되는 다른 모델을 찾는 편이 빠르다. 거주지 제약이 없다면 먼저 민감하지 않은 저장소로 global 프로필을 붙여 품질과 비용을 재 보고, 그다음에 범위를 넓히면 된다.

## 코딩 에이전트에 붙이기, Codex·OpenCode는 바로 붙고 Claude Code는 프록시를 거친다

세 도구 모두 Bedrock 준비는 같다.

1. 호출할 IAM 사용자나 역할에 `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream` 권한을 주고, 대상은 us·global 두 추론 프로필과 기본 모델 ARN으로 둔다.
2. Bedrock 콘솔의 API keys에서 Create long-term key로 장기 키를 만들어 `AWS_BEARER_TOKEN_BEDROCK` 환경 변수에 넣는다. `aws-bedrock-token-generator`로 단기 키를 만들어도 되지만, 만료되면 다시 받아야 한다.
3. 도구의 API 주소를 `https://bedrock-runtime.<리전>.amazonaws.com/openai/v1`로, 모델을 `global.amazon.ergo-1.0`으로 둔다. 서울 리전(ap-northeast-2)도 global 프로필을 부를 수 있는 리전이다.
4. 추론 강도는 low부터 max까지 중 하나로 정하고(none은 400 오류), 출력 한도는 8,192 토큰 이상으로 둔다. 추론에 한도 일부를 먼저 쓰기 때문이다.
{: .steps }

**Codex CLI**는 Responses API로 Bedrock에 바로 붙는다. `~/.codex/config.toml`에 아래 내용을 넣고, 셸 설정에 `AWS_REGION`을 base_url과 같은 리전으로 적는다. Codex는 AWS CLI 프로필의 리전을 읽지 않는다.

```toml
model = "global.amazon.ergo-1.0"
model_provider = "bedrock-runtime"
model_reasoning_effort = "medium"
web_search = "disabled"
model_context_window = 1048568

[model_providers.bedrock-runtime]
name = "Amazon Bedrock"
base_url = "https://bedrock-runtime.us-west-2.amazonaws.com/openai/v1"
env_key = "AWS_BEARER_TOKEN_BEDROCK"
wire_api = "responses"
```

`web_search = "disabled"`는 빼면 안 된다. Codex 내장 웹 검색 도구를 이 연결에서 쓸 수 없어 오류가 난다. 시작할 때 나오는 "Model metadata for `global.amazon.ergo-1.0` not found" 메시지는 무시해도 된다.

**OpenCode**는 Chat Completions API로 붙는다. `~/.config/opencode/opencode.json`의 provider에 `@ai-sdk/openai-compatible` 패키지로 Bedrock 주소와 키 환경 변수를 넣고, 모델 목록에 `global.amazon.ergo-1.0`을 추가한다. 이때 `limit.output`은 실제로 필요한 만큼만 둔다. 요청마다 출력 한도 전체를 계정 할당량에서 미리 잡기 때문에, 크게 잡을수록 429(할당량 초과)에 빨리 닿는다.

**Claude Code**는 Anthropic Messages API 형식으로 요청을 보내므로 로컬 LiteLLM 프록시를 가운데 둔다. 프록시 설정 파일에 모델 `openai/global.amazon.ergo-1.0`, Bedrock 주소, 키 환경 변수, 프록시용 `master_key`(아무 문자열)를 적고 `uv tool run --from 'litellm[proxy]' litellm --config <설정 파일> --host 127.0.0.1 --port 4000`으로 띄운다. 그다음 실행 스크립트에서 `ANTHROPIC_BASE_URL`을 프록시 주소로, `ANTHROPIC_AUTH_TOKEN`을 master_key와 같은 값으로 두고, `ANTHROPIC_MODEL`과 Opus·Sonnet·Haiku 기본 모델, 서브에이전트 모델을 모두 Ergo로 지정한 뒤 `CLAUDE_CODE_USE_BEDROCK`을 지우고 `claude`를 실행한다. `~/.claude/settings.json`의 env에 `CLAUDE_CODE_USE_BEDROCK`이나 `ANTHROPIC_MODEL`이 있으면 실행 스크립트 값을 덮어쓰니, 그때는 `--setting-sources project,local`로 사용자 설정을 건너뛴다.

AWS의 AI 개발 환경 Kiro에는 발표 당일 Ergo가 들어갔다.

{: .tip }
> 처음 연결이 안 될 때 볼 곳
> - [ ] 400 "with in-region isn't supported": 모델 ID를 `global.`이나 `us.` 프로필로 바꾼다
> - [ ] 403 AccessDeniedException: API 키에 연결된 IAM 사용자에게 위 권한이 있는지 본다
> - [ ] 빈 답(finish_reason "length"): 출력 한도를 8,192 토큰 이상으로 올린다
> - [ ] Claude Code 인증 오류: `ANTHROPIC_AUTH_TOKEN`과 프록시 `master_key`가 같은지 본다

Ergo의 값과 속도는 에이전트가 고치고, 테스트하고, 다시 고치는 반복을 여러 번 돌리기 좋게 만든다. 다만 그 반복은 에이전트가 몇 분 안에 스스로 돌려 볼 수 있는 테스트가 저장소에 있을 때만 의미가 있다. 그러니 Ergo를 붙이기 전에 우리 저장소의 테스트가 에이전트 혼자 실행하고 통과 여부를 판단할 수 있는 상태인지부터 확인해야 한다.

<details markdown="1">
<summary>출처 7곳</summary>

- Amazon Frontier Model Research, 「Introducing Amazon Ergo」(2026-12-01, 구조·벤치마크·요금·터보 모드·라이선스 요약): [aboutamazon.com](https://www.aboutamazon.com/amazon-ergo)
- AWS, 「Amazon Ergo-1.0 - Amazon Bedrock」(모델 카드: 요금표·리전·지원 기능·추론 프로필): [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- AWS, 「Use Amazon Ergo-1.0 with coding tools」(IAM 권한·API 키·OpenCode·Codex CLI·Claude Code 설정·문제 해결): [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html)
- Amazon-FMR, 「Ergo」 모델 카드(가중치 크기·정밀도·한계): [huggingface.co](https://huggingface.co/Amazon-FMR/Ergo)
- Amazon, 「Amazon Ergo Open-Weights License」: [huggingface.co](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)
- vLLM Recipes, 「Amazon-FMR/Ergo」(전용 이미지·GB300·H200·B300 구성·serve 옵션): [recipes.vllm.ai](https://recipes.vllm.ai/Amazon-FMR/Ergo)
- Amazon, 「AWS re:Invent 2026 News Briefing」(발표 묶음, Kiro 제공): [aboutamazon.com](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)

</details>
