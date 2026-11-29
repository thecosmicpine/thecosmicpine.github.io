---
layout: post
title: "VS Code 1.148 바뀐 점, 에이전트 작업 중 절전 막기와 설정 없이 Dev Container 띄우는 법"
date: 2026-11-29 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["VSCode", "AI에이전트", "DevContainer", "코딩에이전트", "워크트리"]
permalink: /posts/2026-11-29-vscode-1-148-agent-keep-awake-dev-container/
description: "11월 25일 나온 VS Code 1.148로 에이전트가 일하는 동안 컴퓨터 잠자기를 막고, 설정 파일 없이 Dev Container를 만들어 맡기고, 쌓인 워크트리를 정리하는 법과 켜야 할 설정·지워지는 파일을 정리했다."
image: /assets/img/posts/2026-11-29-vscode-1-148-agent-keep-awake-dev-container.png
mermaid: true
---

![VS Code 1.148 릴리스 노트의 제목과 출시일, Remote Environments 편집기에서 Dev Containers 묶음과 Create Dev Container 버튼이 보이는 화면](/assets/img/posts/2026-11-29-vscode-1-148-agent-keep-awake-dev-container.png)

퇴근 전에 코딩 에이전트에게 긴 작업을 맡기고 자리를 뜨면, 그사이 컴퓨터가 유휴 상태로 잠들어 작업이 중간에 멈출 수 있다. 11월 25일 나온 VS Code 1.148은 이 빈틈을 막는 설정과 함께, 작업마다 따로 쓰는 리눅스 컨테이너와 쌓인 워크트리 정리 기능을 넣었다. 이 글을 읽으면 에이전트를 자리 비운 사이에도 돌게 두는 설정을 고르고, 폴더·워크트리·컨테이너 중 어디에 일을 맡길지, 정리 버튼을 누르기 전에 무엇을 챙길지 판단할 수 있다.

{: .summary }
> - `sessions.keepAwakeWhileWorking`(미리보기)이 에이전트가 일하는 동안 **잠자기를 막는다**. 기본값은 **전원 연결 중에만**이고, 마지막 작업이 끝나고 2분 뒤 풀린다.
> - 실험 기능 **Create Dev Container**는 프로젝트 설정 파일 없이 **우분투 컨테이너**를 만들어 세션을 돌린다. 그 호스트에 **Docker**가 돌고 있어야 한다.
> - **워크트리 정리**는 변경을 브랜치에 커밋한 뒤 폴더를 지운다. `.gitignore`에 걸린 `.env` 같은 파일은 **같이 지워지니** 먼저 복사한다.

## 에이전트가 일하는 동안 컴퓨터가 잠들지 않게 하기

VS Code의 에이전트 세션은 편집기 창이 아니라 Agent Host라는 별도 프로세스가 돌린다. 그래서 창을 닫아도 세션은 이어지지만, 그 기계가 잠들면 작업도 같이 선다. 새 설정 `sessions.keepAwakeWhileWorking`은 에이전트 채팅이 돌아가는 동안 그 기계의 유휴 잠자기를 막고, 창을 닫은 뒤에도 유지된다.

| 값 | 동작 |
|---|---|
| `whenPluggedIn` (기본값) | 전원이 연결돼 있을 때만 잠자기를 막는다 |
| `always` | 배터리로 돌 때도 막는다 |
| `never` | 막지 않는다 |

이 설정은 화면을 보는 쪽이 아니라 에이전트가 실제로 도는 기계(호스트)에 걸어야 한다. 원격 서버에서 에이전트를 돌린다면 그 서버 쪽 설정이다. 리눅스 데스크톱은 전원 연결 여부를 알아내지 못해 기본값으로는 잠자기를 막지 못하고, 그 경우 `always`로 바꿔야 한다. 막는 것은 유휴 잠자기뿐이라 화면은 꺼질 수 있고, 사용자가 직접 잠자기를 고르는 것까지 막지는 않는다.

## 설정 파일 없이 Dev Container를 만들어 맡기기

