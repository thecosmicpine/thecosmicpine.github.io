---
layout: post
title: "미스트랄 Vibe 침입 사고 대응법, 11월 3·4일에 썼다면 바꿀 키와 깃허브 기록 확인 순서"
date: 2027-01-02 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["미스트랄", "Vibe", "코딩에이전트", "API키", "깃허브보안"]
permalink: /posts/2027-01-02-mistral-vibe-sandbox-breach-checklist/
description: "미스트랄 Vibe의 클라우드 작업 공간에 외부인이 들어간 사고에서 내가 해당하는지 가리고, 어떤 키를 바꾸고 깃허브 기록 어디를 볼지 순서대로 정할 수 있다."
image: /assets/img/posts/2027-01-02-mistral-vibe-sandbox-breach-checklist.png
mermaid: true
---

클라우드에서 도는 코딩 에이전트에 일을 맡기면 세션이 끝난 뒤 작업 공간이 지워진다. 그래서 거기 넣었던 API 키도 함께 사라졌다고 여기기 쉽다. 그런데 미스트랄이 12월 24일 일부 Vibe 사용자에게 보낸 메일은, 11월 3일과 4일에 만들어진 작업 공간에 외부인이 들어왔으니 거기 있던 키를 바꾸라고 요청한다. 이 글을 읽으면 내가 해당하는지 가리고, 무엇부터 바꾸고 깃허브 어디를 볼지 정할 수 있다.

{: .summary }
> - 대상은 **11월 3·4일**에 만들어졌고 침입 당시 켜져 있던 Vibe 샌드박스다. 그 전후에 만든 것은 빠진다.
> - 내가 키를 넣지 않았어도 Vibe Code 웹 세션에는 **깃허브 토큰**이 들어 있다. 앱 승인을 취소하면 이 토큰도 무효가 된다.
> - 깃허브 개인 보안 로그는 **90일**치만 보인다. 11월 3일 기록은 **1월 안에** 확인해야 한다.

## 이틀 동안 만든 클라우드 세션만 해당한다

샌드박스는 에이전트가 일하는 동안만 빌려 쓰는 클라우드 컴퓨터다. 미스트랄은 11월 3일과 4일에 만들어진 샌드박스 일부에 신원을 모르는 제3자가 들어왔다고 밝혔다. 침입은 몇 시간 안에 막았고, 도난당한 시스템 자격 증명과 영향받은 샌드박스도 폐기했다고 한다. 11월 4일이 지난 뒤 Vibe에 넣은 정보는 대상이 아니다.

노출됐을 수 있는 것은 깃허브에서 가져온 소스 코드, 올린 파일, 세션 대화와 기록, 그 안에 있던 키와 비밀번호다. 다만 샌드박스마다 정확히 무엇이 있었고 무엇이 복사됐는지는 미스트랄도 확인하지 못했다. 침입 경로와 피해 규모, 침입을 알아챈 날짜도 공개하지 않았다. 1월 2일 아침까지 미스트랄 블로그와 보안 공지 페이지에는 이 사고 안내가 없어서, 이 글의 사고 내용은 통지 메일과 미스트랄의 답변을 전한 보도를 바탕으로 한다.

| 11월 3·4일에 한 일 | 확인할 것 |
|---|---|
| Vibe Code 클라우드 세션 | 깃허브 토큰, 저장소 코드와 그 안의 키 |
| Vibe Work에 파일을 올려 분석 | 올린 파일, 대화에 적은 정보 |
| CLI·데스크톱 로컬 세션만 사용 | 통지에 적힌 샌드박스와는 별개 |

날짜는 Vibe의 세션 기록에서 찾는다. 보도된 통지 내용에는 어느 나라 시간인지 나와 있지 않으니 한국 시간으로 11월 5일 오전에 만든 세션까지 넣어 보는 편이 안전하다. 로컬과 클라우드 세션이 헷갈린다면 [Vibe 데스크톱 글](/posts/2026-12-09-mistral-vibe-desktop-local-cloud-sessions/)에 구분을 정리해 두었다.

