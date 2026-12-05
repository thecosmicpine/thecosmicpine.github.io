---
layout: post
title: "양자내성암호 전환 확인하는 법, 내 서버 TLS·SSH가 ML-KEM으로 붙는지 보는 명령과 바꿀 곳"
date: 2026-12-05 11:50:00 +0900
categories: ["DevOps"]
tags: ["양자내성암호", "MLKEM", "TLS", "OpenSSL", "보안운영"]
permalink: /posts/2026-12-05-post-quantum-tls-mlkem-check/
description: "12월 2일 미국 정부와 AI 회사들이 양자내성암호 전환을 서두르자고 했다. 내 서버의 TLS와 SSH가 이미 하이브리드 키 교환을 쓰는지 명령으로 확인하고, 안 쓰면 바꿀 곳을 고르는 법을 정리했다."
image: /assets/img/posts/2026-12-05-post-quantum-tls-mlkem-check.png
mermaid: true
---

미국 국가안보국(NSA)·사이버보안·인프라보안청(CISA)·국가사이버국장실(ONCD)이 12월 2일(미국 시간) 공동 성명을 냈다. AI 회사들이 지금 쓰는 암호 일부의 보안에 영향을 주는 발견을 정부에 알렸고, 당장 널리 퍼질 위협은 아니지만 양자내성암호(PQC)로 옮기는 일을 서두르자는 내용이다. 같은 날 아마존·애플·구글·마이크로소프트·오픈AI 등 9개 회사도 이 권고를 "강하게 지지한다"는 성명을 냈다. 이 글을 읽으면 우리 서버의 TLS와 SSH가 이미 양자내성 키 교환으로 붙는지 명령 하나로 확인하고, 아니라면 어디를 바꿔야 하는지 고를 수 있다.

{: .summary }
> - 먼저 바꿀 곳은 **키 교환**이다. 지금 오가는 암호문을 모아 뒀다가 나중에 푸려는 움직임이 이미 있다고 NSA가 짚었다.
> - OpenSSL 3.5 이상에서 `openssl s_client`로 접속해 **`X25519MLKEM768`**이 보이면 이미 하이브리드로 붙고 있다.
> - 안 보이면 TLS가 끝나는 곳(nginx·로드밸런서·CDN)의 **OpenSSL 버전과 그룹 고정값**을, SSH는 **OpenSSH 10.0 이상**인지 본다.

## 12월 2일 성명이 말한 것과 말하지 않은 것

성명은 미국 회사들의 최신 프런티어 AI 모델(성명은 'SI', 초지능이라고 부른다)이 수학의 미해결 문제를 풀 만큼 강해졌고, 그 능력이 통신을 지키는 암호 체계에 실제로 영향을 준다고 적었다. 그러면서 지금 평가로는 "즉각적이고 광범위한 위협은 아니다"라고 선을 그었다. 누가 무엇을 찾았는지는 정부도 회사들도 밝히지 않았다.

NSA는 따로 국가안보 시스템 운영자에게 PQC 전환을 "즉시 앞당기라"고 했다. The Record 보도에 따르면 함께 낸 지침은 아직 바꿀 수 없는 시스템이라면 RSA 3072비트처럼 키를 키운 기존 알고리즘을 임시방편으로 쓸 수 있다고 적었다.

미국 정부 기관의 기한은 6월 행정명령이 정했다. 중요 시스템은 키 교환을 2030년, 서명을 2031년까지 옮기고 전체는 2035년까지 마친다.

AI가 암호 알고리즘 자체의 수학적 약점을 찾는 사례는 이미 나와 있다. Anthropic은 7월에 Claude Mythos Preview가 당시 NIST 추가 공모 3라운드 후보였던 양자내성 서명 HAWK에 대한 최선의 공격을 60시간 만에 개선해 키 강도를 사실상 절반으로 줄였다고 밝혔다. 회사는 이 결과가 지금 쓰는 시스템에는 영향이 없다고 했다.

성명 며칠 전에는 Anthropic이 미래의 양자 컴퓨터가 격자 기반 암호를 공격할 수 있는 이론적 방법을 다룬 연구를 냈다. The Record에 따르면 회사는 지금 보안 시스템에 실제 영향은 없지만 "구조화된 격자에 대한 장기 신뢰는 낮아졌다"고 했다. 정부 성명이 이 연구를 가리키는지는 분명하지 않고, 정부 지침은 격자 기반 표준을 그대로 권한다.

{: .interpret }
새 표준 ML-KEM도 격자 기반인데 그리로 옮기는 게 맞나 싶을 수 있다. 지금 웹과 SSH에 퍼진 방식은 기존 X25519와 ML-KEM을 함께 쓰는 하이브리드라서, 한쪽이 흔들려도 다른 쪽이 버티는 구조다. OpenSSH도 릴리스 노트에 하이브리드 방식이 기존 curve25519보다 약하지 않다고 적었다. 옮겨서 잃을 것은 적고, 안 옮기면 모아 둔 암호문이 나중에 열릴 위험이 남는다.

