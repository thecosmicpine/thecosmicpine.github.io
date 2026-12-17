---
layout: post
title: "GitHub Copilot 클라우드 세션에서 포트 포워딩과 터미널로 에이전트가 고친 앱 확인하기"
date: 2026-12-17 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["GitHubCopilot", "코딩에이전트", "클라우드샌드박스", "포트포워딩"]
permalink: /posts/2026-12-17-github-copilot-cloud-sandbox-test-app/
description: "Copilot이 클라우드에서 고친 앱을 브랜치를 받지 않고 포트 포워딩·터미널로 확인하는 순서, 세션을 Cloud와 Actions 중 어디서 돌릴지 고르는 기준, 켜 둔 시간만큼 붙는 요금 계산법을 알 수 있다."
image: /assets/img/posts/2026-12-17-github-copilot-cloud-sandbox-test-app.png
mermaid: true
---

Copilot에게 로그인 화면 버그를 맡기고 회의에 다녀오면 PR이 하나 올라와 있다. 그 화면이 제대로 도는지 보려면 지금까지는 브랜치를 받아 개발 서버를 내 컴퓨터에 띄워야 했다. 12월 15일부터는 Copilot이 일하던 곳에 내가 들어가 터미널을 열고 앱을 내 브라우저로 바로 열어 볼 수 있다. 이 글을 읽으면 그 확인 순서를 따라 할 수 있고 세션을 어디서 돌릴지와 요금이 얼마나 붙을지도 미리 판단할 수 있다.

{: .summary }
> - Copilot에게 **개발 서버를 띄우고 포트를 포워딩해 달라**고 하면 내 GitHub 계정으로만 열리는 주소가 나온다. 브랜치를 받거나 스테이징에 배포하지 않아도 된다.
> - 터미널·파일 브라우저·포트 포워딩은 **클라우드 세션에서만** 된다. 준비 단계 파일, 큰 러너, 윈도 환경이 필요해 Actions로 열면 이 셋을 못 쓴다.
> - 요금은 세션이 **켜져 있는 시간**만큼 붙는다. 2 vCPU·4GiB 세션을 10분 돌리면 0.036달러이고 요금제에 든 무료 컴퓨트에서 먼저 빠진다.

## 클라우드 세션은 GitHub가 띄운 샌드박스에서 돈다

클라우드 세션을 시작하면 GitHub가 그 세션 하나만 쓰는 리눅스 작업 공간(클라우드 샌드박스)을 만들고 저장소를 복제해 거기서 명령과 테스트를 돌린다. 내 컴퓨터는 놀고 있으니 세션 여러 개를 나란히 걸어 둘 수 있고 노트북을 덮어도 Copilot은 하던 일을 계속한다. 세션이 멈추면 샌드박스 상태를 스냅숏으로 남겨 두었다가 다시 열 때 파일과 하던 작업을 그대로 돌려준다.

github.com의 Copilot 채팅이나 GitHub 모바일, 슬랙·팀즈에서 맡긴 일은 처음부터 클라우드 세션으로 돈다. GitHub Copilot 앱·VS Code·JetBrains·Copilot CLI는 평소엔 내 컴퓨터에서 돌다가 필요할 때만 클라우드 세션을 고른다. CLI는 `copilot --cloud`로 시작하는데 대화하며 쓰는 세션 전용이라 `-p`·`-i` 옵션과 같이 쓸 수 없다.

회사 계정으로 Copilot을 쓴다면 관리자 정책 'Copilot in the cloud'가 켜져 있어야 클라우드 세션을 열 수 있다. 이 정책은 처음부터 켜져 있으니 메뉴가 안 보일 때만 관리자에게 물어보면 된다.

## 내가 직접 볼 때는 포트 포워딩과 터미널을 쓴다

Copilot이 고친 웹 앱이나 API를 눌러 보고 싶으면 세션 대화창에 한 줄 부탁하면 된다.

