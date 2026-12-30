---
layout: post
title: "클로드 데스크톱 숨은 기기 검사(Umber Finch) 확인하는 법, 내 PC에서 돌았는지 보는 파일과 업데이트할 버전"
date: 2026-12-30 11:50:00 +0900
categories: ["Claude"]
tags: ["클로드데스크톱", "UmberFinch", "개인정보", "Anthropic", "보안점검"]
permalink: /posts/2026-12-30-claude-desktop-umber-finch-check/
description: "클로드 데스크톱에서 12월에 돌아간 숨은 기기 검사가 내 계정에도 해당되는지, 파일 이름과 로그 한 줄로 어디까지 진행됐는지 확인하는 법과 올려야 할 버전을 알 수 있다."
image: /assets/img/posts/2026-12-30-claude-desktop-umber-finch-check.png
mermaid: true
---

매일 켜 두는 업무용 앱에 사용자에게 알리지 않은 검사 기능이 들어 있었다면 두 가지가 궁금해진다. 내 컴퓨터에서도 돌았는지, 지금은 빠졌는지다. 12월 말 클로드 데스크톱에서 실제로 그런 일이 있었다. 이 글을 읽으면 내 계정이 대상이었을지 가려내고, 폴더와 로그를 열어 검사가 어디까지 진행됐는지 확인할 수 있다.

{: .summary }
> - 대상은 Free·Pro·Max·Ultra 계정의 **10% 미만**이었다. Team·Enterprise 계정에서는 돌지 않았다.
> - **umber-finch.json** 파일만 있으면 서버에 허가를 물어본 단계다. 정보가 나갔다는 뜻은 아니다.
> - 검사는 이미 꺼졌다. 남은 코드까지 지우려면 기본 설정 기준 **20.3155.2** 이상으로 올린다.

## 가짜 계정을 잡으려던 시험이 알림 없이 들어갔다

Umber Finch는 클로드 데스크톱 안에 암호화된 채 들어 있던 모듈이다. 로그인한 뒤 Anthropic 서버가 열쇠를 보내면 풀려서 컴퓨터 정보를 모아 보냈다. 외부 개발자들이 앱을 뜯어 내용을 공개하면서 알려졌다.

Anthropic의 애디 오스마니는 12월 27일(미국 시간) X에서 이 기능을 인정했다. 계정을 대량으로 만들거나 클로드 접속 권한을 되파는 사람을 잡으려던 시험이라고 했다. 이어진 답글에서는 자신은 이 작업에 참여하지 않았고 알게 된 날 끄자고 했다고 적었다.

부정 이용을 막으려고 기기 정보를 보는 일은 결제 서비스에서도 흔하다. 비판은 암호화된 모듈을 미리 알리지 않고 넣었다는 데 모였다. Anthropic도 뒤이어 올린 안내에서 코드가 시험에 필요한 것보다 넓었고, 실제로 모으지 않은 정보까지 접근할 수 있는 구조였다고 인정했다.

## 읽을 수 있던 것과 모았다고 밝힌 것은 다르다

<div class="stat-row">
  <div class="stat"><b>136개</b><span>개발자가 윈도우에서 모듈을 따로 돌렸을 때 나온 보고서 항목</span></div>
  <div class="stat"><b>26개</b><span>공개된 실제 접속 기록 한 건에서 서버가 요청한 항목</span></div>
</div>

온라인에서 많이 퍼진 136개는 이 모듈이 알아낼 수 있는 범위에 가깝다. 실제 사용자 컴퓨터에서 136개가 모두 전송됐다는 기록은 나오지 않았다. Anthropic이 모았다고 밝힌 항목은 아래와 같고 기기마다 조금씩 다르다.

| 종류 | 모은 정보 |
|---|---|
| 기기 식별값 | 기기 ID, 일련번호, 보안 칩(TPM) 공개키 |
| 하드웨어 | 프로세서, 메모리, 그래픽카드, 디스크 모델 |
| 보안 상태 | 운영체제 버전, 디스크 암호화, 백신 |
| 네트워크·지역 | VPN·프록시 사용 여부, 시간대, 언어, 국가 |
| 사용 환경 | 원격 접속 여부, 회사·학교 관리 여부, 기기 위장 도구 |

