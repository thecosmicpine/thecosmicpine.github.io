---
layout: post
title: "구글 안티그래비티 모바일 앱 쓰는 법, 폰에서 AI 코딩 맡길 때 Remote Agents와 Remote Control 차이"
date: 2026-12-31 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["안티그래비티", "구글AI", "코딩에이전트", "원격개발", "제미나이"]
permalink: /posts/2026-12-31-antigravity-mobile-remote-agents-remote-control/
description: "구글 안티그래비티 모바일 앱에서 클라우드로 도는 Remote Agents와 내 PC를 조종하는 Remote Control 중 무엇을 쓸지, 첫 작업 전에 Turbo 권한을 어떻게 바꿀지 정할 수 있다."
image: /assets/img/posts/2026-12-31-antigravity-mobile-remote-agents-remote-control.png
mermaid: true
---

코딩 에이전트에게 일을 시켜 놓고 자리를 비웠는데, 돌아와 보니 명령 하나를 승인해 달라며 내내 멈춰 있을 때가 있다. 구글이 12월 21일 안드로이드와 iOS로 낸 안티그래비티(Antigravity) 앱은 이럴 때 폰으로 알림을 받아 바로 승인하게 해 준다. PC를 꺼 둔 채 폰에서 새 작업을 시작할 수도 있다. 이 글을 읽으면 두 가지 원격 방식 중 내 작업에 맞는 쪽을 고르고, 첫 작업을 보내기 전에 권한을 어떻게 맞출지 정할 수 있다.

{: .summary }
> - **Remote Agents**는 구글 클라우드에서 돌아 PC가 꺼져 있어도 되고, **Remote Control**은 켜져 있는 내 PC를 폰으로 조종한다.
> - 둘 다 **무료 요금제**부터 쓸 수 있다. 폰은 **안드로이드 14** 또는 **iOS 26** 이상이어야 한다.
> - Remote Agents의 기본 권한은 묻지 않고 실행하는 **Turbo**다. 저장소를 연결하기 전에 **Settings > Permissions**부터 본다.

## 코드가 어디 있느냐로 고른다

앱 첫 화면에는 돌고 있는 작업이 상태별로 모이고, 내 답을 기다리는 작업은 Needs you 필터로 따로 볼 수 있다. 새 작업을 보낼 때는 입력창의 기기 선택에서 실행할 곳을 고른다. Remote를 고르면 구글이 관리하는 격리된 클라우드에서, 내 컴퓨터 이름을 고르면 그 컴퓨터에서 돈다.

| | Remote Agents | Remote Control |
|---|---|---|
| 도는 곳 | 구글 클라우드 | 내 PC나 서버 |
| PC 전원 | 꺼져 있어도 됨 | 켜져 있고 온라인이어야 함 |
| 읽는 파일 | 깃허브 저장소, 드라이브, 올린 파일 | 내 폴더와 커밋 안 한 수정분 |
| 기본 권한 | Turbo | PC에 정해 둔 설정 |

깃허브에 올라가 있고 테스트까지 클라우드에서 돌릴 수 있는 일이면 Remote Agents가 편하다. 사내망 DB에 붙어야 하거나 아직 커밋하지 않은 코드를 이어서 고칠 때는 Remote Control을 쓴다.

```mermaid
flowchart TD
  A[폰에서 맡길 일] --> B{깃허브에 다 있나?}
  B -- 아니다 --> C[Remote Control]
  B -- 그렇다 --> D{내 PC 도구가 필요?}
  D -- 필요하다 --> C
  D -- 필요 없다 --> E[Remote Agents]
```

## PC 없이 시작하기: Remote Agents

개인 구글 계정으로 로그인하면 폰만으로 첫 작업을 보낼 수 있다.

1. 구글 플레이나 앱스토어에서 Google Antigravity를 받아 로그인하고 알림을 켠다.
2. **Settings > Permissions**에서 Remote의 기본 권한을 **Request review**로 바꾼다.
3. 첫 화면 아래 입력창을 누르고 기기가 **Remote**인지 확인한다.
4. 프로젝트 선택에서 깃허브를 연결해 저장소와 브랜치를 고른다. 저장소 없이 시작해도 된다.
5. 할 일과 끝났다고 볼 기준을 적어 보낸다. 파일이나 사진은 10개까지, 하나에 8MiB까지 붙일 수 있다.
{: .steps }

원격 대화는 매번 새 환경에서 시작한다. 패키지 설치가 필요한 저장소라면 `/env-setup`을 한 번 실행해 두는 게 좋다. 에이전트가 설치 명령을 확인해 저장소의 `.agents/environment.json`이나 프로젝트 설정 스크립트로 저장하고, 다음 대화부터는 그 설정이 자동으로 돈다.

API 키는 이 파일에 적지 않는다. PC의 앱이나 웹에서 **Settings > Environments**로 들어가 Network secrets에 넣으면, 키가 클라우드 환경 안에 드러나지 않고 허용한 주소로 나가는 요청에만 붙는다. 바로 옆의 환경 변수는 에이전트가 실행하는 코드도 읽을 수 있으니 구분해서 쓴다.

## 하던 작업 이어받기: Remote Control

데스크톱 앱에서는 **Settings > Environments > Remote Control**의 **Enable Remote Control**을 켜고, 옆에 뜨는 QR코드를 폰 앱의 스캐너로 찍는다. PC와 폰은 같은 구글 계정이어야 한다. 폰에서 PC에 붙을 때는 지문·얼굴 인식이나 화면 잠금을 거치는데, 이 잠금은 처음부터 켜져 있다.

터미널에서 쓴다면 방법이 둘이다.