1. 세션 대화창에 "개발 서버를 띄우고 그 포트를 포워딩해서 내가 앱을 열어 볼 수 있게 해 달라"고 적는다
2. Copilot이 알려 준 주소를 브라우저에서 열고 GitHub 계정으로 로그인한다
3. 빈 화면이면 앱이 아직 안 뜬 경우가 많다. 포트는 앱이 뜨기 전에도 열어 둘 수 있어서 주소가 먼저 나오기도 한다
{: .steps }

내 손으로 열고 싶으면 github.com 세션 화면 머리글에서 포트 설정을 열어 'App port'에 앱이 쓰는 포트 번호를 넣고 'Forward port', 'Open preview'를 차례로 누른다. 포워딩만 끊으면 앱은 샌드박스 안에서 그대로 돈다. 이 주소는 GitHub에 로그인한 본인만 열 수 있어서 팀원에게 넘겨 같이 보는 데는 못 쓰고 포트를 열려면 그 저장소에 쓰기 권한이 있어야 한다. 포트 포워딩은 12월 한 달 동안 모든 Copilot 요금제에 차례로 열리는 중이라 아직 메뉴가 없는 계정도 있다.

Copilot이 테스트를 통과했다는데 미심쩍을 때는 같은 샌드박스에 터미널을 연다. 내 컴퓨터에 환경을 새로 꾸릴 필요 없이 Copilot이 쓰던 그 자리에서 테스트를 돌려 보고 나온 에러를 그대로 다음 지시에 붙이면 된다.

| 어디서 | 터미널 여는 곳 |
|---|---|
| github.com | 세션의 'Open workbench' > 'New workbench tab' > 'Terminal' |
| GitHub Copilot 앱 | 클라우드 세션의 'Toggle panel' > 'Terminal' |
| GitHub 모바일 | 세션의 '…' 버튼 > 'Terminal' |

VS Code에서도 클라우드 세션 터미널을 열 수 있다. 파일 브라우저는 github.com·Copilot 앱·VS Code에 있어서 샌드박스 안 파일을 내려받거나 올릴 수 있고 텍스트 파일은 1MB까지 바로 미리 본다. 재현용 샘플 데이터를 넣어 주거나 Copilot이 만든 결과 파일을 브랜치 없이 받아 올 때 쓴다.

## 화면 확인은 컴퓨터 사용에 맡기고 결과는 PR에 남긴다

직접 눌러 볼 시간조차 없으면 화면 확인까지 Copilot에게 넘긴다. 샌드박스에는 데스크톱과 웹 브라우저가 깔려 있어서 Copilot이 앱을 띄워 놓고 클릭하고 입력해 보며 확인한 다음 그 장면을 스크린숏과 영상으로 남긴다. 이게 컴퓨터 사용(computer use) 기능이고 "비밀번호를 세 번 틀렸을 때 바뀐 안내 문구가 나오는지 브라우저로 확인하고 화면을 캡처해 달라"처럼 볼 화면과 남길 증거를 같이 적어 주면 된다.

클라우드 세션에서는 컴퓨터 사용이 처음부터 켜져 있다. GitHub Copilot 앱에서는 Copilot이 데스크톱을 다루는 모습을 지켜보다가 중간에 내가 마우스를 넘겨받을 수도 있다. 아직 공개 미리보기라 동작이 바뀔 수 있고 회사가 엔터프라이즈 정책으로 컴퓨터 사용을 막아 두었다면 클라우드 세션에서도 안 된다.

컴퓨터 사용은 화면을 눈으로 보고 누를 곳을 고르기 때문에 버튼 위치가 바뀌거나 로딩이 늦으면 엉뚱한 칸에 입력하거나 같은 동작을 되풀이하기도 한다. 그래서 API나 테스트 코드로 확인할 수 있는 건 그쪽을 먼저 시키고 컴퓨터 사용은 꼭 눈으로 봐야 하는 화면에만 쓰는 편이 결과가 고르다.