기기 식별값은 앱이 만든 공개키 하나를 빼고 컴퓨터에서 알아볼 수 없는 값으로 바꾼 뒤(해시) 보냈다고 한다. 대화와 문서, 입력한 글은 읽지 않았고 모은 정보는 법으로 보관해야 하는 경우가 아니면 지우는 중이라고 밝혔다. 삭제가 끝나는 날짜는 안내에 없다.

## 계정 종류를 먼저 보고 파일을 찾는다

```mermaid
flowchart TD
  A[로그인한 계정은?] -- 팀·기업용 --> B[대상 아님]
  A -- 개인 요금제 --> C{기록 파일이 있나?}
  C -- 있다 --> D[아래 표로 단계 확인]
  C -- 없다 --> E[로그까지 확인]
```

회사 컴퓨터라도 개인 요금제 계정으로 로그인했다면 대상이었을 수 있다. 기간은 12월 15일부터 27일까지다. 그동안 개인 계정으로 클로드 데스크톱을 썼다면 기록이 남았는지 찾아본다.

맥에서는 터미널을 열고 이렇게 친다.

```bash
ls ~/Library/Application\ Support/Claude | grep umber-finch
zgrep -h "\[umber-finch\]" ~/Library/Logs/Claude/*.log*
```

윈도우에서는 PowerShell을 연다. 첫 줄은 기록 파일, 둘째 줄은 로그를 찾는다. 파일을 찾아 읽기만 하는 명령이지만 윈도우에서 직접 실행해 보지는 못했으니, 오류가 나면 아래 스크립트를 쓴다.

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Claude-Data","$env:APPDATA\Claude" -Filter "umber-finch*.json" -Recurse -Depth 1 -ErrorAction SilentlyContinue
Get-ChildItem "$env:APPDATA\Claude\logs","$env:LOCALAPPDATA\Claude-Data","$env:LOCALAPPDATA\Claude\logs" -Filter "*.log*" -Recurse -ErrorAction SilentlyContinue | Select-String -SimpleMatch "[umber-finch]"
```

| 나온 것 | 뜻 |
|---|---|
| `umber-finch.json` | 서버에 검사 허가를 물어봤다(수집 전) |
| 로그의 `worker forked`, 맥의 `umber-finch-2.json` | 서버가 열쇠를 보내 모듈이 켜졌다 |
| `umber-finch-3.json` | 서버가 보고서를 받았다 |

첫 줄은 Anthropic의 설명과도 맞고 나머지 두 줄은 외부 개발자가 맥용 앱 코드를 읽어 알아낸 내용이다. 여러 개가 나오면 가장 아래 줄을 따른다. 셋째 파일이 늘 생기는 건 아니어서 없다고 보고서가 안 갔다고 단정할 수는 없다.

한꺼번에 보려면 개발자 로카스 얀쿠나스가 공개한 파이썬 스크립트 [umber-finch-check](https://github.com/LayoutXML/Umber-Finch-check)를 쓴다. 파일을 읽기만 하고 네트워크는 쓰지 않는다. 스토어에서 설치한 윈도우 앱의 폴더도 찾아보게 돼 있지만, 제작자가 윈도우와 리눅스에서 직접 돌려 보지는 않았다고 하니 결과는 참고용으로 본다.

받은 코드를 한 번 훑어본 뒤 Python 3.9 이상에서 실행한다.

```bash
python3 umber_finch_check.py
```

`NO TRACE FOUND`가 나오면 뒤에 붙는 문장까지 읽는다. `probably did not run`이면 그 기간의 로그가 남아 있어 안 돌았을 가능성이 크다는 뜻이고, `don't cover enough`면 남은 로그로는 판단할 수 없다는 뜻이다.

