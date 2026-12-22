---
layout: post
title: "Sakana Code 쓰는 법, 회사 코드에 붙이기 전에 끌 학습 설정과 권한 모드 3가지 차이"
date: 2026-12-22 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["사카나코드", "사카나AI", "코딩에이전트", "오픈소스", "AI보안"]
permalink: /posts/2026-12-22-sakana-code-setup-training-optout-permission-modes/
description: "사카나 AI가 12월 15일 오픈소스로 낸 코딩 에이전트 Sakana Code. 설치 순서와 기본으로 켜진 학습 사용을 끄는 곳, 권한 모드마다 막히는 것과 열린 것, Fugu Max v2 요금과 10달러 크레딧 조건을 알면 회사 저장소에 붙일지 정할 수 있다."
image: /assets/img/posts/2026-12-22-sakana-code-setup-training-optout-permission-modes.png
mermaid: true
---

일본 사카나 AI(Sakana AI)가 12월 15일 공개한 코딩 에이전트 Sakana Code는 앱과 CLI가 무료이고 핵심 코드까지 깃허브에 열려 있다. 그래서 지금 쓰는 에이전트 옆에 깔아 두고 같은 일을 맡겨 비교해 보기 좋다. 다만 기본값 그대로 두면 보낸 코드가 모델 학습에 쓰일 수 있어서 회사 저장소를 열기 전에 꺼 둘 곳이 있다. 이 글을 읽으면 설치하자마자 바꿀 설정과 작업마다 고를 권한 모드를 정할 수 있다.

{: .summary }
> - 앱과 CLI는 **무료**이고 모델 값만 낸다. 기본 모델 Fugu Max v2는 100만 토큰당 입력 **$1**, 출력 **$4.50**이다.
> - 기본값에서는 보낸 코드와 파일이 학습에 쓰일 수 있다. 데스크톱 앱 **설정 > 일반 > Data training**에서 끄고 시작한다.
> - 기본 권한 모드에서도 셸 명령의 **네트워크는 열려** 있다. 리눅스는 **bubblewrap**을 따로 깔아야 보호가 다 걸린다.

## 에이전트 뼈대까지 열어 둔 코딩 에이전트

Sakana Code는 사카나의 Fugu Max 모델에 맞춰 만든 코딩 에이전트다. Fugu Max는 작업 단계마다 여러 모델 가운데 알맞은 것을 골라 일을 나눠 맡기는 모델이다. 맥용 데스크톱 앱과 맥·리눅스용 CLI가 먼저 나왔고 윈도우판은 아직 없다.

다른 에이전트와 가장 크게 갈리는 건 공개 범위다. 핵심 엔진과 CLI가 깃허브에 Apache 2.0으로 올라와 있고 작업을 돌리는 반복 구조와 도구, 중간 처리 단계, 화면을 플러그인처럼 갈아 끼울 수 있다. 모델에 보내는 시스템 프롬프트도 템플릿으로 들어 있어서 설정 화면에서 그대로 읽고 고칠 수 있다. 저장소에는 실험 단계 소프트웨어라 기능이 예고 없이 바뀔 수 있다는 안내가 붙어 있다.

{: .interpret }
코드가 열려 있어도 기본 설정은 사카나 API와 Fugu 모델에 묶여 있고 모델 값은 그대로 나간다. 앱이 무료라는 점보다 에이전트가 어떤 지시를 받고 어떤 순서로 일하는지 들여다보고 우리 팀에 맞게 고쳐 볼 수 있다는 점이 이 도구의 쓸모다.

## 설치하고 sakana doctor까지 돌려 본다

맥과 리눅스 모두 같은 설치 스크립트를 쓴다. 저장소 폴더에서 아래 순서대로 하면 된다.

```sh
curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh
sakana login
sakana doctor
sakana
```

1. 설치 스크립트가 `~/.local/bin`에 sakana를 넣고 셸 설정 파일에 그 경로를 더한다.
2. `sakana login`을 치면 브라우저가 열리고 사카나 AI 계정으로 로그인해 API 키를 받아 온다. SSH로 붙은 서버에서는 `sakana login --manual`로 키를 붙여 넣거나 `SAKANA_API_KEY` 환경 변수를 둔다.
3. `sakana doctor`는 설정과 인증, 그리고 이 컴퓨터에서 샌드박스가 제대로 걸리는지를 한 번에 보여 준다.
4. 저장소 폴더에서 `sakana`를 실행하면 대화 화면이 열린다. 지난 세션은 `sakana resume --last`로 다시 열 수 있고 데스크톱 앱과 기록을 같이 쓴다.
{: .steps }

