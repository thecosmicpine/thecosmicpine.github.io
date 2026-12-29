---
layout: post
title: "AWS 요금 폭탄 막는 법, Payment Threshold가 한도가 아닌 이유와 예산 알림·자동 차단 거는 순서"
date: 2026-12-29 11:50:00 +0900
categories: ["DevOps"]
tags: ["AWS", "클라우드비용", "AWSBudgets", "PaymentThreshold", "Bedrock"]
permalink: /posts/2026-12-29-aws-payment-threshold-budgets/
description: "AWS 결제 화면에 새로 생긴 Payment Threshold는 요금을 막아 주는 한도가 아니라 결제 카드를 확인하는 기준이다. 내 계정에서 확인하는 곳, 예산 알림이 늦는 시간, EC2와 Bedrock을 자동으로 막는 조건을 정리했다."
image: /assets/img/posts/2026-12-29-aws-payment-threshold-budgets.png
mermaid: true
---

테스트로 켜 둔 서버를 잊고 지내다가 월말 청구서를 보고 놀랄 때가 있다. 12월 17일 AWS가 결제 화면에 Payment Threshold(결제 임계값)라는 금액을 띄우기 시작했다. 이름만 보면 이 금액에서 요금이 멈출 것 같지만 실제로는 카드가 그만큼 결제할 수 있는지 확인하는 기준이다. 이 글을 읽으면 이 금액이 내 계정에 어떤 영향을 주는지 알고, 요금을 정말로 붙잡아 줄 알림과 차단을 골라 걸 수 있다.

{: .summary }
> - Payment Threshold에 닿아도 **요금은 멈추지 않는다**. 카드 확인에 여러 번 실패하면 새 리소스 생성이 막힌다.
> - 일반 예산은 요금 자료를 하루 **최대 세 번**만 갱신한다. 간격이 보통 **8~12시간**이라 알림이 늦다.
> - 자동으로 막으려면 **예산 작업(budget action)**을 따로 붙인다. 작업을 붙인 예산은 매달 **두 개까지 무료**다.

## Payment Threshold에 닿으면 카드부터 확인한다

한 달 사용액이 이 금액에 닿으면 AWS가 이메일을 보낸다. 며칠 안에 같은 금액을 카드에 잠깐 가승인으로 잡아 한도나 잔액이 충분한지 본다. 기준이 100달러라면 100달러가 잡혔다가 풀리는 식이다. 실제 청구는 아니고 월말 청구서도 그대로다.

확인이 끝나면 AWS는 가승인을 바로 취소하지만 은행이 돈을 풀어 주기까지 며칠 걸릴 수 있다. 체크카드를 걸어 뒀다면 그동안 쓸 수 있는 잔액이 줄어든다. 한 번 확인되면 그달에는 다시 확인하지 않는다. 예비 카드를 켜 뒀다면 그 카드도 확인 대상이다.

확인이 여러 번 실패하면 계정에 제한이 걸린다. 새 리소스를 띄우거나 사용량을 늘리거나 새 계정을 연결할 수 없다. 밀린 청구서가 있으면 그것부터 내고, 없으면 카드를 새로 등록하거나 정보를 고친다. 그러면 AWS가 다시 확인하고 통과하면 제한을 푼다.

## 내 계정에 보이는지 확인하는 곳

Billing and Cost Management 콘솔 왼쪽 메뉴에서 **Payments**를 열고 **Summary of balances**를 본다. 대상 계정이면 기준 금액과 이번 달 사용액, 마지막 갱신 시각이 나온다. 신청할 것은 없고 대상이면 자동으로 들어간다.

금액은 AWS가 정하고 바꿔 달라고 할 수도 없다. 월말에는 사용액 갱신이 멈추니 지금 보이는 숫자는 실제보다 적을 수 있다.

안 보인다면 아래처럼 대상이 아닌 계정일 수 있다.

