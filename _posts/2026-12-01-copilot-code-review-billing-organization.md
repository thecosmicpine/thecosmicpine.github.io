---
layout: post
title: "GitHub Copilot 코드 리뷰 청구 바뀐 점, 12월 30일부터 조직이 낸다: 설정 확인하고 Member로 남기는 법"
date: 2026-12-01 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["깃허브코파일럿", "코드리뷰", "AI크레딧", "개발비용"]
permalink: /posts/2026-12-01-copilot-code-review-billing-organization/
description: "12월 30일부터 청구 방식을 고르지 않은 조직은 Copilot 코드 리뷰 비용을 조직이 낸다. 지금 설정이 기본값인지 보는 곳, Member와 Organization의 차이, 리뷰 강도별 예상 비용을 정리했다."
image: /assets/img/posts/2026-12-01-copilot-code-review-billing-organization.png
mermaid: true
---

팀 저장소에 Copilot 자동 리뷰를 걸어 두었다면 PR이 열릴 때마다 리뷰 비용이 어딘가로 청구된다. 관리자가 청구 방식을 한 번도 고르지 않은 조직이라면 지금은 그 비용이 PR 작성자의 Copilot 할당량에서 나가지만, 12월 30일부터는 저장소를 가진 조직이 낸다. 이 글을 읽으면 우리 조직이 바뀌는 대상인지 확인하고, Member와 Organization 중 무엇을 고를지와 고른 뒤 걸어 둘 상한까지 정할 수 있다.

{: .summary }
> - **2026년 12월 30일**부터 청구 방식을 저장하지 않은 조직은 Copilot 코드 리뷰를 **조직 청구**로 처리한다.
> - 지금처럼 멤버 할당량을 쓰려면 그 전에 조직(또는 엔터프라이즈) 설정에서 **Member**를 골라 저장한다.
> - 리뷰 한 번 평균 예상 비용은 Lite **0.25달러**, 기본값 Balanced **1.5달러**, Max **10달러**다.

## 12월 30일에 무엇이 바뀌나

대상은 Copilot Business나 Copilot Enterprise를 쓰는 조직과 엔터프라이즈이고, 바뀌는 것은 유료 Copilot 라이선스가 있는 멤버의 리뷰 비용을 누가 내느냐다. 지금은 청구 방식이 저장돼 있지 않으면 멤버의 Copilot 할당량을 쓴다. 12월 30일부터는 같은 상황에서 저장소를 가진 조직에 청구된다.

이미 Member나 Organization을 골라 저장한 조직은 그대로다. AI 크레딧 유료 사용이 꺼져 있거나, 청구가 잠겨 있거나, 청구할 고객 정보가 없는 계정은 자동으로 Member가 된다. 라이선스 없는 멤버에게 리뷰를 허용하는 설정은 따로 있고, 이번 변경과 상관없다.

{: .interpret }
Business·Enterprise는 AI 크레딧 유료 사용 정책이 처음부터 켜져 있다. 그래서 관리자가 이 설정을 따로 건드린 적이 없다면 대부분의 조직이 이번 변경 대상이 된다고 보는 편이 안전하다.

## Member와 Organization, 돈이 나가는 곳과 멈추는 때가 다르다

두 값의 차이는 리뷰 비용을 어디서 빼느냐와 언제 리뷰가 막히느냐다. 이 설정은 청구처만 바꾼다. 라이선스 없는 사람에게 리뷰를 열어 주지도 않고, GitHub Actions 요금도 바꾸지 않는다.

| 항목 | Member | Organization |
|---|---|---|
| 비용을 쓰는 곳 | 멤버의 Copilot 할당량 | 저장소를 가진 조직 |
| 리뷰가 막히는 때 | 멤버 할당량이나 사용자 예산이 바닥날 때 | 조직·비용 센터 예산이나 엔터프라이즈 지출 한도가 바닥날 때 |
| 고를 수 있는 조건 | 따로 없음 | 조직에 AI 크레딧 유료 사용이 켜져 있어야 함(예산은 선택) |

누구 몫으로 잡히는지도 정해져 있다. 자동 리뷰는 PR 작성자, 직접 리뷰를 요청하면 요청한 사람에게 잡힌다. Copilot 클라우드 에이전트가 만든 PR은 함께 이름을 올린 사람에게 먼저 잡히고, 그 사람에게 청구할 수 없으면 조직이 낸다. 다른 봇이 만든 PR이나 봇이 요청한 리뷰는 처음부터 조직 청구다.

## 리뷰 한 번 비용은 강도에 따라 평균 40배 차이 난다

비용 단위는 AI 크레딧이고, 1크레딧이 0.01달러다. GitHub이 밝힌 리뷰 1회 예상치는 아래와 같다. PR이 크거나 저장소 맞춤 지침이 길면 더 들고, 범위를 벗어날 수도 있다.

| 리뷰 강도 | 1회 예상 범위 | 1회 평균 |
|---|---|---|
| Lite | 0.05~1달러 | 0.25달러 |
| Balanced(기본값) | 0.25~5달러 | 1.5달러 |
| Max | 1.5~25달러 | 10달러 |

