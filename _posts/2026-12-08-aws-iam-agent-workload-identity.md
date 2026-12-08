---
layout: post
title: "AWS IAM 에이전트 신원 쓰는 법, 같은 역할을 쓰는 AI 에이전트를 따로 허용하고 CloudTrail에서 구분하기"
date: 2026-12-08 11:50:00 +0900
categories: ["DevOps"]
tags: ["AWS", "IAM", "AI에이전트", "EKS", "클라우드보안"]
permalink: /posts/2026-12-08-aws-iam-agent-workload-identity/
description: "AWS가 12월 1일 프리뷰로 낸 IAM 에이전트·워크로드 신원으로, 역할 하나를 같이 쓰는 AI 에이전트를 S3 정책에서 따로 허용하고 CloudTrail에서 가려내는 순서와 주의점."
image: /assets/img/posts/2026-12-08-aws-iam-agent-workload-identity.png
mermaid: true
---

쿠버네티스 클러스터에서 AI 에이전트 세 개가 IAM 역할 하나를 같이 쓰고 있다면, S3 버킷을 어느 에이전트가 읽었는지 역할 이름만으로는 가려낼 수 없다. 역할은 무엇을 할 수 있는지만 정할 뿐, 누가 그 역할을 썼는지는 말해 주지 않기 때문이다. AWS가 12월 1일 re:Invent에서 프리뷰로 낸 'IAM for agents'의 에이전트·워크로드 신원이 이 빈자리를 채운다. 이 글을 읽으면 역할은 그대로 둔 채 에이전트마다 이름을 붙이고, 그 이름으로 버킷 접근을 나누고, CloudTrail에서 찾는 순서를 따라 할 수 있다.

{: .summary }
> - IAM 역할은 **무엇을 할 수 있나**, 새 에이전트 신원은 **누가 했나**를 맡는다. 역할의 신뢰 정책은 바꾸지 않는다.
> - EKS에서는 Pod Identity Agent **v1.5.0-eksbuild.3 이상**에서 Pod Identity 연결에 템플릿을 켜고 **파드를 재시작**하면 된다.
> - 프리뷰 동안 신원 발급은 **추가 요금이 없다**. X.509 인증서용 Private CA를 붙이면 그 요금만 따로 나온다.

## 역할은 권한을 정하고, 신원은 누가 썼는지를 정한다

여러 워크로드가 역할 하나를 같이 쓸 수 있고, 한 워크로드가 역할 여러 개를 쓸 수도 있다. 새 신원은 이 역할을 대신하지 않는다. AWS STS가 역할 세션에 "이 세션을 쓰는 것은 어느 에이전트인가"를 덧붙이는 방식이고, 비밀번호나 API 키 없이 내가 정한 이름 공간 안의 이름 하나가 생긴다.

이름은 SPIFFE 표준 형식이다. EKS 파드라면 `spiffe://111122223333.aws.internal/us-east-1/eks/prod-cluster-1/ns/payments/sa/checkout-sa`처럼 클러스터·네임스페이스·서비스 계정이 이름에 들어간다. 이름을 붙이는 단위는 서비스 계정, AgentCore 런타임, 런타임 세션 하나 가운데서 고른다.

| 층 | 정하는 것 | 확인하는 곳 |
|---|---|---|
| IAM 역할 | 할 수 있는 일 | 역할 정책 |
| 에이전트·워크로드 신원 | 그 역할을 쓴 에이전트 | 조건 키 `aws:OriginIdentity/*`, CloudTrail |
| Greenlight(프리뷰) | 행동마다 지킬 규칙 | 에이전트 밖 정책 검사 |

## 신원은 에이전트가 아니라 실행 플랫폼이 증명한다

AWS는 워크로드를 돌리는 서비스가 그 워크로드의 위치·버전·인스턴스를 확인해 준 뒤에만 신원을 내준다. 이 확인을 attestation이라 부른다. EKS는 클러스터 이름·ARN, 네임스페이스, 서비스 계정, 파드 이름·UID, 노드 이름을 보고하고, AgentCore 런타임은 런타임 이름·ID·버전·세션 ID를, AgentCore Gateway는 게이트웨이 이름·ID를 보고한다. 애플리케이션 코드가 스스로 신원을 주장하는 단계는 없다.