- 계좌이체나 청구서로 내거나 3D 시큐어(3DS) 인증을 쓰는 카드로 낸다
- 조직의 멤버 계정처럼 다른 계정을 통해 청구되거나 리셀러를 거쳐 낸다
- AWS 프리 티어 프로그램에 들어 있다
- Enterprise Support를 쓴다

{: .interpret }
Bedrock에서 클로드 같은 외부 회사 모델을 쓴다면 여기 나오는 사용액만 보고 안심하기는 어렵다. 외부 모델 요금은 청구서에 AWS Marketplace 몫으로 잡히는데 Payment Threshold는 Marketplace 구매를 빼고 계산한다. 두 문서를 이어 보면 모델 호출 비용이 여기에 안 잡힐 가능성이 크다.

## 알림마다 늦는 시간이 다르다

Payment Threshold는 금액을 고를 수 없으니 내가 정한 선에서 울리는 알림은 따로 만든다. 어떤 도구를 쓰느냐에 따라 소식이 오는 속도가 꽤 다르다.

| 도구 | 언제 알려 주나 | 이럴 때 쓴다 |
|---|---|---|
| AWS Budgets 비용 예산 | 하루 최대 세 번 갱신, 간격은 보통 8~12시간 | 월 전체 요금에 선을 그을 때 |
| AI 비용 예산 | 사용 후 몇 분 안에 반영 | Bedrock·Kiro·AWS Quick |
| Cost Anomaly Detection | 사용 후 최대 24시간 | 평소와 다르게 튄 요금을 찾을 때 |

AI 비용 예산은 12월 1일에 나왔다. **Create budget** → **Customize (advanced)** → **AI cost budget** 순서로 만든다. Bedrock에서는 토큰으로 매기는 추론 요금만 잡고 프로비저닝된 처리량, 가드레일, 파인튜닝 작업 요금은 빠진다.

집계는 몇 분이면 되지만 이메일은 한국 시간 저녁 6시에 하루치를 모아서 온다. 바로 받으려면 예산에 Amazon SNS 주제를 연결한다. 주제 정책에서 AWS Budgets가 게시할 수 있게 허용하고 구독 확인 메일도 승인해야 알림이 온다.

일반 예산은 알림 기준을 여러 개 두는 편이 낫다. 100% 하나만 걸어 두면 이미 다 쓴 뒤에 안다. 월 예산의 실제 사용액 알림은 기준마다 한 달에 한 번만 울린다.

예상 사용액 알림은 사용 기록이 5주쯤 쌓여야 움직인다. 새 계정이라면 실제 사용액 50%와 80%부터 건다.

1. Billing and Cost Management 콘솔에서 **Budgets** → **Create budget**을 누른다
2. **Use a template (simplified)**에서 고른다. 무료 범위를 넘었을 때 알림을 받으려면 **Zero spend budget**, 월 금액을 정하려면 **Monthly cost budget**이다
3. 금액과 이메일을 넣고 **Create budget**을 누른다
4. 월 예산을 만들었다면 편집 화면의 알림 단계에서 **Add an alert threshold**를 눌러 50과 80을 넣고 **% of budgeted amount**와 **Actual**을 고른다
{: .steps }

## 자동으로 막으려면 예산 작업을 붙인다

알림은 사람이 보고 움직여야 소용이 있다. 자는 동안 늘어나는 요금을 줄이려면 예산이 기준에 닿았을 때 실행할 작업을 붙인다. IAM 정책 적용, 조직의 서비스 제어 정책(SCP) 적용(관리 계정만), 같은 계정의 EC2·RDS 인스턴스를 지정하는 작업 중에서 고른다.

예산 편집의 알림 단계 다음 화면에서 **Add Action**을 누르고 AWS Budgets가 쓸 IAM 역할을 고른다. 역할에 권한이 없으면 작업이 실행되지 않는다. 자동으로 돌릴지, 승인한 뒤에 돌릴지도 여기서 정한다.