<div class="stat-row">
  <div class="stat"><b>1,900</b><span>Business 라이선스 1개의 월 포함 크레딧(19달러어치)</span></div>
  <div class="stat"><b>3,900</b><span>Enterprise 라이선스 1개의 월 포함 크레딧</span></div>
  <div class="stat"><b>약 12번</b><span>Business 1명분을 Balanced 평균 비용으로 나눈 계산값</span></div>
</div>

포함 크레딧은 사람마다 따로 두지 않고 조직 전체가 한 통에 모아 쓴다. 같은 1명분을 Max 평균으로 나누면 2번 남짓이라, 자동 리뷰를 Max로 걸면 포함량이 금방 바닥난다(평균값으로 나눈 계산이라 실제와 다를 수 있다). 남은 크레딧은 다음 달로 넘어가지 않고 매달 1일 0시(UTC)에 다시 채워진다.

{: .note }
리뷰가 저장소 맥락을 모으고 도구를 쓰는 데는 GitHub Actions 분도 따로 든다. 위 예상치에는 이 분이 빠져 있다. Balanced와 Max는 Actions 분도 조금 더 쓸 수 있고, 자체 호스팅 러너는 Actions 분을 쓰지 않는다.

## 설정 화면에서 확인하고 고르는 법

조직 소유자라면 아래 순서로 지금 값을 본다. 아직 아무것도 저장하지 않았다면 12월 29일까지는 "Default (Member)"와 변경 안내가 함께 보인다. 이 상태로 두면 12월 30일에 조직 청구로 넘어간다.

1. GitHub 오른쪽 위 프로필 사진 > Organizations에서 조직을 고르고 Settings를 연다
2. 왼쪽 "Code, planning, and automation"에서 Copilot > Code review로 들어간다
3. "Choose how members with a Copilot license are billed" 값이 Default인지 본다
4. 지금처럼 멤버 할당량을 쓰려면 Member, 조직이 내려면 Organization을 골라 저장한다
{: .steps }

엔터프라이즈에서 정하려면 엔터프라이즈 상단 AI controls > 사이드바 Copilot > "Features & clients"의 Configure features & clients로 들어가 Copilot code review 옆에서 같은 항목을 고른다. 여기에는 조직이 정하게 맡기는 "Let organizations decide"가 하나 더 있다. 엔터프라이즈가 값을 정해 두면 조직에서 바꿀 수 없다.

```mermaid
flowchart TD
  A[청구 설정 열기] --> B{저장된 값이 있나?}
  B -- 있다 --> C[그대로 유지]
  B -- Default --> D{비용을 누가 내나?}
  D -- 각자 할당량 --> E[Member 저장]
  D -- 조직 예산 --> F[조직 청구 저장]
  F --> G[예산·최대 강도 설정]
```

## Organization을 고른다면 같이 걸어 둘 것

조직 청구로 가면 멤버 할당량이 바닥나 리뷰가 실패하는 일은 줄지만, 비용 상한은 조직이 직접 걸어야 한다. 같은 Code review 화면의 "Maximum review effort"를 Balanced로 두면 조직 전체 리뷰 강도를 Balanced까지로 묶을 수 있다. 저장소는 이 상한보다 낮은 강도만 고를 수 있고, Copilot이 강도를 고르는 Adaptive도 상한을 넘지 않는다.

{: .warning }
Business·Enterprise는 포함 크레딧을 다 써도 추가 사용이 기본으로 허용돼 있다. 조직 예산이나 엔터프라이즈 지출 한도에 "Stop usage when budget limit is reached"를 켜지 않으면 자동 리뷰가 몰린 달에 청구액이 예상보다 커질 수 있다.

누가 얼마나 썼는지는 AI 사용 보고서로 본다. 12월 1일부터 사용자 이름 열이 있는 보고서에는 그 옆에 user_id 열이 붙고, 뒤쪽 열이 한 칸씩 밀린다. 보고서를 열 순서로 읽는 스크립트가 있다면 열 이름으로 읽게 고쳐 둔다.

자동 리뷰가 늘수록 이 설정은 "누가 내나"보다 "어디서 멈추나"를 정하는 일에 가깝다. 그 경우 Member든 Organization든, 한도에 걸려 리뷰가 막혔을 때 누가 먼저 알아챌지까지 같이 정해 두어야 한다.

<details markdown="1">
<summary>출처 5곳</summary>

- GitHub Changelog, 「Copilot code review billing will default to the organization」(2026-11-25): [github.blog](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)
- GitHub Docs, 「GitHub Copilot code review」(예상 소비량·청구·예산): [docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- GitHub Docs, 「Configuring code review by GitHub Copilot」(조직·엔터프라이즈 설정 경로): [docs.github.com](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)
- GitHub Docs, 「Usage-based billing for organizations and enterprises」(AI 크레딧·포함량·예산): [docs.github.com](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
- GitHub Changelog, 「Usage reports will include a user ID column starting December 1」(2026-11-23): [github.blog](https://github.blog/changelog/2026-11-23-usage-reports-will-include-a-user-id-column-starting-december-1)

</details>
