---
layout: post
title: "GKE에서 AI 에이전트 격리해 돌리는 법, Agent Substrate와 Agent Sandbox 차이와 고르는 기준"
date: 2026-12-02 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["GKE", "쿠버네티스", "AI에이전트", "코드격리", "gVisor"]
permalink: /posts/2026-12-02-gke-agent-substrate-vs-agent-sandbox/
description: "GKE에 11월 정식 출시된 AI 에이전트 실행 방식 Agent Substrate와 Agent Sandbox의 차이, 우리 클러스터에 맞는 쪽을 고르는 네 가지 질문, 처음 깔 때 빠뜨리면 격리가 빠지는 설정을 정리했다."
image: /assets/img/posts/2026-12-02-gke-agent-substrate-vs-agent-sandbox.png
mermaid: true
---

사내에 AI 코딩 에이전트를 붙이면 곧 두 가지 질문이 따라온다. 에이전트가 만든 코드와 셸 명령을 같은 노드의 다른 서비스나 클러스터 API에서 어떻게 떼어 놓을지, 그리고 에이전트가 사람의 다음 지시를 기다리는 동안 붙잡고 있는 CPU와 메모리를 어떻게 할지다. 구글 GKE는 11월에 이 용도로 실행 방식 두 가지를 정식 출시했다(Agent Substrate 11월 9일, Agent Sandbox 11월 12일). 이 글을 읽으면 우리 클러스터와 에이전트 성격에 맞는 쪽을 고르고, 처음 설치할 때 빠뜨리면 격리가 사라지는 설정까지 확인할 수 있다.

{: .summary }
> - 구글은 대부분의 CPU 에이전트에 **Agent Substrate**를 권한다. 쉬는 에이전트를 저장해 자원을 돌려주고, 같은 환경이면 **1초 안**에 되살린다.
> - **GPU·TPU, Autopilot, Arm 노드, 사이드카**가 필요하면 에이전트마다 Pod 하나를 주는 **Agent Sandbox**로 간다.
> - Agent Sandbox는 `runtimeClassName`에 **gVisor**를 지정하지 않으면 커널 격리 없이 돈다. 설치 직후 **권장 보안 정책**부터 건다.

## 둘 다 AI가 만든 코드를 노드 커널에서 떼어 놓는다, 갈리는 곳은 Pod를 쓰는 방식

두 방식의 목적은 같다. 에이전트가 생성한 코드나 셸 명령을 gVisor 또는 마이크로VM 안에서 돌려 노드 커널과 분리한다. 차이는 에이전트 하나를 무엇 위에 올리느냐다.

Agent Sandbox는 에이전트마다 전용 Pod를 하나씩 준다. Sandbox, SandboxTemplate, SandboxClaim, SandboxWarmPool 같은 쿠버네티스 커스텀 리소스로 다루고, 평소처럼 kube-apiserver와 etcd를 거친다. 쿠버네티스 SIG Apps의 오픈소스 프로젝트라 컨트롤러를 직접 설치하고 업그레이드도 직접 맡는다. 별도 요금은 없고, 노드처럼 만든 GKE 자원 요금만 나간다.

Agent Substrate는 에이전트 세션(액터)을 Pod에서 떼어 냈다. 미리 띄워 둔 워커 Pod 묶음(WorkerPool)을 여러 액터가 돌아가며 쓰고, 배치는 kube-apiserver 바깥의 전용 컨트롤 플레인과 데이터베이스가 맡는다. Agent Sandbox를 바탕으로 표준 Pod 스케줄링의 병목을 우회한 구조여서, 같은 기계에 더 많은 에이전트를 올리고 더 빨리 띄운다는 것이 구글의 설명이다.

## 대부분 기다리는 에이전트라면 Substrate가 노드를 덜 쓴다

대화형 코딩 에이전트는 일하는 시간보다 사람의 입력, 모델 응답, 도구 결과를 기다리는 시간이 길다. 두 방식 모두 애플리케이션이 멈추라고 하기 전까지는 에이전트가 CPU와 메모리를 계속 잡고 있고, 에이전트가 놀고 있는지를 알아서 판단해 주지도 않는다. 갈리는 것은 멈춘 다음이다.

Substrate는 액터를 멈추면 메모리, 루트 파일 시스템 변경분, 보존 디렉터리를 Cloud Storage에 스냅숏으로 남기고 워커 자원을 다른 액터에게 넘긴다. 같은 하드웨어·런타임·이미지로 다시 부르면 메모리까지 그대로 살아난다. 노드 하드웨어나 런타임이 바뀌면 파일만 살리고 프로세스는 새로 시작하며, 멈춰 있는 동안 이미지를 바꾸면 보존 디렉터리와 외부 볼륨만 남는다.

