---
layout: post
title: "AWS Bedrock 서울 리전에서 클로드 Opus 5.5 쓰는 법, 글로벌보다 10% 비싼 인-리전 고르는 기준과 클로드 코드 설정"
date: 2026-12-21 11:50:00 +0900
categories: ["Claude"]
tags: ["아마존베드락", "클로드", "서울리전", "클로드코드", "데이터레지던시"]
permalink: /posts/2026-12-21-bedrock-claude-opus-5-5-seoul-in-region/
description: "12월 18일부터 AWS Bedrock 서울 리전에서 클로드 Opus 5.5를 서울 안에서만 처리할 수 있다. 글로벌보다 10% 비싼 단가와 SDK 모델 ID, 클로드 코드가 서울 밖으로 나가지 않게 묶는 설정을 담았다."
image: /assets/img/posts/2026-12-21-bedrock-claude-opus-5-5-seoul-in-region.png
mermaid: true
---

사내에서 클로드를 붙여 보자는 말이 나오면 금융·의료·공공 쪽 개발팀은 늘 같은 질문에서 멈춘다. 요청이 한국 밖 데이터센터에서 처리돼도 괜찮으냐는 질문이다. 12월 18일 AWS가 Bedrock 서울 리전(ap-northeast-2)에서 클로드 Opus 5.5를 서울 안에서만 처리하는 길을 열면서 이 질문에 답할 수 있게 됐다. 이 글을 읽으면 서울에서 쓸 모델 ID와 그 값, 그리고 클로드 코드가 모르는 사이 다른 나라 리전을 쓰지 않게 묶는 설정까지 정할 수 있다.

{: .summary }
> - 서울 리전에서 접두어 없는 **anthropic.claude-opus-5-5**로 부르면 처리가 서울 안에서 끝난다. Opus 5.5를 이렇게 부를 수 있는 리전은 서울과 런던 **두 곳**뿐이다(bedrock-runtime 기준).
> - 값은 글로벌보다 **10%** 비싸다. 100만 토큰당 입력 **$4.40**, 출력 **$22**이고 글로벌은 $4와 $20이다.
> - 클로드 코드는 기본값대로 두면 서울에서 **global** 프로필로 잡힐 수 있다. 서울 모델로 만든 **애플리케이션 추론 프로필 ARN**을 ANTHROPIC_MODEL에 넣어 묶는다.

## 서울에서 고를 수 있는 길은 인-리전과 글로벌 둘

Bedrock에서 클로드를 부르는 방식은 세 가지다. 한 리전 안에서만 처리하는 인-리전(In-Region), 미국·유럽·일본·호주처럼 정해진 지역 안에서 돌리는 지역 교차 추론(Geo), 세계 어느 AWS 리전으로든 보내는 글로벌 교차 추론(Global)이 있다. 그런데 Opus 5.5에는 서울이 들어가는 지역 프로필이 없다. 서울에서 실제로 고를 수 있는 건 인-리전과 글로벌 둘이다. 이번 발표 전에는 글로벌뿐이었다.

글로벌로 보낸 요청은 다른 나라 리전에서 처리될 수 있다. 데이터는 공용 인터넷을 거치지 않고 AWS 망 안에서 암호화된 채 오가고, 어디서 처리됐는지는 요청을 보낸 리전의 CloudTrail 기록 중 `additionalEventData.inferenceRegion`에 남는다. 보안 심사나 고객 계약이 처리 위치까지 국내로 못 박고 있다면 이 기록만으로는 모자라고 인-리전을 써야 한다.

## 서울 안에서 끝내는 값은 10% 더

서울 리전 단가는 인-리전이 모든 항목에서 꼭 10%씩 비싸다. 글로벌은 요청을 보낸 리전 기준으로 값을 매기니 서울에서 보내도 아래 글로벌 단가가 붙는다.