예산 작업에도 빈틈이 있다. Auto Scaling 그룹에 든 EC2는 멈춰도 그룹이 다시 켜거나 새로 띄운다. 이때는 그룹의 시작 구성이 쓰는 역할에서 권한을 빼는 작업을 하나 더 붙여야 한다. 작업을 붙인 예산은 매달 두 개까지 무료고 세 번째부터 하나에 하루 0.10달러다.

Bedrock은 AI 비용 예산에서 **Block Bedrock requests**를 켜고 SCP 사용을 허용하면 예산을 다 썼을 때 새 요청이 막힌다. 다만 조건이 꽤 빡빡하다.

- AWS Organizations의 **관리 계정**에서 만들어야 한다. 단독 계정이나 멤버 계정에서는 차단을 켤 수 없다
- 조직의 모든 기능과 SCP가 켜져 있어야 한다
- 대상은 Bedrock 하나, 모델은 **All models**로 둔다. 특정 모델만 막는 설정은 안 된다
- 계정을 따로 고르지 않으면 관리 계정을 뺀 **조직 전체**에서 Bedrock이 막힌다. 운영 계정까지 멈추면 안 된다면 막을 계정만 고른다(최대 100개)
- 이미 돌고 있는 배치 작업은 계속 돈다
- 관리 계정에서 부른 요청은 막히지 않는다. 그 요금은 예산에 그대로 잡힌다

막힌 뒤에는 예산 기간이 새로 시작되거나 금액을 지금 사용액보다 높이면 다시 열린다. [서울 리전 Bedrock에서 클로드를 쓰고 있다면](/posts/2026-12-21-bedrock-claude-opus-5-5-seoul-in-region/) 모델을 부르는 계정을 관리 계정과 나눠 둬야 차단이 제대로 듣는다.

```mermaid
flowchart TD
  A{주로 쓰는 것은?} -- Bedrock --> B{조직 관리 계정?}
  B -- 예 --> C[AI 예산 + 차단]
  B -- 아니오 --> D[AI 예산 + SNS]
  A -- EC2·RDS --> E[월 예산 + 작업]
```

{: .warning }
EC2·RDS에 거는 일반 예산 작업도 갱신된 요금 자료를 보고 움직인다. 자료가 들어오기 전에 쓴 요금은 막지 못한다. 예산은 감당할 수 있는 최대 금액보다 낮게 잡는다.

## 오늘 해 둘 것

{: .tip }
> - [ ] Payments 화면에서 Payment Threshold가 보이는지 확인
> - [ ] 보인다면 결제 카드의 한도나 잔액이 그 금액보다 넉넉한지 확인
> - [ ] 월 예산을 만들고 실제 사용액 50%·80%·100%에 알림 걸기
> - [ ] Bedrock을 쓴다면 AI 비용 예산에 SNS까지 연결

알림을 다 걸었다면 메일을 받는 사람이 누구인지도 한 번 본다. 퇴사한 동료나 안 보는 공용 메일함으로 가는 알림은 없는 것과 같다.

<details markdown="1">
<summary>출처 11곳</summary>

- AWS, 「AWS announces Payment Threshold」(2026-12-17): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-payment-threshold/)
- AWS Billing, 「Payment Threshold」: [docs.aws.amazon.com](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/payment-threshold.html)
- AWS Cost Management, 「Managing your costs with AWS Budgets」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- AWS Cost Management, 「Best practices for AWS Budgets」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)
- AWS Cost Management, 「Using a budget template」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/budget-templates.html)
- AWS Cost Management, 「Configuring a budget action」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-configure.html)
- AWS Cost Management, 「Creating an AI cost budget」·「Blocking Amazon Bedrock usage」: [예산 만들기](https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html), [차단](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)
- AWS Cost Management, 「Detecting unusual spend with AWS Cost Anomaly Detection」: [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- AWS Cost Management, 「Document history」(AI 비용 예산 2026-12-01): [docs.aws.amazon.com](https://docs.aws.amazon.com/cost-management/latest/userguide/doc-history.html)
- AWS, 「AWS Budgets Pricing」: [aws.amazon.com](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)

</details>
