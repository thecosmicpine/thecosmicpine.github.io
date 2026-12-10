---
layout: post
title: "Interoperable Context 뜻, 코딩 에이전트를 바꿔도 지침·스킬을 그대로 쓰게 AGENTS.md·스킬 폴더 정리하는 법"
date: 2026-12-10 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["AI에이전트", "코딩에이전트", "에이전트스킬", "MCP", "상호운용"]
permalink: /posts/2026-12-10-interoperable-context-agents-md-skills/
description: "OpenAI·마이크로소프트·엔비디아·노션이 낸 Interoperable Context 서한이 약속한 것과 빠진 것, 지금 AGENTS.md·SKILL.md·MCP 설정을 어떻게 두면 코딩 에이전트를 바꿔도 다시 만들 일이 줄어드는지 정리했다."
image: /assets/img/posts/2026-12-10-interoperable-context-agents-md-skills.png
mermaid: true
---

Codex를 쓰던 팀이 Claude Code를 같이 들이거나 새 코딩 에이전트를 시험해 보려 하면, 먼저 막히는 건 모델 성능보다 그동안 쌓아 둔 지침 파일과 작업 절차다. 도구마다 읽는 파일 이름과 폴더가 달라 같은 내용을 두세 벌 관리하게 된다. 12월 7일 OpenAI·마이크로소프트·엔비디아·노션 네 회사가 바로 이 문제를 두고 'Interoperable Context(상호운용 가능한 컨텍스트)'라는 공동 서한을 냈다. 이 글을 읽으면 서한이 약속한 범위와 빠진 부분을 구분하고, 오늘 저장소의 지침·스킬·MCP 설정을 어떤 모양으로 두면 에이전트를 바꿀 때 다시 만들 일이 줄어드는지 판단할 수 있다.

{: .summary }
> - **12월 7일** 네 회사가 지침·스킬·지식 베이스를 여러 에이전트가 같이 쓰게 하겠다는 서한을 냈다. 새 규격 이름이나 **일정은 없다**.
> - 출발점으로 든 표준은 **MCP·AGENTS.md·에이전트 스킬·에이전트 플러그인** 넷이다. 대화 기록·메모리·개인화는 플랫폼 안에 남을 수 있다고 적었다.
> - 지금 할 일은 지침을 **AGENTS.md** 하나로, 반복 절차를 표준 칸만 쓴 **SKILL.md** 폴더로 모으는 것이다. Claude Code는 **v2.1.277**부터 CLAUDE.md가 없으면 AGENTS.md를 읽는다.

<div class="stat-row">
  <div class="stat"><b>4곳</b><span>서한 참여 기업(12월 9일 기준)</span></div>
  <div class="stat"><b>6만+</b><span>AGENTS.md를 쓰는 오픈소스 프로젝트</span></div>
  <div class="stat"><b>6칸</b><span>SKILL.md 표준 front matter</span></div>
</div>

## 서한이 약속한 것: 지침·스킬·지식을 특정 도구 밖에서 관리하게 한다

서한은 에이전트의 '컨텍스트'를 일하는 습관과 선호, 믿는 자료, 일하는 방식, 좋은 이메일이 어떤 모양인지 같은 것으로 정의한다. 상호운용 가능한 컨텍스트의 예로는 여러 에이전트가 함께 쓰는 지식 베이스, 한 곳에서 관리해 어느 에이전트에서나 다시 쓰는 플러그인·스킬·지침, 한 에이전트가 만든 문서를 다른 에이전트가 이어 쓰는 경우를 들었다. 엔지니어링팀이 새 코딩 에이전트를 들여도 그 에이전트가 이미 코드베이스 작업법을 아는 상태가 목표다.

약속은 두 갈래다. 표준이 이미 있는 곳에서는 그 표준을 채택하고 넓히며, 없는 곳에서는 함께 만든다. 작업 그룹은 다른 회사의 참여도 받는다.

## 옮겨지지 않는 것: 대화 기록과 메모리, 그리고 빠진 회사