```mermaid
flowchart TD
  A[Vibe를 썼다] --> B{통지 메일 받음?}
  B -- 받았다 --> E[키 교체·기록 확인]
  B -- 없다 --> C{11월 3·4일 세션?}
  C -- 있다 --> E
  C -- 없다 --> D[앱 권한만 점검]
```

{: .interpret }
미스트랄은 해당하는 고객에게 직접 알리고 있다고 했다. 그래도 메일은 스팸함에 묻히거나 퇴사한 동료의 주소로 갔을 수 있다. 그날 세션이 있었다면 메일이 없어도 키를 바꾸는 쪽이 낫다. 교체에 드는 시간보다 새어 나간 키를 그냥 두는 위험이 크다.

## 깃허브 연결부터 끊고 키를 바꾼다

Vibe Code 웹 세션의 샌드박스에는 미스트랄 깃허브 앱의 사용자 토큰이 들어간다. 이 토큰으로 선택한 저장소를 읽고, 내 이름으로 커밋을 올리고 PR을 연다. 침입자가 이 토큰까지 가져갔는지는 확인되지 않았고 저장소가 무단으로 바뀌었다는 공개된 증거도 없다. 그래도 확인을 기다릴 필요 없이 승인을 취소하면 된다.

1. 깃허브 **Settings > Applications > Authorized GitHub Apps**에서 Mistral을 찾아 **Revoke**를 누른다. 이 승인에 묶인 토큰이 함께 무효가 된다.
2. 같은 화면의 **Installed GitHub Apps**에서 Mistral 옆 **Configure**를 눌러 접근 범위를 본다. 모든 저장소로 열려 있으면 쓰는 저장소만 남기고, 더 안 쓸 거라면 설치를 지운다.
3. 그날 세션의 대화와 올린 파일을 훑어 API 키, DB 접속 주소, 클라우드 키를 목록으로 적는다.
4. 그날 복제된 저장소에 커밋돼 있던 키도 목록에 더한다.
5. 키마다 새로 발급해 서비스에 넣고, 잘 도는지 본 뒤 옛 키를 폐기한다. 결제나 운영 DB처럼 피해가 큰 키부터 한다.
{: .steps }

조직 저장소라면 한 사람이 1번을 해도 동료의 승인은 남는다. 승인 취소는 각자만 할 수 있어서, 한꺼번에 막으려면 조직 소유자가 앱 설치를 지워야 한다.

4번은 눈으로 찾기 어렵다. 지금 파일에서 지운 키도 깃 기록에는 남기 때문이다. 저장소 폴더에서 Gitleaks를 돌리면 과거 커밋까지 훑는다. `--redact`를 붙이면 찾은 키가 화면에 그대로 찍히지 않는다.

```sh
brew install gitleaks
gitleaks git -v --redact .
```

{: .warning }
코드에서 키를 지우거나 비공개 저장소로 바꾸는 것으로는 부족하다. 이미 복사된 키는 발급한 서비스에서 폐기할 때까지 계속 쓸 수 있다.

## 보안 로그는 1월 안에 본다

토큰이 쓰였는지는 깃허브 기록으로 살핀다. 먼저 저장소 첫 화면 오른쪽의 **Activity**를 연다. 푸시와 강제 푸시, 브랜치 생성, 병합이 누가 언제 했는지와 함께 나온다. 터미널이 편하면 GitHub CLI로 11월 3일 이후 내 이름의 활동만 뽑을 수 있다. `OWNER/REPO`와 `내아이디`만 바꾼다.

```sh
gh api --paginate \
  "repos/OWNER/REPO/activity?time_period=year&actor=내아이디&per_page=100" \
  --jq '.[] | select(.timestamp >= "2026-11-03")
        | [.timestamp, .activity_type, .ref] | @tsv'
```

에이전트는 원래 내 이름으로 커밋을 올린다. 그래서 작성자만 봐서는 구별되지 않고, 내가 시킨 적 없는 브랜치나 시간이 있는지를 봐야 한다. 낯선 변경이 있으면 `.github/workflows`, 설치 스크립트, 의존성 파일부터 연다. 이런 파일은 고쳐지면 CI나 동료의 PC에서 실행된다.