| 100만 토큰당 | 서울 인-리전 | 글로벌 |
|---|---|---|
| 모델 ID | `anthropic.claude-opus-5-5` | `global.anthropic.claude-opus-5-5` |
| 입력 | $4.40 | $4.00 |
| 출력 | $22.00 | $20.00 |
| 캐시 읽기 | $0.22 | $0.20 |
| 캐시 쓰기(5분) | $5.50 | $5.00 |
| 캐시 쓰기(1시간) | $8.80 | $8.00 |

한 달에 입력 1억 토큰, 출력 1,000만 토큰을 쓰는 서비스로 계산하면 글로벌은 600달러, 인-리전은 660달러다. 매달 60달러를 더 내면 "처리 위치 서울"이라는 한 줄을 얻는다. 그 한 줄이 심사나 계약에 필요한 서비스라면 싼 값이다. 사내 문서 요약처럼 그런 조건이 없는 일은 글로벌로 돌리는 편이 낫다. 글로벌은 요청을 여러 나라 리전에 나눠 보내고 인-리전은 서울 리전 하나만 쓴다는 점도 함께 따진다.

```mermaid
flowchart TD
  A[Opus 5.5 호출] --> B{국내 처리 의무?}
  B -- 있다 --> C[인-리전 ID]
  B -- 없다 --> D[global 프로필]
  C --> E{클로드 코드?}
  E -- 쓴다 --> F[프로필 ARN 고정]
  E -- 안 쓴다 --> G[SDK에 ID 지정]
```

## SDK에서는 리전과 모델 ID 두 곳만 맞춘다

코드에서는 리전을 ap-northeast-2로, 모델 ID를 접두어 없는 `anthropic.claude-opus-5-5`로 쓰면 된다. 클로드 SDK(Messages API)로 부를 때는 이렇게 된다.

```python
from anthropic import Anthropic
from aws_bedrock_token_generator import provide_token

token = provide_token(region="ap-northeast-2")
client = Anthropic(
    base_url="https://bedrock-runtime.ap-northeast-2.amazonaws.com/anthropic",
    api_key=token,
)
res = client.messages.create(
    model="anthropic.claude-opus-5-5",  # global. 을 붙이지 않는다
    max_tokens=1024,
    messages=[{"role": "user", "content": "장애 보고서 세 줄 요약"}],
)
```

boto3의 `converse`나 `invoke_model`도 `region_name`과 `modelId` 두 곳에 같은 값을 넣으면 된다. Anthropic API 모양을 그대로 받는 다른 주소(bedrock-mantle)는 서울 인-리전을 지원하지 않으니, 서울 안에서 끝내려면 위처럼 bedrock-runtime 주소 뒤에 `/anthropic`을 붙인 쪽을 쓴다.

{: .warning }
Bedrock 모델 카드의 예제 코드는 us-east-1과 `global.anthropic.claude-opus-5-5`로 적혀 있다. 그대로 복사해 리전만 서울로 바꾸면 요청은 서울에서 보내도 처리는 글로벌로 나간다.

## 클로드 코드는 기본값에 맡기면 서울 밖으로 나갈 수 있다

클로드 코드를 Bedrock에 붙여 쓰는 팀은 한 번 더 볼 곳이 있다. 클로드 코드는 리전 이름을 보고 기본 접두어를 고르는데, ap-로 시작하는 서울에서는 `apac.`을 먼저 찾는다. 그런데 Opus 5.5에는 `apac.` 프로필이 없다.

{: .interpret }
클로드 코드 문서의 순서대로 따라가면, 계정의 추론 프로필 목록을 볼 수 있을 때는 `apac.` 대신 맞는 다른 프로필을 찾으니 `global.anthropic.claude-opus-5-5`로 잡힐 수 있다. 목록을 못 보면 `apac.` ID를 그대로 붙여 400 오류가 난다. 어느 쪽으로 가도 서울 인-리전에는 닿지 않는다.

그래서 서울 모델을 가리키는 애플리케이션 추론 프로필(application inference profile)을 하나 만들고 그 ARN을 클로드 코드에 직접 넣는다. 클로드 코드는 사용자가 넣은 ARN을 고치지 않고 그대로 쓴다.