서한은 모든 데이터가 오갈 필요는 없다고 선을 긋는다. 대화 기록, 메모리, 개인화 설정 같은 내부 상태는 에이전트나 플랫폼 안에 비공개로 남을 수 있고, 공급업체는 자사 모델·시스템 정보를 지킬 수 있다고 적었다. ChatGPT가 기억해 둔 내 선호가 다른 에이전트로 넘어가는 일은 이번 서한이 약속한 대상이 아니다.

참여 기업 목록에는 네 곳만 있고 앤트로픽과 구글은 없다. 그래도 서한이 든 표준 가운데 AGENTS.md와 에이전트 스킬은 앤트로픽의 Claude Code가 이미 읽고, 구글의 Jules와 Gemini CLI도 AGENTS.md 지원 도구 목록에 올라 있다.

{: .interpret }
서한은 방향을 밝힌 것이고, 실제로 달라지는 건 각 도구가 어떤 파일을 읽느냐다. 새 규격과 일정이 나오기 전까지는 이미 여러 도구가 읽는 형식으로 맞춰 두는 쪽이 가장 확실한 대비다. 메모리에만 쌓인 선호는 옮겨지지 않으니, 팀이 계속 쓸 규칙이라면 지침 파일에 글로 적어 두는 편이 낫다.

## 지금 쓸 수 있는 표준 셋, 형식은 같아도 두는 곳이 다르다

AGENTS.md는 사람용 README와 따로 빌드·테스트 명령과 코드 규칙을 적는 에이전트용 파일이다. 고치는 파일에서 가장 가까운 AGENTS.md가 우선하고, 채팅에서 직접 준 지시가 그보다 앞선다. 스킬은 `SKILL.md`가 든 폴더 하나이고, 필요하면 `scripts`·`references`·`assets` 폴더를 함께 넣는다. MCP 서버는 같은 서버를 여러 에이전트에 붙일 수 있지만 등록하는 설정 파일은 도구마다 따로다.

| 옮길 것 | 형식 | 도구별 위치 |
|---|---|---|
| 저장소 지침 | `AGENTS.md` | Codex·Cursor·Copilot 등은 저장소 안 `AGENTS.md`를 바로 읽는다. Claude Code는 CLAUDE.md가 없을 때만 바로 읽는다 |
| 반복 작업 절차 | `SKILL.md` 폴더 | Codex `.agents/skills/`, Claude Code `.claude/skills/` |
| 외부 도구 연결 | MCP 서버 | Codex `.codex/config.toml`(신뢰한 프로젝트만), Claude Code `.mcp.json` |

서한이 넷째로 든 에이전트 플러그인은 스킬과 MCP 서버를 한 꾸러미로 묶어 나눠 주는 방식이다. ChatGPT와 Codex는 플러그인 목록 하나를 같이 쓴다.

## AGENTS.md와 CLAUDE.md를 한 저장소에 함께 두는 법

Claude Code는 v2.1.277부터 작업 폴더나 그 위에 `CLAUDE.md`, `.claude/CLAUDE.md`, `CLAUDE.local.md`가 하나도 없으면 AGENTS.md를 읽는다. 하나라도 있으면 그 파일만 읽으니, CLAUDE.md를 이미 쓰는 저장소는 그 안에서 AGENTS.md를 가져오게 해야 한다. v2.1.276 이하에서 올린 직후 첫 세션은 AGENTS.md를 못 읽을 수 있고, 다음 세션부터 읽는다.

```mermaid
flowchart TD
  A{CLAUDE.md 있나} -- 없다 --> B[AGENTS.md만 둔다]
  A -- 있다 --> C{Claude 전용 지침}
  C -- 있다 --> D[맨 위 가져오기 줄]
  C -- 없다 --> E[링크로 바꾼다]
```

Claude 전용 지침이 있으면 CLAUDE.md 맨 위에 가져오기 줄을 두고 그 아래에 Claude 몫만 남긴다.

```markdown
@AGENTS.md

## Claude Code

src/billing/ 아래를 고칠 때는 plan 모드로 시작한다.
```

