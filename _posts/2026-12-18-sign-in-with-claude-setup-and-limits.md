---
layout: post
title: "Sign in with Claude 연동할 때 브라우저 백엔드가 필요한 이유와 Linked billing 차이"
date: 2026-12-18 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드로그인", "클로드API", "OAuth인증", "커넥터", "AI개발"]
permalink: /posts/2026-12-18-sign-in-with-claude-setup-and-limits/
description: "Anthropic의 Sign in with Claude 베타로 앱과 커넥터에 클로드 로그인을 붙이는 순서와 Linked billing 차이, CORS·sub 분리 같은 구현 함정을 정리한다."
image: /assets/img/posts/2026-12-18-sign-in-with-claude-setup-and-limits.png
mermaid: true
---

클로드 커넥터나 AI 웹 앱을 열 때 회원가입 화면을 따로 두면 사용자가 번거로워한다. 2026년 12월 16일 Anthropic이 `Sign in with Claude` 베타를 공개하면서 클로드 계정 하나로 커넥터와 외부 웹·앱 로그인을 묶을 수 있게 됐다. 로그인 기능과 API 요금 연동(`Linked billing`)이 어떻게 갈리는지부터 브라우저 앱 제약과 계정 식별자 관리까지 붙이기 전에 확인할 기준을 정리한다.

{: .summary }
> - `Sign in with Claude`는 OIDC·PKCE 기반 **로그인 인증 전용**이고 고객 계정으로 API 요금을 내려면 **Linked billing**을 따로 붙이면 된다.
> - 토큰 엔드포인트가 **CORS를 지원하지 않아** 브라우저 앱도 백엔드를 두고 **Confidential client**로 등록하는 구조다.
> - 별도 신청 없이 콘솔에서 앱을 만들어 **최대 10명**으로 시험할 수 있고 전체 공개에는 본인 소유 도메인의 **DNS TXT 인증**과 심사가 붙는다.

## Sign in with Claude와 Linked billing은 무엇이 다른가

이름만 보면 클로드 계정으로 로그인한 사용자가 자기 요금으로 내 앱의 API 호출까지 결제해 줄 거라 생각하기 쉽다. 하지만 로그인과 과금은 아예 다른 기능이다. `Sign in with Claude`는 사용자가 승인한 계정 식별자(`sub`)와 이메일·이름만 서명된 ID 토큰으로 넘겨주며 비밀번호나 API 호출 권한은 주지 않는다. 발급된 ID 토큰은 10분 뒤 만료된다.

고객이 자기 회사 클로드 요금으로 내 앱의 AI 사용량까지 내게 하려면 별도 기능인 `Linked billing`을 붙여야 한다. 두 기능은 클로드 플랫폼 OAuth 앱 하나로 같이 얹을 수 있지만 요구하는 사용자 권한과 클라이언트 조건이 다르다.

| 구분 | Sign in with Claude | Linked billing |
|---|---|---|
| 역할 | 회원가입·로그인 인증 | 고객 조직으로 API 사용료 청구 |
| 사용자 조건 | 개인 클로드 계정만으로 가능 | 고객 조직의 Admin·Billing 승인 필요 |
| 클라이언트 유형 | Confidential·Public 모두 가능 | Confidential(백엔드 필수)만 가능 |

<div class="stat-row">
  <div class="stat"><b>10분</b><span>ID 토큰 만료 시간</span></div>
  <div class="stat"><b>최대 10명</b><span>심사 전 테스트 사용자 상한</span></div>
  <div class="stat"><b>최대 48시간</b><span>도메인 DNS TXT 전파 대기</span></div>
</div>

{: .interpret }
로그인과 API 과금 권한을 나눈 설계 덕분에 사용자는 커넥터나 외부 웹 앱에 가입할 때 요금이 빠져나갈 걱정 없이 계정만 연결할 수 있다. 클로드 안에서 커넥터를 추가할 때 뜨는 `Continue with Claude` 버튼으로 가입 장벽을 낮춰 커넥터 생태계 유입을 늘리려는 의도로 보인다.

## 내 앱에 맞는 클라이언트 유형부터 고르기