API 키는 맥에서는 키체인에, 리눅스에서는 `~/.sakana/credentials.json`(권한 0600)에 저장된다. CLI는 알아서 업데이트하는데 팀에서 버전을 맞춰 써야 한다면 `SAKANA_DISABLE_AUTOUPDATE=1`로 끈다.

## 회사 코드를 열기 전에 학습 사용부터 끈다

Sakana Code는 질문할 때마다 대화와 함께 관련 파일 내용, 도구 실행 결과를 사카나 API로 보낸다. 사카나 개인정보 처리방침과 API 약관에 따르면 이 입력과 출력은 기본값에서 모델 학습과 개선에 쓰일 수 있고 사람 검토자가 볼 수도 있다. 끄는 곳은 사카나 AI 계정 설정이다. 데스크톱 앱에서는 설정 > 일반 > Data training으로 바로 들어간다.

{: .warning }
학습 사용을 꺼도 그 전에 보낸 내용까지 거둬들이지는 않는다. 회사 저장소는 꺼진 걸 확인한 뒤에 연다. 데이터를 아예 남기지 않는 방식(제로 데이터 보존)이나 특정 나라 안에서만 처리하는 조건은 사카나와 따로 서면 계약을 맺어야 한다.

데스크톱 앱의 사용 데이터 전송은 처음부터 꺼져 있고 CLI는 사용 통계를 보내지 않는다. 답변에 좋아요나 싫어요를 누르면 그 평가는 설정과 상관없이 전송되는데 대화 내용과 파일 이름은 빠진다. 서비스 대상 지역에서 빠진 곳은 유럽경제지역과 영국·스위스라 한국에서는 바로 가입해 쓸 수 있다.

## 권한 모드는 셋, 기본값도 네트워크는 열려 있다

데스크톱 앱은 입력창 아래에서, CLI는 시작할 때 `--permission-mode`로 고른다. CLI 대화 중에는 Shift+Tab으로 Workspace Write와 Read Only를 오갈 수 있다.

| 모드 | 파일 | 셸 명령 |
|---|---|---|
| Read Only | 읽기만 | 네트워크 열림 |
| Workspace Write(기본) | 프로젝트 폴더 안만 고침 | 샌드박스 안, 네트워크 열림 |
| Full Access(`--yolo`) | 컴퓨터 전체 | 샌드박스 없음 |

Workspace Write에서도 `.git/hooks`, `.git/config`, `.cargo/config.toml`, `.sakana`는 파일 도구로 고치지 못한다. 그런데 읽기만 하는 모드에서도 셸 명령이 바깥으로 나가는 건 막지 않는다. 막으려면 `--deny-network`를 붙인다. 이 옵션은 셸 명령만 막고 사카나 모델과의 연결은 그대로 둔다.

리눅스는 한 가지를 더 본다. 커널 6.2 이상이면 기본 보호(Landlock·seccomp)는 늘 걸린다. 하지만 Workspace Write의 보호가 다 걸리게 하려면 bubblewrap(`/usr/bin/bwrap`)이 필요하고 Sakana Code는 이걸 함께 깔아 주지 않는다. 없으면 셸 명령이 `.git/hooks` 같은 곳을 고칠 수 있는 약한 상태로 돌고 시작 화면에 경고가 뜨니 `sakana doctor`에서 확인하고 배포판 패키지로 먼저 깐다.

스크립트나 CI에서 `sakana exec`(또는 `-p`)로 한 번만 돌릴 때는 저장소 지침을 묻지 않고 읽어 들인다. 남이 올린 PR을 돌릴 거라면 민감한 키가 없고 네트워크가 막힌 격리 러너에서만 돌린다.

```mermaid
flowchart TD
  A[새 작업] --> B{남이 쓴 코드?}
  B -- 예 --> C[격리 러너·읽기만]
  B -- 아니오 --> D{리눅스?}
  D -- 예 --> E[bwrap 설치 확인]
  D -- 아니오 --> F[Workspace Write]
  E --> F
  F --> G{외부 접속 필요?}
  G -- 아니오 --> H[네트워크 차단]
  G -- 예 --> I[네트워크 유지]
```

## 쓰던 AGENTS.md와 스킬을 그대로 읽는다