에이전트가 패키지를 깔고 지우는 일을 내 컴퓨터에 바로 하게 두기 꺼려질 때 쓰는 기능이다. 1.148의 Create Dev Container는 프로젝트에 Dev Container 설정이 없어도 안에 Agent Host가 들어 있는 우분투 컨테이너를 하나 만든다. 작업 파일은 Docker 볼륨에 저장되고, 이 컴퓨터나 Docker가 있는 SSH 호스트·WSL 배포판·Dev Tunnel에 만들 수 있다.

1. 설정에서 `chat.agentHost.devContainer.environments.enabled`를 켠다(기본 꺼짐). `chat.agentHost.devContainer.enabled`와 `chat.remoteAgentHostsEnabled`도 켜져 있어야 하는데, 둘 다 기본으로 켜져 있다.
2. Agents 창의 Remote Environments 편집기에서 연결된 호스트 줄의 More Actions > Create Dev Container를 고른다.
3. 이 컴퓨터에 만들려면 Filter > Group By > Type으로 묶은 뒤 Dev Containers 묶음의 Create Dev Container를 누른다.
4. 새 세션의 Environment 선택 목록에서 만든 컨테이너를 고르고 일을 맡긴다.
{: .steps }

`chat.agentHost.devContainer.handoff.enabled`까지 켜면 순서가 거꾸로도 된다. 진행 중인 세션에서 "격리된 환경에서 시험해 봐"라고 하면, 에이전트가 그 세션이 도는 호스트에 컨테이너를 만들고 그 안의 새 세션에서 일을 이어 간 뒤 결과를 알려 준다. 최신 파이썬으로 코드를 돌려 보는 일처럼 내 환경을 건드리기 싫은 시험에 맞는다.

{: .warning }
Remote Environments의 Delete Dev Container는 컨테이너와 Docker 볼륨을 함께 지운다. 작업 파일도 볼륨 안에 있으니, 남길 결과는 지우기 전에 원격 저장소에 올리거나 다른 곳으로 옮긴다.

## 폴더·워크트리·컨테이너, 어디에 맡길까

에이전트에게 일을 줄 때 고르는 자리는 셋이다. 현재 폴더는 커밋하지 않은 수정까지 그대로 보고 바로 고친다. 새 워크트리는 기준 브랜치의 커밋된 파일에서 따로 브랜치를 따서 시작하니, 필요한 코드는 먼저 커밋해 둬야 한다. Dev Container 세션은 컨테이너 안 작업 공간을 그대로 쓰기 때문에 새 워크트리 선택지가 없다.

```mermaid
flowchart TD
  A[에이전트에 맡길 일] --> B{고치던 파일 필요?}
  B -- 예 --> C[현재 폴더]
  B -- 아니오 --> D{도구 설치·시험?}
  D -- 예 --> E[Dev Container]
  D -- 아니오 --> F[새 워크트리]
```

워크트리를 여러 개 돌리면 디스크가 금방 찬다. Agents 창에서만 열리던 워크트리 정리 화면을 1.148부터는 명령 팔레트의 Chat: Open Worktree Cleanup이나 Chat 보기 메뉴에서도 열고, 연결된 원격 호스트의 워크트리도 같은 화면에서 지운다. 정리하면 세션을 끝난 것으로 표시하고, 추적되지 않던 새 파일까지 포함한 변경을 각 브랜치에 커밋한 뒤 폴더를 지운다. 브랜치와 대화 기록은 남아서 세션을 되살리면 워크트리가 다시 만들어지고, 다른 세션이 쓰는 워크트리는 건드리지 않는다.

{: .warning }
`.gitignore`에 걸린 파일은 커밋되지 않고 폴더와 함께 지워진다. `.env`, 로컬 설정 파일처럼 다시 만들기 번거로운 것은 Clean Up을 누르기 전에 복사해 둔다. 원격 호스트는 경로가 같아도 기계가 다를 수 있으니 확인 창에서 호스트 이름까지 본다.

## sudo 비밀번호는 채팅으로, 샌드박스는 호스트마다