## 왜 서명보다 키 교환이 먼저인가

HTTPS 접속에서 암호는 두 곳에 쓰인다. 인증서 서명은 지금 붙은 서버가 진짜인지 확인하고, 키 교환은 이번 접속에서 쓸 세션 키를 서로 맞춘다. 서명은 나중에 깨져도 이미 끝난 접속을 속일 수 없지만, 키 교환이 나중에 풀리면 그때 녹화해 둔 통신 내용이 통째로 열린다. NSA가 "적대 세력이 지금 암호문을 모으고 있다"고 한 것이 이 경우다.

다행히 키 교환은 클라이언트 쪽 준비가 많이 끝났다. 아래 버전부터 하이브리드 키 교환이 기본으로 켜진다.

| 구성 요소 | 기본으로 켜진 버전 | 내 버전 확인 |
|---|---|---|
| 크롬 | 131 | 주소창에 `chrome://version` |
| OpenSSL | 3.5.0(2025년 4월) | `openssl version` |
| Go `crypto/tls` | 1.24 | `go version` |
| OpenSSH | 10.0(2025년 4월) | `ssh -V` |

OpenSSL은 3.5부터 첫 메시지에 `X25519MLKEM768`과 `X25519` 키를 함께 보낸다. Go는 `tls.Config.CurvePreferences`를 비워 둘 때만 기본으로 켜진다. OpenSSH는 9.9에서 넣고 10.0에서 기본으로 바꿨으며, 10.1부터는 양자내성이 아닌 키 교환으로 붙으면 클라이언트가 경고를 띄운다. 클라이언트가 보내도 서버가 받지 못하면 기존 방식으로 내려가니, 확인할 곳은 서버 쪽이다.

## 명령 하나로 확인하기

1. `openssl version`으로 OpenSSL 3.5 이상인지 본다. 맥 기본 `/usr/bin/openssl`은 LibreSSL이라 Homebrew로 설치한 `openssl@3`을 쓴다.
2. 확인할 도메인에 붙어 협상된 그룹만 뽑는다.
3. SSH 서버는 `-v`로 붙어 키 교환 알고리즘을 본다.
{: .steps }

```bash
# TLS: example.com 자리에 확인할 도메인
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | grep -E "Negotiated TLS1.3 group|Peer Temp Key"

# SSH
ssh -v user@example.com exit 2>&1 | grep "kex: algorithm"
```

| 보이는 줄(OpenSSL 3.6 기준) | 뜻 |
|---|---|
| `Negotiated TLS1.3 group: X25519MLKEM768` | TLS가 하이브리드 키 교환으로 붙었다 |
| `Peer Temp Key: X25519, 253 bits` 같은 줄 | TLS가 기존 방식만 썼다 |
| `kex: algorithm: mlkem768x25519-sha256` 또는 `sntrup761x25519-sha512` | SSH가 양자내성 하이브리드로 붙었다 |
| `kex: algorithm: curve25519-sha256`, `ecdh-sha2-nistp256` 등 | SSH가 기존 방식으로 붙었다 |

두 가지를 함께 기억해 둔다. 도메인 앞에 CDN이 있으면 이 명령은 CDN과의 구간만 보여 주니, CDN에서 원본 서버로 가는 구간은 원본 주소로 따로 확인한다. SSH는 클라이언트 설정(`KexAlgorithms`)의 순서가 앞서는 쪽으로 붙으니, 결과가 기존 방식이면 `ssh -G 호스트 | grep kexalgorithms`로 내 설정부터 본다.

## 안 보이면 바꿀 곳: TLS가 끝나는 지점부터

하이브리드가 안 보이면 TLS 연결이 실제로 끝나는 장비를 찾는 게 먼저다. 같은 도메인이라도 그 장비가 무엇이냐에 따라 손댈 곳이 다르다.

```mermaid
flowchart TD
  A[s_client로 확인] --> B{하이브리드로 붙나?}
  B -- 예 --> C[유지·갱신만]
  B -- 아니오 --> D{TLS 끝나는 곳}
  D -- 내 nginx 등 --> E[OpenSSL 버전]
  E --> F[그룹 고정값 정리]
  D -- LB·CDN --> G[업체 TLS 정책]
  D -- Go 서비스 --> H[Go 1.24+ 확인]
```

**직접 운영하는 nginx.** `nginx -V`로 빌드에 쓴 OpenSSL 버전을 본다. `ssl_ecdh_curve`가 기본값 `auto`면 nginx는 OpenSSL에 들어 있는 목록을 쓰고, OpenSSL 3.5부터 그 기본 목록이 하이브리드 그룹을 먼저 고른다. 예전에 `ssl_ecdh_curve prime256v1:secp384r1;`처럼 고정해 뒀다면 하이브리드가 빠지니, 그 줄을 지우거나 목록 맨 앞에 `X25519MLKEM768`을 넣는다. 다른 웹 서버도 연결된 OpenSSL 버전과 곡선(그룹) 고정 설정, 이 두 가지를 찾아보면 된다.