Sakana Code는 프로젝트 폴더의 `AGENTS.md`를 저절로 읽고 여러 에이전트가 같이 쓰는 스킬 폴더 `.agents/skills`도 찾아 쓴다. Codex처럼 AGENTS.md를 쓰는 에이전트와 함께 굴리던 저장소라면 지침을 새로 쓰지 않고 같은 일을 맡겨 볼 수 있다. 같은 이름 스킬이 겹치면 프로젝트 스킬이 사용자 스킬보다 먼저고 같은 범위 안에서는 `.agents/skills`가 `.sakana/skills`보다 먼저다.

사용자 폴더의 `~/.agents/skills`도 읽으니 다른 에이전트용으로 만들어 둔 개인 스킬도 옮기지 않고 그대로 불러 쓴다. 세션 기록은 `~/.sakana/sessions/`에 쌓여서 CLI에서 하던 일을 데스크톱 앱에서 이어 갈 수 있다.

## 값은 쓴 만큼, 10달러 크레딧으로 먼저 시험한다

| 100만 토큰당 | fugu-max-v2.0(기본) | fugu-max-v1.0 |
|---|---|---|
| 입력 | $1.00 | $2.00 |
| 출력 | $4.50 | $6.00 |
| 캐시된 입력 | $0.10 | $0.25 |

예전 모델을 고르면 오히려 비싸니 기본값을 그대로 쓰면 된다. 입력 500만 토큰과 출력 100만 토큰을 쓰면 9.5달러로 아래 크레딧 안에서 끝난다. 사카나는 Terminal-Bench 4.0과 DeepSWE 등에서 Fugu Max v2가 GPT-6.2 Astra, Gemini 4 Neon, Claude Fable 5.2보다 점수가 높았다고 발표했다. 회사가 직접 낸 수치라 내 저장소에 맡겨 보는 쪽이 정확하다.

CLI는 웹 검색 도구가 기본으로 켜져 있고 웹 검색과 웹 페이지 읽기에는 한 번에 $0.007이 붙는다. 저장소 안에서 끝나는 일이라면 `--no-web-search`로 그 회차만 끄거나 설정 파일에서 기본값을 끈다.

```toml
# ~/.sakana/config.toml
[runtime.client]
web_search = false
```

크레딧 10달러는 12월 15일부터 2027년 1월 31일 23시 59분(일본 시간, 한국과 같다)까지 Sakana Code에서 사카나 API 플랫폼 계정으로 로그인하면 계정당 한 번 받는다. 새 계정과 기존 계정 모두 되고 선착순 5,000 계정이 차면 기간 중이라도 끝난다.

크레딧은 받은 날부터 한 달 안에 써야 하니 받는 날 지난주에 다른 에이전트로 끝낸 작업 하나를 골라 보자. 그 작업 직전 커밋에서 브랜치를 새로 따 같은 AGENTS.md로 `sakana exec --json`에 맡기면 도구 호출과 토큰 사용량이 한 줄씩 찍혀 나온다. 결과물과 토큰 수를 예전 작업과 나란히 놓으면 갈아탈지 말지를 숫자로 정할 수 있다.

<details markdown="1">
<summary>출처 6곳</summary>

- Sakana AI, 「Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents」(2026-12-15): [sakana.ai](https://sakana.ai/sakana-code-release/)
- Sakana Code 제품 페이지(지원 환경, 권한 모드, 설치, 출시 크레딧 조건): [sakana.ai/code](https://sakana.ai/code/)
- SakanaAI/SakanaCode 저장소 README·User Guide(로그인, 권한 모드, 샌드박스, 헤드리스 실행, AGENTS.md·스킬 경로, 설정 파일): [README](https://github.com/SakanaAI/SakanaCode), [USER_GUIDE.md](https://github.com/SakanaAI/SakanaCode/blob/main/docs/USER_GUIDE.md)
- Sakana Code Privacy Policy(모델 요청의 학습 사용, Data training 설정, 사용 데이터): [PRIVACY_POLICY.md](https://github.com/SakanaAI/SakanaCode/blob/main/PRIVACY_POLICY.md)
- Sakana API Platform 요금(Fugu Max v2·v1.0, web_search·web_fetch): [console.sakana.ai/pricing](https://console.sakana.ai/pricing)
- Sakana API 이용약관(학습 사용과 옵트아웃, 서면 계약 조건, 서비스 대상 지역): [console.sakana.ai/terms-of-service](https://console.sakana.ai/terms-of-service)

</details>