신원이 붙은 워크로드가 받는 자격 증명은 세 가지이고, 모두 수명이 짧으며 자동으로 갱신된다. AWS 호출에는 역할 세션, 자체 API나 외부 서비스에는 JWT-SVID, 서비스 사이 mTLS에는 X.509-SVID를 쓴다. 자격 증명은 갱신 때마다 바뀌어도 이름은 그대로라서, 정책은 자격 증명이 아니라 이름을 기준으로 쓴다.

{: .interpret }
신원이 실행 플랫폼이 본 사실로 정해지므로, 에이전트가 프롬프트에 속거나 코드가 바뀌어도 다른 에이전트의 이름을 빌려 쓰기는 어렵다. 다만 자기 이름으로 허용된 일은 그대로 할 수 있으니, 할 수 있는 범위는 여전히 역할과 리소스 정책으로 좁혀야 한다.

## EKS 파드에 신원 붙이는 순서

준비물은 EKS Pod Identity를 쓰는 워크로드와 Pod Identity Agent 애드온 v1.5.0-eksbuild.3 이상이다. EKS Auto Mode는 이 에이전트를 포함하지만, 노드 AMI가 2026년 11월 18일 이후에 나온 것이어야 한다. AWS 안내서 기준으로 아래 순서는 30분쯤 걸린다.

1. IAM 콘솔 왼쪽 메뉴 **Agent and workload identity** > **Create a provider**. 범위(Scope)는 This account, Templates에서 Customize templates를 눌러 Amazon EKS 카드를 Add 한다
2. 워크로드 역할의 신뢰 정책에 `pods.eks.amazonaws.com`의 `sts:AssumeRole`·`sts:TagSession`을 허용한 문장이 그대로 있는지 본다. 지우면 그 역할을 쓰는 파드가 자격 증명을 못 받는다
3. EKS 콘솔 > 클러스터 > **Access** 탭 > Pod Identity associations에서 해당 연결을 Edit, **Enable IAM for agents and workloads**를 켜고 Provider·Template을 고른 뒤 저장한다
4. 워크로드 파드를 재시작해 새 자격 증명을 받게 한다
{: .steps }

조직 관리 계정이나 위임 관리자 계정에서는 1번 버튼이 **Create a provider for your organization**으로 보인다. 신원을 켜지 않은 연결은 지금처럼 역할만 맡으므로, 워크로드 하나씩 옮겨 가도 된다. 3번을 CLI로 할 때는 템플릿과 제공자 ARN을 함께 넣어야 하고, 하나만 넣으면 EKS가 거부한다.

```bash
aws eks update-pod-identity-association \
  --cluster-name prod-cluster-1 \
  --association-id <association-id> \
  --workload-identity-config '{
    "enabled": true,
    "templateArn": "arn:aws:iam::111122223333:workload-identity-template/eks-prod-1",
    "providerArn": "arn:aws:iam::111122223333:workload-identity-provider/payments-prod"
  }'
```

## 버킷 정책에 에이전트 이름 넣기

신원을 켠 뒤에는 리소스 정책에서 역할 대신 에이전트 이름으로 허용한다. 조건 키는 `aws:OriginIdentity/Subject`(에이전트 이름)와 `aws:OriginIdentity/Issuer`(제공자 ARN) 두 개다. 이름은 제공자 안에서만 유일하므로 두 키를 늘 함께 건다.

```json
{
  "Sid": "AllowCheckoutWorkload",
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalAccount": "111122223333",
      "aws:OriginIdentity/Subject": "spiffe://111122223333.aws.internal/us-east-1/eks/prod-cluster-1/ns/payments/sa/checkout-sa",
      "aws:OriginIdentity/Issuer": "arn:aws:iam::111122223333:workload-identity-provider/payments-prod"
    }
  }
}
```

`aws:PrincipalAccount`는 빼면 안 된다. `"Principal": "*"`인 정책에 이런 조건이 없으면 S3 퍼블릭 액세스 차단이 공개 정책으로 보고 거부한다. AWS 안내서의 예시는 여기에 Deny 문장 두 개를 더해, 같은 역할을 쓰는 다른 서비스 계정(`reports-sa`)이나 신원을 켜지 않은 파드는 AccessDenied를 받게 만든다.

에이전트를 배포하기 전에 미리 허용해 둘 수도 있다. 클러스터·네임스페이스·서비스 계정처럼 실행 전에 아는 값으로 이름이 정해질 때 가능하다. 세션 ID처럼 실행할 때 정해지는 값으로 이름이 끝나면 그 앞부분까지만 쓰고 끝에 와일드카드를 붙인다.