Sandbox는 `spec.operatingMode`를 `Suspended`로 바꾸면 Pod를 지우고 영구 볼륨만 남긴다. 메모리와 컨테이너 파일 시스템 변경분은 그 전에 GKE Pod 스냅숏을 떠 두지 않으면 사라진다. Pod 스냅숏은 gVisor에서만 되고 마이크로VM, TPU, E2 머신 타입에서는 쓸 수 없다.

<div class="stat-row">
  <div class="stat"><b>1초 안</b><span>Substrate 액터 복원(같은 하드웨어·런타임·이미지)</span></div>
  <div class="stat"><b>3~5초</b><span>Sandbox Pod 스냅숏 복원(gVisor만)</span></div>
  <div class="stat"><b>1초 안</b><span>Sandbox 워밍 풀에서 Pod 배정</span></div>
</div>

{: .interpret }
구글이 Substrate를 기본값으로 권하는 근거는 "에이전트는 대부분 기다린다"는 전제다. 테스트를 쉬지 않고 돌리는 배치형 에이전트처럼 쉬는 시간이 짧으면 저장·복원으로 아끼는 자원이 줄고, 쿠버네티스 도구를 그대로 쓰는 Sandbox 쪽 장점이 상대적으로 커진다.

## GPU·Autopilot·사이드카가 필요하면 Sandbox만 된다

Substrate는 돌릴 수 있는 클러스터가 좁다. 컨트롤 플레인과 노드 풀이 모두 1.37 이상인 GKE Standard 클러스터, x86 CPU 노드에서만 돈다. 노드 에이전트(atelet)가 특권 DaemonSet으로 떠서 Autopilot은 안 되고, GPU·TPU도 지원하지 않는다.

설치 조건도 있다. Workload Identity Federation이 켜져 있어야 하고, Extended 출시 채널에 등록된 클러스터에는 설치 도구를 쓸 수 없다. GKE용 설치 도구(substrate-gke 저장소)는 자격이 되는 구글 클라우드 고객에게 제공된다.

Sandbox는 지원되는 모든 GKE 버전에서 돌고, Autopilot(gVisor가 기본으로 켜짐)과 Arm 노드에서도 쓸 수 있다. 사이드카·init 컨테이너를 포함한 전체 PodSpec을 쓰고 kubectl, RBAC, 기존 컨트롤러를 그대로 붙인다. GPU·TPU는 gVisor 런타임에서 지원 모델에 한해 쓴다.

| 항목 | Agent Substrate | Agent Sandbox |
|---|---|---|
| 에이전트 단위 | 워커 Pod 묶음을 나눠 씀 | 에이전트마다 Pod 하나 |
| 클러스터 | Standard 1.37 이상, x86 | Standard·Autopilot, Arm 가능 |
| GPU·TPU | 안 됨 | gVisor에서 됨 |
| 상태 저장 | 내장 스냅숏, 1초 안 복원 | Pod 스냅숏(gVisor), 3~5초 |
| 비밀 값 | 출구 게이트웨이가 요청에 주입 | Secret·CSI 볼륨으로 Pod에 마운트 |

고르는 순서는 이렇게 좁히면 된다. GPU·TPU, Autopilot·Arm, 사이드카 중 하나라도 필요하면 Sandbox이고, 셋 다 아니면 남는 질문은 에이전트가 쉬는 시간이다.

```mermaid
flowchart TD
  A[새 에이전트 환경] --> B{GPU·TPU 쓰나?}
  B -- 예 --> S[Sandbox]
  B -- 아니오 --> C{오토파일럿·Arm?}
  C -- 예 --> S
  C -- 아니오 --> D{사이드카 필요?}
  D -- 예 --> S
  D -- 아니오 --> E{대부분 대기 중?}
  E -- 예 --> U[Substrate]
  E -- 아니오 --> S
```

## 비밀 값과 바깥 통신은 막는 자리가 다르다

Substrate는 액터마다 SPIFFE X.509 인증서와 JWT를 따로 발급해 세션 단위로 요청을 구분하고 기록한다. 바깥으로 나가는 통신은 기본으로 모두 막혀 있다. 다른 액터, 쿠버네티스 컨트롤 플레인, Compute Engine 메타데이터 서버, 인터넷이 모두 대상이다.