**Go로 만든 서비스.** 1.24 이상이고 `CurvePreferences`를 비워 뒀다면 이미 켜져 있다. 목록을 직접 정했다면 `tls.X25519MLKEM768`을 넣는다. 실행 환경에 `GODEBUG=tlsmlkem=0`이 있으면 꺼진다.

**로드밸런서·CDN·WAF.** TLS가 여기서 끝나면 뒤쪽 서버의 OpenSSL은 상관이 없다. 그 서비스의 TLS(보안) 정책 문서에서 양자내성 키 교환을 지원하는지, 따로 켜야 하는지를 본다.

{: .warning }
하이브리드 키 공유는 첫 메시지(ClientHello)가 커서, 큰 레코드를 제대로 처리하지 못하는 오래된 서버나 중간 장비에서는 핸드셰이크가 멈출 수 있다. Go가 `tlsmlkem=0`이라는 되돌리기 설정을 남겨 둔 이유도 이것이다. 운영에 켜기 전에 사내 프록시·방화벽을 거치는 경로로 먼저 시험한다.

## 키 교환 다음은 암호가 흩어진 곳 목록

The Record에 따르면 NSA 지침은 정부 시스템 운영자에게 승인되지 않은 암호 방식을 찾아 없애라고 했고, 거기에는 웹사이트 보호와 소프트웨어 서명에 널리 쓰는 방식도 들어 있다. 그 방식들이 깨졌거나 약해졌다는 뜻은 아니라고 같은 보도가 덧붙였다. 정부 시스템이 아니어도 다음 단계는 같다. 어디에 어떤 암호가 쓰이는지 알아야 바꿀 순서를 정할 수 있다.

서명 쪽도 움직이기 시작했다. OpenSSH 10.6(2026년 10월)은 하이브리드 양자내성 서명 `ssh-mldsa44-ed25519`를 켰다. 서버(sshd)도 클라이언트가 양자내성이 아닌 키 교환으로 붙으면 기본으로 로그를 남긴다(`WarnWeakCrypto`). 이 로그를 모으면 아직 옛 방식으로 붙는 클라이언트가 어디인지 바로 보인다.

{: .tip }
> - [ ] 외부에 열린 도메인마다 `openssl s_client`로 협상 그룹 확인
> - [ ] TLS가 끝나는 장비(nginx·로드밸런서·CDN)와 OpenSSL·정책 버전 목록
> - [ ] 설정 저장소에서 `ssl_ecdh_curve`·`CurvePreferences`·`KexAlgorithms` 고정값 검색
> - [ ] SSH 서버가 OpenSSH 10.0 이상인지, 10.6 이상이면 sshd 경고 로그까지 확인
> - [ ] 인증서·코드 서명·토큰(JWT) 서명에 쓰는 알고리즘 목록

암호가 약해지는 시점을 양자 컴퓨터 일정만 보고 짐작하던 때는 지났다. 다음 교체도 설정 몇 줄로 끝나도록, 이번에 하이브리드를 켜면서 암호 설정이 흩어진 곳을 한 목록으로 모아 두는 편이 오래 남는다.

<details markdown="1">
<summary>출처 9곳</summary>

- ONCD·NSA·CISA, 「Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities」(2026-12-02): [cisa.gov](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- Amazon·Anthropic·Apple·Cloudflare·Google·Meta·Microsoft·OpenAI·Oracle, 「Joint statement on transition to post-quantum cryptography」(2026-12-02): [anthropic.com](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- The Record, 「Feds: AI firms disclosed 'recent discoveries' on cryptography; NSA wants quicker move to quantum resistance」(2026-12-03 갱신, NSA 지침·행정명령 기한·Anthropic 격자 연구): [therecord.media](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)
- Anthropic, 「Discovering cryptographic weaknesses with Claude」(2026-07-28, HAWK 공격 개선): [anthropic.com](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)
- OpenSSL, 「NEWS」 3.5.0 항목(기본 그룹·키 공유 변경): [github.com/openssl](https://github.com/openssl/openssl/blob/openssl-3.5/NEWS.md)
- OpenSSH, 「Release Notes」(9.9 추가, 10.0 기본, 10.1 클라이언트 경고, 10.6 sshd 경고·하이브리드 서명): [openssh.com](https://www.openssh.com/releasenotes.html)
- Go, 「Go 1.24 Release Notes」 crypto/tls(X25519MLKEM768 기본, `GODEBUG=tlsmlkem=0`): [go.dev](https://go.dev/doc/go1.24)
- nginx, 「Module ngx_http_ssl_module」 ssl_ecdh_curve: [nginx.org](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ecdh_curve)
- Google Security Blog, 「A new path for Kyber on the web」(2024-09, 크롬 131 ML-KEM 전환): [security.googleblog.com](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html)

</details>
