---
layout: post
title: "OpenAI 파인튜닝 종료 뒤 할 일, 파인튜닝한 gpt-4.1·gpt-4o 모델이 1월 14일 멈추기 전에 옮기는 법"
date: 2026-12-15 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["OpenAI", "파인튜닝", "OpenAIAPI", "모델종료", "프롬프트"]
permalink: /posts/2026-12-15-openai-fine-tuning-shutdown-migrate/
description: "OpenAI가 12월 15일 셀프 서비스 파인튜닝을 닫았다. 이미 만든 모델이 언제 멈추는지 확인하는 법, 지금 남겨 둘 기록, 대체 모델과 프롬프트로 옮기는 순서를 알 수 있다."
image: /assets/img/posts/2026-12-15-openai-fine-tuning-shutdown-migrate.png
mermaid: true
---

문의 메일을 분류하거나 답을 정해진 틀로 뽑으려고 OpenAI 모델을 파인튜닝(fine-tuning)해 둔 팀이라면 이번 주에 챙길 일이 생겼다. 12월 15일 OpenAI가 셀프 서비스 파인튜닝 API와 대시보드의 Fine-tuning 탭을 닫아 새 학습도 지난 기록 조회도 안 된다. 이미 만든 모델은 계속 돌아가지만 바탕 모델이 gpt-4.1·gpt-4o 계열이면 2027년 1월 14일에 멈춘다. 이 글을 읽으면 내 파인튜닝 모델이 멈추는 날을 확인하고 그 전에 남길 기록과 옮길 순서를 정할 수 있다.

{: .summary }
> - 12월 15일부터 **새 파인튜닝 작업**을 만들 수 없고 지난 작업의 상태·이벤트·체크포인트 조회도 API와 대시보드에서 닫힌다.
> - 이미 만든 모델은 **기본 모델이 멈추는 날**까지 Chat Completions·Responses API에서 그대로 부른다. 파인튜닝을 받던 gpt-4.1·gpt-4.1-mini·gpt-4o 계열은 모두 **2027년 1월 14일**에 멈춘다.
> - 남은 한 달은 **지금 출력을 기준선으로 저장 → 평가 세트 만들기 → 대체 모델과 프롬프트로 비교** 순서로 쓴다.

## 12월 15일에 닫힌 건 학습과 기록 조회다

OpenAI는 올해 파인튜닝을 세 단계로 줄였다. 5월 7일에는 파인튜닝을 한 번도 돌린 적 없는 조직이 막혔고 7월 2일에는 최근 60일 동안 파인튜닝 모델을 한 번도 부르지 않은 조직이 막혔다. 마지막 단계는 원래 2027년 1월 6일이었는데 12월 15일로 3주 남짓 당겨졌다. 이날 함께 닫힌 `/v1/fine_tuning` 아래 엔드포인트는 이렇다.

| 닫힌 엔드포인트 | 이제 못 하는 일 |
|---|---|
| `/jobs`와 그 아래 경로 | 작업 만들기, 지난 작업·이벤트·체크포인트 조회 |
| `/checkpoints/{fine_tuned_model_checkpoint}/permissions` | 프로젝트 사이 체크포인트 권한 조회·부여·회수(이미 준 권한은 유지) |
| `/alpha/graders/run`, `/alpha/graders/validate` | 파인튜닝용 채점기(grader) 실행·검증 |
| `/model_limits` | 학습 한도 조회 |

모델을 부르는 일은 닫히지 않았다. `ft:`로 시작하는 파인튜닝 모델 ID는 Chat Completions와 Responses API에서 전처럼 쓴다. 내 프로젝트가 쓸 수 있는 파인튜닝 모델은 모델 목록(`GET /v1/models`)에 그대로 남는다.

{: .note }
종료 안내에는 날짜만 있고 몇 시에, 어느 시간대 기준으로 닫는지는 없다. 이 글을 읽는 지금 작업 목록 API가 아직 응답한다면 아래 기록부터 받아 둔다.

## 파인튜닝 모델은 기본 모델과 같은 날 멈춘다