확인한 화면은 12월 15일에 함께 나온 PR 'Artifacts' 탭(공개 미리보기)에 남겨 두면 리뷰어가 댓글을 뒤지지 않고 찾는다. 프로필 사진 > Feature preview > Pull Request Artifacts > Enable로 켜고 GitHub CLI 확장을 깔면 마크다운 보고서와 스크린숏을 PR에 붙일 수 있다. 보고서는 특정 커밋에 묶어 둘 수 있으니 리뷰어는 보고서가 묶인 커밋이 지금 PR의 마지막 커밋인지부터 본다.

```bash
gh extension install github/gh-pr-artifact
gh pr-artifact publish <PR 주소> --name ui-check \
  --body-file report.md --attach ./before.png --attach ./after.png
```

## Cloud와 Actions는 처음 맡길 때 한 번 고른다

Copilot에게 일을 맡길 때 세션을 GitHub Actions 작업 안에서 돌릴 수도 있다. 고르는 화면이 있으면 'Cloud'가 미리 골라져 있고 한번 시작한 세션은 도중에 옮길 수 없어서 바꾸려면 새 세션을 연다. 저장소가 아래 중 하나에 기대고 있다면 Actions로 연다. 셋 다 Actions 위에서만 돌아가는 설정이다.

- `copilot-setup-steps.yml`로 준비 단계를 돌린다. OIDC로 클라우드 공급자에 로그인하는 단계도 여기 들어간다
- 큰 러너나 자체 호스팅 러너가 필요하다
- 윈도 개발 환경이 필요하다

그 대신 Actions 세션에서는 앞에서 본 터미널·파일 브라우저·포트 포워딩을 쓸 수 없다. 개인 설정도 클라우드 세션만 챙긴다. dotfiles 저장소 맨 위 `.copilot` 폴더에 개인 지침·스킬·커스텀 에이전트를 넣어 두면 샌드박스가 새로 만들어지거나 다시 열릴 때마다 그 파일이 복사돼 들어간다. 다만 설치 스크립트는 돌리지 않는다.

```mermaid
flowchart TD
  A[일 맡기기] --> B{준비 단계 yml?}
  B -- 쓴다 --> C[Actions 세션]
  B -- 안 쓴다 --> D{윈도·큰 러너?}
  D -- 필요 --> C
  D -- 불필요 --> E[클라우드 세션]
  E --> F{사내망 필요?}
  F -- 필요 --> G[Tailscale 연결]
  F -- 불필요 --> H[포트로 확인]
```

샌드박스가 바깥 사이트에 붙을 때는 Copilot 클라우드 에이전트와 같은 방화벽 허용 목록을 쓴다. 테스트 중에 패키지 받는 주소가 막혔다면 허용 목록에 그 주소를 더하는 것만으로는 안 풀린다. 지금 돌던 세션은 예전 목록 그대로라 새 세션을 열어 다시 맡겨야 한다.

사내 패키지 저장소나 스테이징 서버처럼 회사 안쪽에 있는 곳은 Tailscale로 잇는다. 저장소나 조직에 `COPILOT_TAILSCALE_AUTH_KEY`라는 Agents 시크릿을 넣고 Tailscale grants로 세션이 닿을 서버를 꼭 필요한 곳만 열어 둔다.

{: .warning }
사내망을 열어 준 세션이라면 샌드박스 브라우저로 내부 화면에도 들어갈 수 있다. 컴퓨터 사용은 화면을 잘못 읽고 엉뚱한 버튼을 누를 수 있으니 데이터를 바꾸는 관리 화면은 grants에서 빼 두고 결과는 사람이 다시 본다.

## 요금은 세션이 켜져 있는 시간만큼 붙는다

클라우드 샌드박스는 쓴 만큼 낸다. 세션을 연 순간부터 멈추거나 지울 때까지 CPU와 메모리 요금이 쌓이고 메모리는 앱이 얼마를 썼든 세션에 잡아 둔 크기 그대로 계산된다. 세션을 멈추면 이 둘은 그치고 다시 열 때 쓸 스냅숏 보관료만 남는다.

