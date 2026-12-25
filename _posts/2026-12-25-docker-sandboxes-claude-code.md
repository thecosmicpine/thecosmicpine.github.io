---
layout: post
title: "클로드 코드 승인 창 없이 안전하게 돌리는 법, Docker Sandboxes 설치와 복제 모드로도 .env가 읽히는 이유"
date: 2026-12-25 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드코드", "도커샌드박스", "AI코딩", "샌드박스", "개발보안"]
permalink: /posts/2026-12-25-docker-sandboxes-claude-code/
description: "클로드 코드를 승인 창 없이 맡겨 두고 싶을 때 Docker Sandboxes(sbx)로 가두는 법. 설치 명령, 폴더 공유와 복제 모드 고르는 기준, 샌드박스 안에서도 읽히는 .env와 자리를 비우기 전 확인할 것까지."
image: /assets/img/posts/2026-12-25-docker-sandboxes-claude-code.png
mermaid: true
---

클로드 코드에 리팩터링을 맡기고 커피를 내리러 갔다 오면 첫 번째 승인 창에서 멈춰 있을 때가 있다. 승인 창을 끄는 옵션도 있지만 노트북에서 그대로 켜자니 SSH 키와 다른 저장소까지 건드릴 수 있어 불안하다. Docker Sandboxes는 클로드 코드를 작은 가상 머신(microVM)에 넣고 승인 창을 끈 채로 띄워 준다. 이 글을 보면 설치부터 내 코드를 어떤 방식으로 넘길지, 자리를 비우기 전에 무엇을 치워 둘지까지 정할 수 있다.

{: .summary }
> - 로컬 실행은 회사 일에 써도 **무료**고 Docker Desktop 없이 `sbx` 명령 하나로 돈다. 클로드 사용료는 따로다.
> - 원본을 지키려면 **`--clone`**을 붙인다. 샌드박스를 만들 때만 고를 수 있다.
> - `--clone`을 붙여도 프로젝트 폴더의 **`.env`는 읽힌다**. 비밀값은 폴더 밖으로 먼저 옮긴다.

## 클로드 코드에 있는 /sandbox로는 왜 모자랄까

클로드 코드에도 `/sandbox`가 있다. 다만 이건 셸 명령만 가둔다. 파일을 고치는 도구는 권한 규칙이 따로 막고 MCP 서버와 훅은 내 컴퓨터에서 제한 없이 돈다. 옆에서 지켜볼 때 승인 횟수를 줄이는 용도로는 좋아도 `--dangerously-skip-permissions`를 켜고 자리를 뜨기에는 빈틈이 있다.

| 방법 | 가두는 범위 | 어울리는 때 |
|---|---|---|
| `/sandbox` | 셸 명령과 그 하위 프로세스 | 옆에서 보며 승인만 줄일 때 |
| 개발 컨테이너 | 클로드 코드 전체, 커널은 공유 | 팀이 같은 환경을 쓸 때 |
| Docker Sandboxes | 클로드 코드 전체, 커널도 따로 | 승인 없이 오래 맡길 때 |

컨테이너를 두고는 말이 갈린다. Docker는 커널을 같이 쓰니 승인 없는 실행에는 모자란다고 보고 Anthropic은 컨테이너도 써도 되는 선택지로 꼽는다. 이미 잘 쓰는 개발 컨테이너가 있다면 급히 갈아탈 이유는 크지 않다. 둘 중 무엇을 고를지는 [컨테이너와 Docker Sandboxes를 비교한 글](/posts/2026-11-08-docker-sandboxes-vs-containers/)에 정리했다.

## 설치하고 첫 작업 맡기기

맥은 애플 실리콘에 macOS 14 이상이어야 한다. 윈도우는 인텔·AMD 64비트 PC의 윈도우 11, 리눅스는 KVM이 켜진 우분투 24.04 이상에서 돈다. 아래는 맥 기준이고 윈도우와 우분투는 켜 둘 설정이 더 있으니 출처의 설치 문서를 먼저 본다. `--clone`은 Git 저장소에서만 쓸 수 있다.