파인튜닝 모델에는 따로 종료일이 없다. 바탕이 된 기본 모델이 멈추는 날 같이 멈춘다. 모델 ID가 `ft:gpt-4.1-mini-2025-04-14:<조직>::<영문숫자>` 꼴이면 `ft:` 바로 뒤 칸이 기본 모델이다.

최근까지 파인튜닝을 받던 기본 모델은 지도 학습(SFT)과 선호 학습(DPO)이 gpt-4.1·gpt-4.1-mini, 이미지 파인튜닝이 gpt-4o-2024-08-06이었다. 이 셋은 종료일이 같다.

| 기본 모델 | 멈추는 날 | 목록에 적힌 대체 모델 |
|---|---|---|
| gpt-4.1-2025-04-14, gpt-4.1-mini-2025-04-14 | 2027-01-14 | gpt-6-luna |
| gpt-4o-2024-08-06, gpt-4o-mini-2024-07-18 | 2027-01-14 | gpt-6-luna |
| gpt-4.1-nano-2025-04-14 | 2026-10-23(이미 멈춤) | - |

내 모델이 어디에 걸리는지는 두 번 호출하면 나온다. 기본 모델 조회 결과의 `shutdown_date`가 null이면 아직 종료 발표가 없다는 뜻이다.

```bash
# 내 프로젝트의 파인튜닝 모델 ID만 뽑기
curl -s https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  | jq -r '.data[].id | select(startswith("ft:"))'

# 기본 모델 종료일 보기
curl -s https://api.openai.com/v1/models/gpt-4.1-mini-2025-04-14 \
  -H "Authorization: Bearer $OPENAI_API_KEY" | jq .shutdown_date
```

OpenAI는 이 확인을 CI에 넣어 지금 모델과 옮겨 갈 모델의 종료일을 함께 보라고 권한다. 1월 14일 뒤에도 같은 모델이 꼭 필요하다면 영업팀에 전용 용량(dedicated capacity)을 문의할 수 있다. 다만 문서는 경우에 따라 된다고만 적었다.

## 기록은 닫히기 전에, 파일은 닫힌 뒤에도

작업 기록이 사라지면 어느 학습 파일로 어느 모델을 만들었는지 잇는 정보도 같이 사라진다. 작업 목록 API가 아직 응답하면 작업마다 한 줄씩 남긴다.

1. 작업 목록(`GET /v1/fine_tuning/jobs`)을 받는다. `has_more`가 true면 마지막 작업의 `id`를 `after`에 넣고 다음 쪽을 받는다
2. 작업마다 `id`, `model`, `fine_tuned_model`, `training_file`, `validation_file`, `result_files` 배열 전체를 한 줄로 저장한다. `fine_tuned_model`과 `validation_file`은 비어 있을(null) 수 있다
3. 체크포인트 모델을 쓰고 있었다면 작업별 체크포인트 목록에서 `fine_tuned_model_checkpoint`를 받아 작업 `id` 옆에 적는다
4. 학습·검증·결과 파일은 파일 ID로 내려받는다. 회사 규칙상 보관해도 되는 파일만 챙긴다
{: .steps }

{: .interpret }
작업 기록을 못 받았어도 손쓸 곳이 하나 남는다. 이번 종료 목록에 파일 API는 없으니 올려 둔 학습용 JSONL은 파일 목록(`GET /v1/files?purpose=fine-tune`)에서 다시 찾을 수 있을 것이다. 다만 어느 파일이 어느 모델을 만들었는지는 파일 이름과 올린 날짜로 맞춰 봐야 한다.

## 파인튜닝 대신 평가와 프롬프트로 옮기는 순서

OpenAI의 모델 최적화 안내도 이제 파인튜닝보다 평가와 프롬프트 얘기를 먼저 한다. 실제 업무에서 들어오는 입력을 모아 어떤 답이 좋은 답인지부터 정한 다음 프롬프트로 한 번 돌려 기준을 잡는다. 그 뒤로는 지시문과 예시를 고쳐 가며 처음에 따로 빼 둔 입력으로 나아졌는지 본다. 평가 도구로는 Promptfoo를 권하는데 11월 30일 OpenAI Evals API와 대시보드가 닫힐 때 대체로 안내된 도구다.