Copilot 하네스 세션은 기본으로 대화형 터미널 없이 명령을 돌려서, 비밀번호를 묻는 `sudo`, `ssh`, `git` 명령이 그대로 실패했다. 1.148에서는 `sudo -A`, `ssh`, `git`이 비밀번호·암호 문구·확인을 물으면 채팅에 질문으로 뜨고, 입력한 값은 그 프로그램에만 가고 모델에는 보내지지 않는다. 아무도 답할 수 없는 Autopilot 실행에서는 그 요청이 취소되고, 이 동작을 끄려면 `chat.agentHost.copilot.shellAuthentication.enabled`를 `false`로 둔다.

실험 기능인 샌드박스 프로필(`chat.agent.sandbox.profiles.enabled`)은 샌드박스 설정 묶음에 이름을 붙여 원격 호스트마다 다르게 건다. 빌드 서버에는 네트워크를 열고 여럿이 쓰는 기계는 잠가 두는 식이다. Sandbox: Manage Sandbox Profiles 명령으로 만들고 Remote Environments에서 호스트에 붙이며, 지정은 원격 쪽에 저장돼 어느 기기로 접속하든 같은 프로필이 걸린다. 회사가 정한 샌드박스 정책은 그대로 우선하고, 원격의 VS Code Server가 최신이어야 한다.

다만 터미널 샌드박스를 켜는 VS Code 설정은 Copilot 하네스에만 걸린다. 같은 창에서 Claude 하네스를 고르면 Claude 자체 실행 설정을 따르고, 권한 모드는 도구 승인만 정할 뿐 명령이 샌드박스 안에서 돈다는 뜻이 아니다. 실험 단계인 Codex 직접 연동은 승인 프리셋이 샌드박스까지 정하고, Full Access를 고르면 제한과 승인 요청이 함께 빠진다.

{: .interpret }
에이전트 하네스를 고르는 일이 사실상 격리 수준을 고르는 일이 됐다. 하네스를 바꿀 때는 권한 모드보다 그 하네스에서 샌드박스가 실제로 켜졌는지를 먼저 보는 편이 안전하다.

이번에 나온 설정을 한곳에 모으면 다음과 같다. 비밀번호 입력은 Copilot 하네스 세션에만 적용되고, 예전 Local 하네스는 2027년 2월 제거될 예정이다.

| 기능 | 설정 | 상태 |
|---|---|---|
| 작업 중 잠자기 막기 | `sessions.keepAwakeWhileWorking` | 미리보기, 기본 `whenPluggedIn` |
| Dev Container 만들기 | `chat.agentHost.devContainer.environments.enabled` | 실험, 기본 꺼짐 |
| 에이전트가 컨테이너로 넘기기 | `chat.agentHost.devContainer.handoff.enabled` | 실험, 기본 꺼짐 |
| 호스트별 샌드박스 프로필 | `chat.agent.sandbox.profiles.enabled` | 실험 |
| 명령 비밀번호 채팅 입력 | `chat.agentHost.copilot.shellAuthentication.enabled` | 기본 켜짐, 끄려면 `false` |

밤새 돌릴 일이라면 노트북을 깨워 두는 대신 늘 켜져 있는 서버에 Agent Host를 두고 노트북은 화면으로만 쓰는 방법도 있다. 이번 버전이 원격 환경 편집기를 다시 짜고 연결 실패 진단 화면을 붙인 것도 에이전트를 내 책상 밖 기계로 옮기는 쪽으로 읽힌다.

<details markdown="1">
<summary>출처 6곳</summary>

- Visual Studio Code, 「Visual Studio Code 1.148」 릴리스 노트(2026-11-25): [code.visualstudio.com](https://code.visualstudio.com/updates/v1_148)
- Visual Studio Code Docs, 「AI settings reference」: [code.visualstudio.com](https://code.visualstudio.com/docs/agents/reference/ai-settings)
- Visual Studio Code Docs, 「Agent Host architecture」: [code.visualstudio.com](https://code.visualstudio.com/docs/agents/concepts/agent-host)
- Visual Studio Code Docs, 「Run and manage remote agent sessions」: [code.visualstudio.com](https://code.visualstudio.com/docs/agents/run/remote-agent-sessions)
- Visual Studio Code Docs, 「Work with agents in worktrees」: [code.visualstudio.com](https://code.visualstudio.com/docs/agents/run/worktrees)
- Visual Studio Code Docs, 「Sandbox Copilot agent sessions」: [code.visualstudio.com](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)

</details>