```sh
# 열려 있는 agy 대화 하나만 잠깐 연결
/remote-control

# 컴퓨터를 백그라운드에서 계속 연결
agy remote-control start --name "my-workstation"
agy remote-control status
```

앞의 것은 대화를 끝내거나 터미널을 닫으면 연결도 끊긴다. 뒤의 것은 터미널이 없어도 살아 있고 `agy remote-control stop`으로 끈다. 다만 맥에서는 로그인해야 시작되고 로그아웃하면 멈춘다. 리눅스는 부팅할 때 바로 뜨고, 윈도우도 그렇게 하려면 관리자 권한 창에서 등록해야 한다.

폰 연결이 끊겨도 PC에서 돌던 작업은 PC가 인터넷에 붙어 있는 한 계속된다. 작업이 도는 동안에는 안티그래비티가 PC의 절전도 막아 준다. 문제는 작업이 끝난 뒤다. PC가 잠들면 폰에서 다음 일을 시킬 수 없으니 외출 전에 절전 설정을 봐 둔다.

## 첫 작업 전에 권한과 데이터 설정을 본다

데스크톱 앱의 기본값은 민감한 작업 전에 묻는 Request Review인데, Remote Agents의 기본값은 모든 명령을 묻지 않고 실행하는 Turbo다. PC에서 쓰던 감각으로 폰에서 보내면 승인 알림 없이 끝까지 달릴 수 있다. Request review로 바꾸면 클라우드 안에서 명령은 돌리되 민감한 작업 앞에서는 멈춘다. 중간 단계인 Auto는 Remote Agents에서 아직 고를 수 없다.

{: .interpret }
Remote Agents는 격리된 클라우드에서 돌아서 Turbo라도 내 PC의 파일을 직접 건드리지는 않는다. 조심할 곳은 클라우드 밖으로 이어진 연결이다. 깃허브나 지메일 플러그인을 붙였다면 그 계정에서 할 수 있는 일까지 맡긴 셈이다. 새로 만든 연습용 저장소는 Turbo로, 실제 서비스 저장소는 Request review로 나누면 무난하다.

{: .warning }
개인 계정에서 텔레메트리가 켜져 있으면 대화 내용이 구글 제품과 머신러닝 기술 개선에 쓰이고, 구글 직원과 계약자가 볼 수 있다. 앱의 **Settings > Data & privacy**에서 **Enable telemetry**를 끌 수 있다. 약관도 기밀 정보는 넣지 말라고 안내하니, 회사 코드는 이 설정을 끄더라도 회사 규정부터 확인한다.

회사 계정은 조건이 더 붙는다. Gemini Team이나 워크스페이스 종량제 계정은 관리자가 원격 기능을 켜 줘야 하고, 켜더라도 Remote Agents에 깃허브 저장소를 연결할 수는 없다. Gemini Enterprise 계정은 모바일 앱을 쓰지 못한다.

## 폰에서는 승인까지, 꼼꼼한 리뷰는 PC에서

폰에서도 바뀐 코드를 줄 단위로 보고, 에이전트가 띄운 localhost 화면을 열어 볼 수 있다. 명령마다 한 번만 허용할지, 이 대화 동안 허용할지, 거절하면서 다른 지시를 줄지도 고른다. 대신 파일 트리와 터미널, Git 화면은 없고 코드 줄에 바로 의견을 다는 것도 데스크톱 앱에서만 된다. 고칠 곳이 보이면 말로 다시 시켜야 한다.

사용량도 감안해야 한다. 무료와 AI Plus는 한도가 일주일마다 새로 채워지고 모델은 헬륨과 하이드로젠을 쓴다. 유료 AI Pro와 Ultra는 5시간마다 채워지되 주간 상한이 따로 있다. 복잡한 일일수록 한도를 많이 쓰므로 무료로 시험한다면 테스트 하나 고치기처럼 끝이 분명한 일이 알맞다. 두 모델의 차이는 [헬륨으로 옮기는 법](/posts/2026-12-20-gemini-helium-migrate-from-hydrogen/)에 정리해 두었다.

폰으로 일을 맡기면 작은 화면으로 결과를 판단해야 한다. 그래서 지시문 끝에 "어떤 테스트가 통과하면 끝"이라고 한 줄 적어 두면, 코드를 다 읽지 않고도 승인할지 PC 앞에 앉을 때까지 미룰지 정하기 쉬워진다.

<details markdown="1">
<summary>출처 9곳</summary>

- Google Antigravity Blog, 「Introducing Google Antigravity on Android and iOS」(2026-12-21): [antigravity.google](https://antigravity.google/blog/antigravity-mobile/)
- Google Antigravity Docs, 「Antigravity Mobile overview」: [antigravity.google](https://antigravity.google/docs/mobile/overview/)
- Google Antigravity Docs, 「Get started with Antigravity Mobile」: [antigravity.google](https://antigravity.google/docs/mobile/getting-started/)
- Google Antigravity Docs, 「Remote Agents」: [antigravity.google](https://antigravity.google/docs/remote-agents/)
- Google Antigravity Docs, 「Remote Control」: [antigravity.google](https://antigravity.google/docs/remote-control/)
- Google Antigravity Docs, 「Permissions」: [antigravity.google](https://antigravity.google/docs/permissions/)
- Google Antigravity Docs, 「Plans and AI credits」: [antigravity.google](https://antigravity.google/docs/plans/)
- Google Antigravity Docs, 「FAQ」(지원 국가·절전): [antigravity.google](https://antigravity.google/docs/faq/)
- Google Antigravity, 「Terms of Service」: [antigravity.google](https://antigravity.google/terms/)

</details>