{: .warning }
안내서의 Deny 문장은 관리자를 포함한 다른 모든 주체의 `s3:GetObject`를 막는다. 운영 버킷에 그대로 붙이지 말고 시험 버킷에서 먼저 확인한다. 버킷 정책 자체는 나중에도 고치거나 지울 수 있다.

## CloudTrail에서 어느 에이전트였는지 찾기

CloudTrail 콘솔 Event history에서 이벤트 이름을 AssumeRole로 거르고, 해당 역할의 최근 이벤트를 연다. `userIdentity.onBehalfOf` 안에 subject(에이전트 이름)와 issuer(제공자 ARN)가 찍혀 있으면 신원이 붙은 것이다. 여러 에이전트가 역할 하나를 같이 써도, 이 세션으로 한 호출은 그 에이전트 몫으로 따라갈 수 있다.

S3 객체 읽기(GetObject)는 데이터 이벤트라 Event history에는 나오지 않는다. S3 데이터 이벤트를 남기는 trail이나 이벤트 데이터 스토어가 있어야 보인다. 에이전트가 JWT를 받은 기록은 `sts.amazonaws.com`의 GetWebIdentityToken으로, X.509 인증서는 GetCertificate로 남는다.

## 같이 나온 Credential Broker와 Greenlight는 어디에 쓰나

에이전트가 AWS 밖 시스템도 부른다면 IAM Credential Broker(11월 29일 퍼블릭 프리뷰)가 짝이다. Snowflake·Databricks·Salesforce나 Azure·GCP 서비스용 토큰을 Okta·Microsoft Entra ID·Auth0 같은 기존 신원 제공자를 거쳐 받아 오고, 코드에는 수명이 짧은 액세스 토큰만 건넨다. 사용자를 대신해 움직일 때는 그 사용자의 권한만 쓴다. 프리뷰 동안은 모든 상용 리전에서 추가 비용 없이 쓸 수 있다.

Greenlight(프리뷰)는 "무엇을 해도 되나"를 한 단계 더 좁힌다. 회사 정책과 절차를 결정적인 규칙으로 바꾸고, 규칙 사이의 빈틈과 충돌을 자동 추론으로 찾고, 승인한 규칙을 에이전트 밖에서 행동마다 실행 전에 검사한다. Kiro의 power, Claude Code·Codex의 플러그인으로 쓰고, 정책은 AgentCore Gateway와 Strands Box에 배포된다. 쓸 수 있는 리전은 미국 3곳, 유럽 3곳, 시드니이고 서울은 아직 없다.

```mermaid
flowchart TD
  A{역할 하나를 공유?} -- 아니다 --> B[지금 역할 유지]
  A -- 그렇다 --> C[에이전트 신원 켜기]
  C --> D[리소스 정책에 이름]
  D --> E{AWS 밖도 호출?}
  E -- 그렇다 --> F[JWT·브로커 추가]
  E -- 아니다 --> G{행동마다 규칙?}
  F --> G
  G -- 그렇다 --> H[Greenlight]
```

EKS에서는 서비스 계정 이름이 곧 에이전트 이름의 끝부분이 된다. 신원을 켜기 전에 에이전트마다 서비스 계정을 따로 두고 하는 일이 드러나게 이름을 지어 두면, 버킷 정책과 CloudTrail 기록을 사람이 바로 읽을 수 있다.

<details markdown="1">
<summary>출처 7곳</summary>

- AWS News Blog, 「AWS builds for more ambitious agents」(2026-12-01): [aws.amazon.com](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
- AWS What's New, 「AWS IAM announces support for agent and workload identity (preview)」(2026-12-01): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/)
- AWS What's New, 「Amazon EKS announces support for agent and workload identity (Preview)」(2026-12-01): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/)
- AWS What's New, 「AWS announces the public preview of AWS IAM Credential Broker」(2026-11-29): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/)
- AWS What's New, 「AWS Greenlight (Preview)」(2026-12-01): [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview)
- AWS IAM 사용 설명서, 「Agent and workload identity (Preview)」: [docs.aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html)
- AWS IAM 사용 설명서, 「Getting started with agent and workload identity」: [docs.aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-getting-started.html)

</details>