| 항목 | 세는 단위 | 값(달러) |
|---|---|---|
| CPU | vCPU 1개 1초 | 0.000024 |
| 메모리 | 1GiB 1초 | 0.000003 |
| 스냅숏 보관 | 1GiB 한 달 | 0.005 |

<div class="stat-row">
  <div class="stat"><b>0.036달러</b><span>GitHub 문서 예시, 2 vCPU·4GiB 10분</span></div>
  <div class="stat"><b>약 0.22달러</b><span>같은 크기 1시간, 위 단가로 계산</span></div>
</div>

이 돈은 요금제에 매달 들어 있는 무료 컴퓨트 사용량에서 먼저 빠진다. 비공개 저장소의 Actions 표준 러너와 같은 몫을 나눠 쓰기 때문에 CI를 많이 돌리는 저장소라면 Copilot 세션까지 더해져 무료분이 더 빨리 바닥난다. 무료분을 다 쓰면 계정에 등록한 결제 수단으로 청구된다.

청구서는 저장소 주인에게 간다. 조직 저장소에서 일한 세션은 조직이 내고 저장소 밖에서 `copilot --cloud`로 연 세션은 그때 고른 주인이 낸다. 주인을 안 고르면 내 개인 계정으로 붙는다.

{: .interpret }
로컬에서 공짜로 띄우던 개발 서버를 클라우드로 옮기면 띄워 둔 시간이 그대로 돈이 된다. 한 시간에 0.2달러 남짓이라 한 번은 부담이 없지만 CI와 무료분을 나눠 쓰는 팀이라면 다 본 세션을 바로 멈추는 습관만 들여도 무료분이 훨씬 오래간다.

{: .tip }
> - [ ] 터미널·포트가 필요한 일은 클라우드 세션으로 시작했다
> - [ ] 포트 포워딩 주소는 GitHub에 로그인한 본인만 열린다는 걸 알고 있다
> - [ ] 필요한 외부 주소는 허용 목록에 넣고 새 세션으로 다시 열었다
> - [ ] 확인이 끝난 세션은 멈추거나 지웠다

이제는 에이전트가 올린 PR을 코드부터 읽지 않고 돌아가는 앱부터 열어 보며 리뷰를 시작할 수 있다. 팀 리뷰 규칙에 "포트 포워딩 주소로 한 번 열어 봤는가"나 "Artifacts 탭에 확인 화면이 있는가" 한 줄을 더해 두면 화면 버그를 코드 읽기 전에 먼저 잡아낼 기회가 생긴다.

<details markdown="1">
<summary>출처 8곳</summary>

- GitHub Changelog, 「New ways to build and test with Copilot in the cloud」(2026-12-15, 파일 브라우저·터미널·포트 포워딩·Tailscale 정식 제공, 포트 포워딩 12월 단계적 배포): [blog.github.com](https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/)
- GitHub Changelog, 「GitHub Copilot now supports computer use in cloud sessions」(2026-12-15): [blog.github.com](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)
- GitHub Changelog, 「Pull request artifacts are now in public preview」(2026-12-15): [blog.github.com](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)
- GitHub Docs, 「Inspecting and testing Copilot's work in a cloud sandbox」(파일 미리보기 1MB, 터미널 여는 곳, 포트 포워딩 단계·쓰기 권한): [docs.github.com](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/inspecting-and-testing-copilots-work-in-a-cloud-sandbox)
- GitHub Docs, 「About cloud sandboxes for GitHub Copilot」(Cloud·Actions 고르기, copilot --cloud, 방화벽·Tailscale, dotfiles, 정책): [docs.github.com](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes)
- GitHub Docs, 「About computer use in GitHub Copilot」(클라우드 기본 켜짐, 공개 미리보기, 한계와 위험): [docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use)
- GitHub Docs, 「Billing for cloud and local sandboxes for GitHub Copilot」(요금 세 가지, 10분 예시, 무료 컴퓨트 공유, 청구 대상): [docs.github.com](https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes)
- GitHub Docs, 「Adding artifacts to a pull request」(미리보기 켜는 법, gh-pr-artifact): [docs.github.com](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request)

</details>