```bash
brew trust docker/tap
brew install docker/tap/sbx
sbx login
sbx policy init balanced
cd ~/my-project
sbx run --clone --name my-sandbox claude .
```

1. `sbx login`에서 Docker 계정으로 로그인한다. 로컬에서만 써도 계정은 있어야 한다.
2. 네트워크 규칙은 `balanced`로 시작한다. 전에 정해 둔 규칙이 있으면 이 줄은 건너뛴다. 패키지 저장소나 코드 호스팅처럼 개발에 흔히 쓰는 곳만 열리고 나머지는 막힌다.
3. 클로드 코드가 뜨면 `/login`으로 구독 계정을 연결한다. API 키를 쓴다면 띄우기 전에 `sbx secret set anthropic`으로 저장한다. 저장한 키는 내 컴퓨터에 남고 클로드 코드에는 보이지 않는다.
4. 새 브랜치를 만들어 작업하고 끝나면 커밋하라고 일러 둔다.
{: .steps }

평소 쓰던 `~/.claude` 설정은 따라 들어가지 않는다. 개인 설정에 적어 둔 규칙이나 훅이 필요하면 프로젝트 폴더 쪽에 둬야 샌드박스에서도 먹는다.

## 코드를 넘기는 방식 세 가지

`--clone`을 빼면 지금 폴더가 그대로 공유된다. 에디터에서 고치는 모습이 바로 보여 편하지만 클로드 코드가 지운 파일은 내 폴더에서도 사라진다. 가상 머신이 지켜 주는 건 공유한 폴더 바깥이다.

```mermaid
flowchart TD
  A[맡길 작업] --> B{폴더에 비밀값?}
  B -- 못 치움 --> C[폴더 공유 안 함]
  B -- 없음 --> D{옆에서 볼 건가?}
  D -- 예 --> E[폴더 그대로 공유]
  D -- 아니오 --> F[복제 모드]
```

복제 모드에서는 클로드 코드가 샌드박스 안의 복제본만 고친다. 결과는 내 컴퓨터의 다른 터미널에서 가져와 비교하고 마음에 들면 내 브랜치로 옮긴다. 아래 브랜치 이름은 예시다.

```bash
git fetch sandbox-my-sandbox
git diff main..sandbox-my-sandbox/feat/my-feature
git checkout -b feat/my-feature sandbox-my-sandbox/feat/my-feature
```

`git fetch`는 샌드박스가 켜져 있어야 된다. 꺼졌다면 `sbx run --name my-sandbox`로 다시 켠다. 커밋하지 않은 수정은 넘어오지 않으니 빠진 게 없는지 보고 나서 `sbx rm my-sandbox`로 지운다. 지우면 샌드박스 안에만 있던 작업은 되살릴 수 없다.

세 번째는 내 폴더를 아예 연결하지 않고 샌드박스 안에서 원격 저장소를 복제하는 방식이다. 원격에 올라간 파일만 보이고 결과도 원격에 푸시해야 남는다.

```bash
sbx create --name my-project claude
sbx run --name my-project
```

경로 없이 `sbx run claude`로 바로 띄우면 지금 있는 폴더가 공유되니 만들기와 붙기를 나눠서 한다.

## 가상 머신 안에서도 새는 구멍

복제 모드라는 이름만 보면 Git에 올린 파일만 넘어갈 것 같다. 그런데 원본 폴더도 읽기 전용으로 같이 붙는다. `.gitignore`에 적어 둔 파일도, 아직 추가하지 않은 파일도 클로드 코드가 읽을 수 있다. 운영 DB 비밀번호가 든 `.env`가 폴더에 있다면 가상 머신에 넣어도 그 값은 보인다.