옮기기 전에 파인튜닝 모델이 아직 살아 있을 때 실제 입력에 대한 출력과 응답 시간, 토큰 사용량부터 저장해 둔다. 기존 모델이 멈추면 이 저장본이 새 모델과 견줄 기준이 된다. 새 모델이 좋아 보여도 다시 시키고 고친 횟수까지 셈에 넣어야 한다. 제대로 끝난 일 하나에 돈과 시간이 얼마 들었는지로 비교한다.

```mermaid
flowchart TD
  A[ft: 모델 있음] --> B{작업 기록 받았나}
  B -- 받음 --> D[출력 기준선 저장]
  B -- 못 받음 --> C[파일 목록에서 찾기]
  C --> D
  D --> E[대체 모델+프롬프트]
  E --> F{기준 통과?}
  F -- 통과 --> G[트래픽 전환]
  F -- 미달 --> H[예시 보강 후 재시험]
```

요금표를 보면 옮길 이유가 하나 더 있다. 대체 모델로 적힌 gpt-6-luna는 지금 쓰는 파인튜닝 모델보다 훨씬 싸다(100만 토큰당 Standard 요금, gpt-6 계열은 긴 문맥 요금이 따로 있다).

| 모델 | 입력 | 출력 |
|---|---|---|
| 파인튜닝한 gpt-4.1 | $3.00 | $12.00 |
| 파인튜닝한 gpt-4.1-mini | $0.80 | $3.20 |
| gpt-6.1-terra | $1.00 | $5.00 |
| gpt-6-luna | $0.10 | $0.50 |

{: .interpret }
파인튜닝은 예시를 학습에 넣어 두니 프롬프트가 짧아도 됐다. 프롬프트로 옮기면 그 예시를 요청마다 넣어야 해서 입력이 길어진다. 그래도 gpt-6-luna 입력 단가는 파인튜닝한 gpt-4.1-mini의 8분의 1이라 프롬프트가 8배 길어지기 전까지는 입력 비용이 덜 든다(계산값). 같은 품질이 나오는지는 위 평가 세트로만 판단할 수 있다.

Codex를 쓰고 있다면 `$openai-docs`로 OpenAI Docs 스킬을 불러 프로젝트를 권장 대체 모델로 옮겨 달라고 맡길 수 있다. 모델 ID가 평가 설정 깊숙이 들어가 있을 수도 있으니 전부 찾아 바꾼다.

파인튜닝 모델은 1월 14일에 기본 모델과 함께 사라지지만 그 모델이 잘하던 답을 모아 둔 평가 세트는 남는다. gpt-6-luna에도 언젠가 종료일이 붙으면 그때도 이 세트부터 돌리면 된다.

<details markdown="1">
<summary>출처 6곳</summary>

- OpenAI, 「Deprecations」(셀프 서비스 파인튜닝 종료 안내, 닫히는 엔드포인트, 단계별 일정, 예정된 모델 종료 표, 11월 30일 종료 항목, 이전 가이드): [developers.openai.com](https://developers.openai.com/api/docs/deprecations)
- OpenAI, 「Supervised fine-tuning」(종료 안내, gpt-4.1·gpt-4.1-nano 종료일, 파인튜닝 모델 ID 예): [developers.openai.com](https://developers.openai.com/api/docs/guides/supervised-fine-tuning)
- OpenAI, 「Model optimization」(평가·프롬프트 순서, Promptfoo, 파인튜닝 방법별 기본 모델과 이점): [developers.openai.com](https://developers.openai.com/api/docs/guides/fine-tuning)
- OpenAI, 「Pricing」(gpt-6 계열 Standard 요금, 파인튜닝 모델 요금): [developers.openai.com](https://developers.openai.com/api/docs/pricing)
- OpenAI API 레퍼런스, 「Retrieve model」(`shutdown_date` 칸): [developers.openai.com](https://developers.openai.com/api/reference/resources/models/methods/retrieve)
- OpenAI API 레퍼런스, 「List files」(`purpose` 거르기): [developers.openai.com](https://developers.openai.com/api/reference/resources/files/methods/list)

</details>