```bash
aws bedrock create-inference-profile \
  --region ap-northeast-2 \
  --inference-profile-name opus55-seoul \
  --model-source copyFrom=arn:aws:bedrock:ap-northeast-2::foundation-model/anthropic.claude-opus-5-5
```

돌려받은 ARN을 환경 변수에 넣는다.

```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=ap-northeast-2
export ANTHROPIC_MODEL='arn:aws:bedrock:ap-northeast-2:<계정ID>:application-inference-profile/<프로필ID>'
```

ANTHROPIC_MODEL을 정해 두면 세션 제목 짓기 같은 뒷일도 같은 모델이 맡는다. 정하지 않으면 뒷일은 Sonnet 4.5가 맡는데, 이것도 같은 접두어 규칙을 따른다. ARN 뒤에 어떤 모델이 있는지 알아내려고 클로드 코드가 `bedrock:GetInferenceProfile` 권한을 쓰니 IAM 정책에 넣어 둔다. 설정이 끝나면 클로드 코드 안에서 `/status`로 리전이 ap-northeast-2로 나오는지 본다. 프로필을 만들 때 `--tags`로 팀 이름을 달아 두면 비용을 팀별로 나눠 보기도 쉽다.

## 설정을 빠뜨려도 글로벌로 못 나가게 막기

사람이 환경 변수 하나를 빠뜨려도 서울 밖으로 나가지 않게 하려면 정책으로 막는다. 글로벌 요청은 권한을 따질 때 리전 값(`aws:RequestedRegion`)이 실제 리전 이름 대신 `unspecified`로 잡힌다. 그래서 us-east-1처럼 리전 이름을 하나씩 적어 거부하는 정책으로는 글로벌을 잡지 못하고, `unspecified`를 거부해야 글로벌만 골라 막힌다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyGlobalCrossRegionInference",
      "Effect": "Deny",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "*",
      "Condition": { "StringEquals": { "aws:RequestedRegion": "unspecified" } }
    }
  ]
}
```

이 정책을 서울 인-리전만 쓰기로 한 역할이나 조직 SCP에 붙인다. 서울 인-리전 호출은 리전 값이 ap-northeast-2라 이 조건에 걸리지 않는다. 허용 리전 목록 밖을 모두 거부하는 SCP를 이미 쓰고 있다면 목록에 `unspecified`가 없는 한 글로벌은 이미 막혀 있을 가능성이 크다.

Opus 5.5는 9월 22일에 나왔는데 서울 인-리전은 석 달 가까이 지난 12월 18일에야 열렸다. 다음 모델로 갈아탈 때도 서울 인-리전이 같은 날 열린다는 보장은 없으니, 모델 ID를 바꾸기 전에 그 모델 카드의 리전 표에서 서울 In-Region 칸부터 확인하는 순서를 팀 규칙에 넣어 둘 만하다.

<details markdown="1">
<summary>출처 6곳</summary>

- AWS, 「Amazon Bedrock adds Claude Opus 5.5 in-region support in South Korea (Seoul)」(2026-12-18): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-opus-5-5-seoul/)
- Amazon Bedrock 사용 설명서, 「Claude Opus 5.5」 모델 카드(모델 ID, 리전별 In-Region·Geo·Global 표, 예제 코드): [docs.aws.amazon.com](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-5.html)
- AWS Price List API, Amazon Bedrock Foundation Models 아시아 태평양(서울) 단가(2026-12-18 게시분): [pricing.us-east-1.amazonaws.com](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/ap-northeast-2/index.json)
- Amazon Bedrock 사용 설명서, 「Cross-Region inference」·「Global cross-Region inference」: [cross-region-inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html), [global-cross-region-inference](https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html)
- Claude Code 문서, 「Amazon Bedrock」(접두어 규칙, 기본 모델, ARN 고정): [code.claude.com](https://code.claude.com/docs/en/amazon-bedrock)
- AWS CLI 참조, 「create-inference-profile」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/bedrock/create-inference-profile.html)

</details>