앱을 등록할 때 가장 먼저 고르는 항목이 클라이언트 유형(`Confidential`·`Public`)이다. 클로드 콘솔의 `Public client` 목록에 브라우저가 적혀 있는데도 실제 토큰 엔드포인트(`https://auth.claude.com/v1/oauth/token`)는 CORS를 지원하지 않는다. 브라우저에서 바로 토큰을 주고받으려 하면 막히니 웹 앱이라도 백엔드를 두고 `Confidential client`로 구성하는 편이 맞다.

```mermaid
flowchart TD
  A[백엔드 있나?] -->|있음| B[Confidential]
  A -->|없음| C{브라우저 앱인가?}
  C -->|예| D[백엔드 추가 필요]
  C -->|아니오| E[Public 선택]
```

백엔드가 있는 `Confidential client`는 두 가지 방식으로 앱 신원을 증명한다. 요청 본문에 시크릿을 넣는 `client_secret_post`와 AWS·구글 클라우드·쿠버네티스 같은 신원 공급자(IdP)가 발급한 단기 서명 JWT를 보내는 `private_key_jwt`다. HTTP Basic 인증은 지원하지 않고 서명 JWT의 기본 최대 수명은 1시간이다.

`Public client`는 백엔드 없이 돌아가는 데스크톱·모바일·CLI 앱 전용이다. 로컬 콜백을 받을 때는 `http://localhost:*/callback`처럼 포트 자리에 `*`를 넣어 등록할 수 있다.

{: .warning }
데스크톱·모바일·CLI 앱이 로그인이 끝날 때까지 백엔드 서버에 계속 물어보는 폴링(polling) 구조로 만들면 다른 사람이 끼어들어 그 사용자 계정으로 로그인해 버릴 위험이 있다. 백엔드를 거치지 말고 로컬 콜백과 PKCE로 앱이 직접 결과를 받게 짜면 된다.

## 콘솔 생성부터 테스트·심사까지 5단계

`Sign in with Claude`는 별도 접근 승인을 기다리지 않고 바로 앱을 만들 수 있다. 다만 `claude.ai` 조직이나 AWS Bedrock·구글 클라우드 전용 조직에서는 만들 수 없고 1차 클로드 API(`api.anthropic.com`)의 Claude Console 조직과 Admin 권한이 필요하다.

1. Claude Console의 `OAuth apps`에서 `Create`를 누르고 앱 기능은 `Sign in with Claude for individuals`만 고른 뒤 리다이렉트 URI와 `Linked Identity Terms` 동의를 마친다.
2. `Appearance` 탭에 본인 소유 도메인의 홈페이지 주소와 로고를 넣고 커넥터와 웹 앱 주소가 다르면 `Settings` 탭에 리다이렉트 URI를 추가한다.
3. Confidential client라면 `Client authentication` 탭에서 최초 1회만 보이는 시크릿이나 서명 JWT 설정을 마치고 앱 코드에 OIDC 인가 코드 흐름과 `S256` 방식 PKCE·`SameSite=Lax` 쿠키를 붙인다.
4. `Settings` 탭의 `Test users`에 최대 10명의 클로드 계정 이메일을 등록하고 승인 화면과 `id_token` 응답을 확인한다. 앱 생성자는 기본으로 포함된다.
5. 조직의 기본 워크스페이스(`default workspace`)에서 `Submit for review`를 눌러 홈페이지 도메인의 DNS TXT 소유권 증명과 심사를 신청한다.
{: .steps }

테스트 목록에 없는 사람이 로그인을 시도하면 테스트 중이라는 안내가 뜨고 앱으로 `access_denied` 오류가 돌아온다. 이메일 대소문자는 가리지 않지만 `name+test@example.com` 같은 `+` 별칭은 다른 주소로 취급한다.

사내 구성원만 쓰는 앱이나 인보이스 결제(invoiced billing)를 쓰는 조직의 앱은 심사 없이 바로 열린다. 반면 기본 워크스페이스가 EU에 있으면 콘솔 심사 버튼이 막혀 Anthropic 지원팀에 문의해 풀어야 한다.

공개한 뒤에도 호스팅 공유 도메인이 아닌 본인 소유 도메인에 DNS TXT 검증이 유지돼야 한다. 이미 인증한 도메인의 하위 경로나 `localhost` 주소를 추가할 때는 재심사가 없지만 전혀 다른 도메인의 리다이렉트 URI를 넣으면 다시 심사를 거쳐야 한다.