Claude 전용 지침이 없으면 `ln -s AGENTS.md CLAUDE.md`로 링크를 걸어도 된다. 이때 Claude가 지침을 고치려 하면 링크가 아니라 원본인 AGENTS.md를 고치게 된다.

## 스킬 폴더 한 벌로 Codex와 Claude Code를 같이 쓰는 법

Codex는 작업 폴더부터 저장소 루트까지 올라가며 `.agents/skills`를 훑고, Claude Code는 `.claude/skills/<이름>/SKILL.md`를 읽는다. Claude Code는 이 자리에 다른 폴더를 가리키는 심볼릭 링크를 둬도 대상의 SKILL.md를 읽는다. 그래서 정본을 `.agents/skills`에 두고 Claude Code 쪽은 링크로 이으면 한 벌만 고치면 된다.

1. 저장소 루트에 `AGENTS.md`를 만들고 빌드·테스트 명령과 코드 규칙을 옮긴다
2. 이미 있는 `CLAUDE.md`는 맨 위를 `@AGENTS.md`로 바꾸고 Claude 전용 내용만 남긴다
3. 반복 절차는 `.agents/skills/<이름>/SKILL.md`로 만들고 `name`·`description`을 채운다
4. `mkdir -p .claude/skills && ln -s ../../.agents/skills/<이름> .claude/skills/<이름>`으로 Claude Code에 잇는다
5. MCP 서버는 `.mcp.json`과 `.codex/config.toml`에 같은 주소로 각각 등록한다
{: .steps }

```markdown
---
name: release-notes
description: 지난 태그 이후 커밋을 모아 릴리스 노트 초안을 쓴다. 릴리스 준비나 변경 내역 정리를 요청받을 때 쓴다.
---

1. 마지막 태그 이후 커밋을 git log로 모은다.
2. 기능·수정·내부 변경으로 나눠 한 줄씩 적는다.
```

`description`에는 무엇을 하는지와 언제 쓰는지를 함께 적는다. 에이전트는 이 설명을 보고 스킬을 꺼낼지 정하기 때문이다.

{: .note }
front matter는 표준 여섯 칸(`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`)만 쓴다. Claude Code 전용 칸(예: `argument-hint`)이 든 스킬은 claude.ai 업로드나 Skills API에서 무시되지 않고 오류로 막힌다. `name`은 소문자·숫자·하이픈 64자 안이고 폴더 이름과 같아야 한다.

새 코딩 에이전트를 고를 때 성능 표 다음에 볼 항목이 하나 늘었다. 우리 저장소의 AGENTS.md와 스킬 폴더를 손대지 않고 그대로 읽는지다.

<details markdown="1">
<summary>출처 10곳</summary>

- Interoperable Context, 공동 서한(2026-12-07 갱신, 참여 기업 목록): [interoperable-context.org](https://interoperable-context.org)
- Interoperable Context, 서한 한국어판: [interoperable-context.org](https://interoperable-context.org/ko/letter)
- AGENTS.md 공식 사이트(지원 도구, 우선순위): [agents.md](https://agents.md/)
- Agent Skills, 「Specification」: [agentskills.io](https://agentskills.io/specification)
- Claude Code 문서, 「How Claude remembers your project」(AGENTS.md 읽는 조건): [code.claude.com](https://code.claude.com/docs/en/memory)
- Claude Code 문서, 「Extend Claude with skills」: [code.claude.com](https://code.claude.com/docs/en/skills)
- Claude Code 문서, 「Connect Claude Code to tools via MCP」: [code.claude.com](https://code.claude.com/docs/en/mcp)
- OpenAI Codex 문서, 「Build skills」: [developers.openai.com](https://developers.openai.com/codex/skills)
- OpenAI Codex 문서, 「Model Context Protocol」: [developers.openai.com](https://developers.openai.com/codex/mcp)
- OpenAI Codex 문서, 「Plugins」: [developers.openai.com](https://developers.openai.com/codex/plugins)

</details>