열어 줄 곳은 EgressPolicy에 도메인 이름(와일드카드 가능)으로 적고, IP나 CIDR로는 적을 수 없다. API 키는 샌드박스 안에 두지 않는다. 출구 게이트웨이가 나가는 요청의 자리표시 헤더를 Secret이나 Secret Manager의 값으로 바꿔 넣는다.

Sandbox는 쿠버네티스의 일반 방식을 따른다. 비밀 값은 Secret이나 CSI 볼륨으로 Pod에 마운트하고, 통신 도중 주입이 필요하면 프록시를 따로 세운다. 컨트롤러가 SandboxTemplate마다 기본 거부 NetworkPolicy를 만들어 주고, 도메인 단위 제한은 FQDNNetworkPolicy로 건다.

신원은 Pod를 만들 때 쿠버네티스 서비스 계정에 묶이므로 한 워밍 풀의 Pod는 모두 같은 신원을 쓴다. 팀이나 고객사별로 권한을 나누려면 신원마다 워밍 풀을 따로 두거나, 풀 없이 그때그때 만든다.

{: .warning }
SandboxTemplate 없이 Sandbox를 바로 만들면 컨트롤러가 NetworkPolicy를 만들어 주지 않는다. `runtimeClassName`에 gVisor나 마이크로VM을 지정하지 않은 Pod는 커널 격리 없이 돌기 때문에 AI가 만든 코드를 맡기면 안 된다.

## Agent Sandbox는 이 순서로 깐다

Substrate는 앞의 조건을 갖춘 Standard 클러스터에 전용 설치 도구로 올리는 구조다. 여기서는 기존 클러스터에 바로 시험해 볼 수 있는 Sandbox 설치 순서를 정리한다. 버전은 설치 문서 예시(v1.0.6)를 기준으로 한다.

1. Standard 클러스터면 `--sandbox=type=gvisor`, `--image-type=cos_containerd`로 gVisor 노드 풀을 따로 만든다. Autopilot은 이 단계가 필요 없다.
2. `sandbox-with-extensions.yaml` 릴리스 매니페스트를 `kubectl apply`로 적용해 컨트롤러와 CRD 네 종을 설치한다. 업그레이드도 새 버전 매니페스트를 다시 적용하는 방식이다.
3. 권장 보안 정책 `secure-sandbox-policy`(ValidatingAdmissionPolicy)와 바인딩을 적용한다. 설치 직후에는 Pod 설정을 아무것도 막지 않는다.
4. SandboxTemplate에 이미지와 격리 설정을 적고, SandboxWarmPool로 미리 띄울 개수(예시는 2개)를 정한 뒤 `kubectl wait`로 준비를 기다린다. 준비 전에 요청하면 풀에서 꺼내지 않고 새로 만든다.
5. SandboxClaim으로 풀에서 하나를 받아 `kubectl get sandboxwarmpool,sandboxclaim,sandbox,pod`로 확인한다. 파이썬 SDK를 쓰면 코드에서 SandboxClaim을 대신 만들어 준다.
{: .steps }

{: .tip }
> 보안 정책을 건 뒤 템플릿에 꼭 들어가야 하는 값
> - [ ] `runtimeClassName: gvisor` (이 정책은 마이크로VM도 거부한다)
> - [ ] `automountServiceAccountToken: false`, `runAsNonRoot: true`
> - [ ] `capabilities.drop: ["ALL"]`, CPU·메모리 `limits`
> - [ ] `sandbox.gke.io/runtime: gvisor` nodeSelector와 같은 키의 NoSchedule toleration

어느 쪽을 고르든 에이전트를 언제 멈출지는 우리 애플리케이션이 정한다. 그러니 "마지막 입력 뒤 몇 분이면 멈춘다" 같은 기준과 멈추기 전에 상태를 남길지를 에이전트 서비스를 설계할 때 함께 정해야 노드 비용이 실제로 줄어든다.

<details markdown="1">
<summary>출처 5곳</summary>

- Google Cloud, 「Plan an architecture for AI agent workloads on GKE」(두 방식 비교표·신원·네트워크·스냅숏): [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-workloads)
- Google Cloud, 「About Agent Substrate on GKE」(구조·제한 사항): [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate)
- Google Cloud, 「About Agent Sandbox on GKE」(클레임·워밍 풀·네트워크 격리·제한 사항): [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-sandbox)
- Google Cloud, 「Install Agent Sandbox on GKE」(비용·설치·보안 정책·예시 YAML): [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/how-install-agent-sandbox)
- Google Cloud, 「GKE release notes (new features)」(2026-11-09 Agent Substrate GA, 2026-11-12 Agent Sandbox GA): [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes-new-features)

</details>