{: .warning }
읽은 값은 열려 있는 네트워크로 나갈 수 있고 모델에도 전송된다. 운영용 비밀값은 폴더에서 빼고 테스트용 값만 남긴 뒤 띄운다.

SSH도 봐 둘 만하다. 맥에서 SSH 에이전트를 쓰고 있으면 샌드박스로 자동 연결된다. 키 파일은 넘어가지 않지만 그 키로 인증하고 서명하는 일은 안에서도 된다. 푸시는 내가 직접 할 거라면 띄우기 전에 `sbx settings set ssh.agentForwardingEnabled false`로 끄고 `sbx daemon restart`를 해야 적용된다.

폴더를 그대로 공유했다면 끝난 뒤 `.git/hooks`도 열어 본다. 여기 있는 스크립트는 내가 커밋하거나 푸시할 때 내 컴퓨터에서 실행되는데 `git diff`에는 바뀐 게 나오지 않는다.

## 자리를 비우기 전에 한 번 돌려 본다

`balanced`에서 규칙에 없는 주소로 접속하면 그 요청은 바로 실패하고 승인 목록에 올라간다. 나중에 허락해도 실패한 요청이 이어지지는 않는다. 사내 패키지 저장소를 쓰는 프로젝트라면 밤새 설치 단계에서 헛돌 수 있다.

{: .tip }
> - [ ] `.env`와 키 파일이 폴더에 남았는지 본다
> - [ ] 의존성 설치와 테스트를 먼저 한 번 시켜 본다
> - [ ] 내 컴퓨터의 다른 터미널에서 `sbx policy approval ls`로 막힌 주소를 본다
> - [ ] 필요한 곳만 `sbx policy allow network --sandbox my-sandbox <주소>`로 연다

노트북을 덮어야 한다면 `sbx --cloud run claude`로 Docker 클라우드에서 돌릴 수도 있다. sbx flex나 sbx+ 요금제가 있어야 하고 종량제는 시간당 0.07달러부터 초 단위로 계산한다. 종량제는 따로 정하지 않으면 1시간 뒤 끝난다. 내 폴더는 연결되지 않으니 저장소를 그 안에서 복제해야 한다.

승인 창은 작업 도중에 하나씩 묻는다. 샌드박스를 쓰면 띄우기 전에 한 번 답하면 된다. 이 폴더에 새어 나가면 안 되는 값이 있는가. 떠오르는 파일이 있다면 그것부터 옮긴다.

<details markdown="1">
<summary>출처 11곳</summary>

- Docker, 「How to Sandbox Claude Code: Run It Unattended, Safely」(2026-12-21): [docker.com](https://www.docker.com/blog/how-to-sandbox-claude-code/)
- Docker, 「Docker Sandboxes, Local vs. Cloud」(2026-12-21): [docker.com](https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/)
- Docker Docs, 「Install Docker Sandboxes」: [docs.docker.com](https://docs.docker.com/sandboxes-cli/install/)
- Docker Docs, 「Claude Code」: [docs.docker.com](https://docs.docker.com/sandboxes-cli/agents/claude-code/)
- Docker Docs, 「Workspaces and files」: [docs.docker.com](https://docs.docker.com/sandboxes/workspaces/)
- Docker Docs, 「Use Git with sandboxes」: [docs.docker.com](https://docs.docker.com/sandboxes-cli/workflows/git/)
- Docker Docs, 「Security」·「Default security posture」: [docs.docker.com](https://docs.docker.com/sandboxes/security/)
- Docker Docs, 「Respond to approval requests」: [docs.docker.com](https://docs.docker.com/ai-governance/local/approvals/)
- Docker Docs, 「Docker Sandboxes FAQ」: [docs.docker.com](https://docs.docker.com/sandboxes/faq/)
- Docker Docs, 「Local policy」: [docs.docker.com](https://docs.docker.com/ai-governance/local/)
- Claude Code Docs, 「Choose a sandbox environment」: [code.claude.com](https://code.claude.com/docs/en/sandbox-environments)

</details>