{: .warning }
기록 파일에는 열쇠나 계정 ID를 변환한 값이 들어 있을 수 있다. 커뮤니티에 물어볼 때 파일 자체를 올리지 말고, 화면 결과도 사용자 이름을 지운 뒤 붙인다.

## 대부분은 자동으로 올라가고 두 경우만 직접 챙긴다

클로드 데스크톱은 스스로 업데이트하니 버전 번호만 확인하면 된다. 번호는 About Claude 창에 나온다.

| 업데이트 채널 | 코드가 빠진 버전 |
|---|---|
| Stable(기본값) | 20.3155.2 |
| Latest | 20.9373.0 이상 |
| Staggered | 19.39161.8 이상 |

단, 19.56994.x와 20.3155.0~20.3155.1은 19.39161.8보다 번호가 높아도 코드가 들어 있는 버전이다. 이 번호가 보이면 20.3155.2 이상으로 올린다.

번호가 낮으면 맥은 Claude 메뉴, 윈도우는 Help 메뉴에서 Check for Updates를 누르고 앱을 다시 시작한다. 직접 챙겨야 하는 쪽은 리눅스와 회사가 업데이트를 관리하는 컴퓨터다. 리눅스에서 apt로 설치했다면 `sudo apt update && sudo apt upgrade`로 올리고, 회사 컴퓨터는 IT 부서에 번호를 알려 준다.

아이폰과 안드로이드 앱에도 비슷한 시험 코드가 들어 있었다. 역시 꺼진 상태고 다음 앱 업데이트에서 코드가 빠진다. 앱 설정에서 사용 통계 수집을 꺼 둔 사람도 버전은 봐야 한다. 그 설정으로는 데스크톱 검사가 멈추지 않았다는 분석이 나왔다.

{: .tip }
> - [ ] 업무용 컴퓨터에서 개인 요금제 계정을 쓰는 직원이 있는지 확인한다
> - [ ] 흔적을 남겨 둬야 한다면 앱을 지우기 전에 기록 파일과 로그를 복사해 둔다
> - [ ] 회사 컴퓨터의 클로드 데스크톱 버전을 위 표와 비교한다

Anthropic은 다음에 비슷한 시험을 할 때 더 투명하게 알릴 방법을 찾겠다고 했다. 설치형 AI 앱을 쓴다면 데이터 폴더와 로그 위치를 메모해 두자. 다음에 비슷한 소식이 나왔을 때 발표를 기다리지 않고 내 컴퓨터부터 확인할 수 있다.

<details markdown="1">
<summary>출처 8곳</summary>

- Claude 고객센터, 「Removing a fraud prevention test from Claude」(대상, 수집 항목, 삭제, 버전): [support.claude.com](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- 애디 오스마니(Anthropic), 시험을 인정한 X 글(2026년 12월 27일): [x.com](https://x.com/addyosmani/status/2137276318526148657)
- 로카스 얀쿠나스, 「umber-finch-check」(기록 파일의 뜻, 영향 버전, 한계, 맨 위 화면): [github.com](https://github.com/LayoutXML/Umber-Finch-check)
- LiteLoaderCC, 클라이언트 분석 보고서(136개·26개 항목, 20.3155.2 제거 확인): [github.com](https://github.com/LiteLoaderCC/claude-risk-control-report)
- SteamDB, 「Anthropic removes Umber Finch」(버전별 날짜, 두 번째 답글, 버전 확인 위치): [steamdb.com](https://steamdb.com/en/ai/claude-desktop-umber-finch-device-check)
- Sulat, 「Anthropic turns off a hidden device check in Claude Desktop」(실제 요청 항목, 통계 설정): [news.sulat.com](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)
- The Next Web, 숨은 검사 제거 보도(2026년 12월 28일): [thenextweb.com](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic)
- Claude 고객센터, 「Install Claude Desktop」(업데이트 메뉴, 안정판·최신판): [support.claude.com](https://support.claude.com/en/articles/10065433-installing-claude-desktop)

</details>