계정 쪽은 프로필 사진 **> Settings > Security log**에서 본다. 이 로그는 최근 90일만 보여 줘서 11월 3일 기록은 2월 초면 사라진다. 지금 **Export**로 내려받아 두면 나중에 다시 볼 수 있다. 조직 감사 로그는 180일치지만 조직 소유자만 열 수 있다. 처음에는 최근 석 달만 보이니, 더 오래된 기록은 검색창에 `created:2026-11-03..2026-11-10`처럼 기간을 넣어 찾는다.

기록이 깨끗해도 코드가 새지 않았다고 볼 수는 없다. 샌드박스에 이미 복제된 파일을 가져갔다면 깃허브에는 새 흔적이 남지 않는다. 그래서 기록 확인은 키 교체를 대신하지 못한다. AWS나 결제 서비스처럼 키를 발급한 곳의 사용 내역도 11월 초부터 함께 본다.

## 다음 세션에는 잃어도 되는 키만 넣는다

미스트랄 문서는 샌드박스를 CI 작업처럼 다루라고 권한다. 테스트용이나 권한을 최소로 줄인 키만 쓰고, 운영용 키는 넣지 말라는 뜻이다. 클라우드에서 도는 다른 코딩 에이전트에도 그대로 통하는 기준이다.

{: .tip }
> - [ ] 에이전트용 키를 따로 발급하고, 만료일과 사용 한도를 건다
> - [ ] 깃허브 앱은 모든 저장소 대신 쓰는 저장소만 고른다
> - [ ] main 브랜치에 보호 규칙과 필수 리뷰를 걸어 둔다
> - [ ] 운영 키가 꼭 필요한 일은 클라우드 세션에 맡기지 않는다

내 PC에서 격리해 돌리는 방법도 있지만 그때도 키가 읽히는 길은 따로 막아야 한다. 그 부분은 [Docker Sandboxes 글](/posts/2026-12-25-docker-sandboxes-claude-code/)에서 다뤘다.

이번 통지는 침입이 있고 50일쯤 지나서야 왔다. 만료일을 30일로 걸어 둔 키였다면 새어 나갔더라도 메일이 오기 전에 이미 못 쓰게 됐을 것이다. 사고 소식을 빨리 듣는 일은 내 손 밖에 있지만, 키의 수명은 발급할 때 정할 수 있다.

<details markdown="1">
<summary>출처 11곳</summary>

- BleepingComputer, 「Mistral AI discloses breach, asks users to rotate credentials」(2026-12-28, 통지 메일과 미스트랄 대변인 답변 인용): [bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)
- ActuIA, 「Mistral AI warns some Vibe users of an intrusion in early November」: [actuia.com](https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/)
- eSecurity Planet, 「Mistral AI Sandbox Breach Puts Customer Code and Secrets at Risk」(2026-12-29): [esecurityplanet.com](https://www.esecurityplanet.com/threats/news-mistral-ai-vibe-sandbox-breach/)
- Mistral 문서, 「Sandbox environment」: [docs.mistral.ai](https://docs.mistral.ai/vibe/code/web/sandbox-environment)
- Mistral 문서, 「GitHub repositories and permissions」: [docs.mistral.ai](https://docs.mistral.ai/vibe/code/web/github-repositories-permissions)
- GitHub 문서, 「Reviewing and revoking authorization of GitHub Apps」: [docs.github.com](https://docs.github.com/en/apps/using-github-apps/reviewing-and-revoking-authorization-of-github-apps)
- GitHub 문서, 「Token expiration and revocation」: [docs.github.com](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/token-expiration-and-revocation)
- GitHub 문서, 「Using the activity view to see changes to a repository」: [docs.github.com](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/using-the-activity-view-to-see-changes-to-a-repository)
- GitHub 문서, 「Reviewing your security log」(90일): [docs.github.com](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log)
- GitHub 문서, 「Reviewing the audit log for your organization」(180일): [docs.github.com](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization)
- Gitleaks README: [github.com](https://github.com/gitleaks/gitleaks)

</details>