## 운영 전에 챙겨 둘 네 가지 구현 제약

로그인 흐름이 돌아간다고 바로 운영에 올리면 계정 관리 단계에서 예상치 못한 문제가 생긴다. 데이터베이스 구조와 로그인 화면을 짤 때부터 아래 네 가지 제약을 반영해 두면 뒤늦은 마이그레이션을 피할 수 있다.

첫째, 사용자 식별자(`sub`)는 앱마다 다르게 발급된다. 같은 사람이더라도 OAuth 앱이 다르면 전혀 다른 `sub`가 내려오므로 운영용 앱을 새로 만들어 갈아타면 같은 사람 계정이 두 개로 갈라진다. 운영 서비스는 처음 만든 OAuth 앱 하나를 끝까지 유지하고 `sub`는 최대 255자 대소문자 구분 문자열 그대로 저장하면 된다.

둘째, 클로드 로그인만 두면 못 들어오는 사람이 생긴다. 회사에서 쓰는 Claude Enterprise 계정 가운데는 예전에 클로드 로그인으로 가입한 사용자라도 로그인이 막히는 경우가 있다. 커넥터 추가 시 뜨는 `Continue with Claude` 창도 Enterprise 구성원과 클로드 모바일 앱에서는 보이지 않으므로 이메일 로그인 같은 보조 수단을 함께 열어 두면 안전하다.

셋째, 이메일 확인 여부와 애플 릴레이 주소를 구분할 필요가 있다. ID 토큰에서 이메일이 확인됐을 때만 `email_verified`가 `true`로 오고 확인되지 않았으면 `false` 대신 아예 항목 자체가 빠진다. 또 `privaterelay.appleid.com`이나 `private.icloud.com` 같은 애플 릴레이 주소가 들어오면 서비스에서 보낸 메일이 안 닿을 수 있으니 알림 메일을 보내야 한다면 연락용 이메일을 따로 받아 두는 편이 낫다.

넷째, 재로그인 강제 옵션이 일반 OIDC처럼 동작하지 않는다. 요청에 `prompt=login`이나 `max_age`를 실어 보내도 클로드 로그인 창이 다시 뜨지는 않는다. 사용자가 마지막으로 로그인한 시각을 확인하려면 ID 토큰 안의 `auth_time` 값을 보면 된다.

한편 리프레시 토큰이 필요하다면 `Permissions` 탭에서 `Offline access`를 켜고 `offline_access` 스코프를 요청하면 된다. 다만 리프레시로 새로 받은 ID 토큰에는 `nonce`와 `auth_time`이 빠진다는 점을 감안해 토큰 검증 코드를 둔다.

{: .tip }
> - [ ] `api.anthropic.com` Claude Console 조직과 본인 소유 도메인 DNS 관리 권한 확인
> - [ ] 브라우저 웹 앱은 백엔드 경유(`Confidential client`)로 설계
> - [ ] `sub`를 앱 종속 키로 저장하고 보조 로그인 수단(이메일·다른 SSO) 함께 두기
> - [ ] 서명 키를 코드에 박지 않고 `openid-configuration`의 `jwks_uri`에서 동적 조회

베타 단계라 엔드포인트와 세부 동작은 앞으로 바뀔 수 있다. `https://identity.anthropic.com/users/.well-known/openid-configuration` 디스커버리 주소에서 서명 키와 엔드포인트를 자동으로 불러오게 짜 두면 변경에 대응하기 수월하다. 커넥터나 AI 웹 앱에 클로드 로그인을 얹을 계획이라면 공개 심사 전에 테스트 사용자 10명 범위에서 로그인 흐름부터 붙여 보고 넘어가면 된다.

<details markdown="1">
<summary>출처 6곳</summary>

- Anthropic, 「Release notes (December 16, 2026)」: [platform.claude.com](https://platform.claude.com/docs/en/release-notes/overview)
- Anthropic, 「Let people sign in with Claude」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude)
- Anthropic, 「Set up and publish your sign-in app」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-setup)
- Anthropic, 「How to sign users in」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-flow)
- Anthropic, 「Scopes, tokens, and claims」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude-scopes-tokens-and-claims)
- Anthropic, 「Linked billing」: [platform.claude.com](https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing)

</details>
