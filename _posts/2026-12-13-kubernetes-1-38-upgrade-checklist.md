---
layout: post
title: "쿠버네티스 1.38 바뀐 점, containerd 1.7 노드가 안 붙는 이유와 업그레이드 전에 지울 kubelet·kubectl 설정"
date: 2026-12-13 11:50:00 +0900
categories: ["DevOps"]
tags: ["쿠버네티스", "클러스터업그레이드", "containerd", "kubelet", "데브옵스"]
permalink: /posts/2026-12-13-kubernetes-1-38-upgrade-checklist/
description: "12월 16일 나올 예정인 쿠버네티스 1.38에서는 cgroup 드라이버를 못 알려 주는 containerd 1.x 노드가 안 붙는다. 업그레이드 전에 걸릴 노드를 찾는 명령과 지울 kubelet·kubectl 설정을 알 수 있다."
image: /assets/img/posts/2026-12-13-kubernetes-1-38-upgrade-checklist.png
mermaid: true
---

쿠버네티스 1.38로 올린 뒤 노드가 클러스터에 안 붙는다면 containerd 버전과 kubelet 설정의 cgroupDriver 한 줄부터 봐야 한다. 1.38은 12월 16일 나올 예정이고 이번 판부터 kubelet은 컨테이너 자원 관리 방식(cgroup 드라이버)을 자기 설정 파일이 아니라 컨테이너 런타임에게 물어서 정한다. 런타임이 대답을 못 하면 kubelet은 노드를 등록하기 전에 멈춘다. 이 글대로 확인하면 업그레이드 전에 걸릴 노드를 골라내고 고칠 설정 네 군데를 미리 손볼 수 있다.

{: .summary }
> - 1.38 kubelet은 cgroup 드라이버를 **런타임에게 물어** 정한다. 대답을 못 하는 **containerd 1.x** 노드는 등록 전에 멈춘다.
> - kubelet 설정 파일에 **cgroupDriver** 줄이 남아 있으면 kubelet이 설정을 거부한다. 업그레이드 전에 지운다.
> - CI에 넣어 둔 kubectl **WebSocket 끄기 변수 2개**는 효과가 없어지고 kuberc 허용 목록의 **name**은 command로 바꿔야 한다.

## 왜 노드가 안 붙을 수 있나

kubelet과 컨테이너 런타임은 컨테이너 자원을 같은 방식으로 나눠야 한다. 방식은 systemd와 cgroupfs 두 가지이고 예전에는 kubelet 설정에 어느 쪽인지 직접 적었다. 지금은 런타임이 "이 방식을 쓰라"고 알려 주는 통로(RuntimeConfig 호출)가 따로 있어서 kubelet이 그걸 물어보고 맞춘다.

1.38부터는 그 통로만 쓴다. 그래서 kubelet보다 런타임이 먼저 떠 있어야 하고 몇 번 다시 물어도 답이 없으면 kubelet은 노드를 등록하기도 전에 오류를 내고 꺼진다. containerd는 1점대 버전 전부가 이 물음에 제대로 답하지 못한다. 개선 제안서(KEP-4033)에는 예전 방식을 1.38에서 없애면 containerd 1.7 지원 종료와 시기가 맞는다고 적혀 있다. 지원 기간이 남은 런타임 중에 이 통로가 없는 건 1.7이 마지막이어서다.

kubelet 설정 파일의 cgroupDriver 칸도 함께 막힌다. 값이 맞게 적혀 있어도 이 칸이 있으면 kubelet이 설정을 받아들이지 않는다. LegacyCgroupDriverFallback이라는 임시 기능 스위치를 켜면 예전 방식으로 돌릴 수는 있지만 잠깐 버티는 용도다. kubeadm도 이제 cgroupDriver를 systemd로 알아서 채워 넣지 않고 사전 점검에서 런타임이 이 통로를 지원하지 않으면 오류를 낸다.

{: .interpret }
kubeadm으로 올리는 클러스터는 사전 점검에서 먼저 멈추니 그나마 낫다. 노드 이미지를 직접 굽거나 설정 관리 도구로 kubelet만 바꿔 끼우는 곳은 이런 안전장치 없이 새 노드가 안 붙은 뒤에야 kubelet 오류 로그로 문제를 처음 보게 된다.

## 내 클러스터에서 걸릴 노드 찾기

노드 목록, kubelet 지표, 노드 안 설정 순서로 보면 빠짐없이 볼 수 있다.

1. `kubectl get nodes -o wide`를 돌려 CONTAINER-RUNTIME 칸을 본다. `containerd://1.`로 시작하는 노드가 대상이다.
2. 노드별로 `kubectl get --raw "/api/v1/nodes/<노드이름>/proxy/metrics" | grep cri_losing_support`를 돌린다. `kubelet_cri_losing_support{version="1.38"}`이 찍히면 그 노드의 런타임은 1.38에서 지원이 끊긴다.
3. 노드 안에서 kubelet 설정 파일을 열어 `cgroupDriver:` 줄을 찾는다. kubeadm으로 만든 노드는 `/var/lib/kubelet/config.yaml`이다.
4. 같은 노드에서 `stat -fc %T /sys/fs/cgroup/`를 돌린다. `cgroup2fs`면 cgroup v2, `tmpfs`면 v1이다.
{: .steps }

kubeadm 클러스터라면 3번을 노드 파일에서 끝내지 않는다. 같은 설정이 kube-system 네임스페이스의 `kubelet-config` ConfigMap에도 있고 kubeadm은 노드를 붙일 때 이 ConfigMap을 내려받아 파일로 쓴다. ConfigMap 쪽 cgroupDriver 줄도 같이 지워야 새로 붙는 노드에 다시 들어가지 않는다.

```mermaid
flowchart TD
  A[노드 하나 고르기] --> B{containerd 1.x?}
  B -- 예 --> C[2.x로 올리기]
  B -- 아니오 --> D{cgroupDriver 줄?}
  C --> D
  D -- 있다 --> E[줄 지우기]
  D -- 없다 --> F{cgroup v1?}
  E --> F
  F -- 예 --> G[v2 옮길 계획]
  F -- 아니오 --> H[준비 끝]
```

{: .warning }
런타임을 올리면서 cgroup 드라이버가 cgroupfs에서 systemd로 바뀌는 식이면 이미 파드가 돌던 노드를 그 자리에서 고치지 않는다. 쿠버네티스 문서는 이 경우 파드를 다시 만들 때 오류가 날 수 있고 kubelet을 재시작해도 안 풀릴 수 있다며 새 설정으로 노드를 새로 만들어 갈아 끼우라고 권한다.

## 업그레이드 전에 손볼 네 군데

노드 쪽 둘, kubectl 쪽 둘이다. kubectl 쪽은 변수를 지우거나 칸 이름만 바꾸는 일이다.

| 어디 | 무엇을 | 안 하면 |
|---|---|---|
| 노드 런타임 | containerd 1.x를 2.x로 | kubelet이 등록 전에 멈춘다 |
| kubelet 설정 파일·kubelet-config | cgroupDriver 줄 삭제 | kubelet이 설정을 거부한다 |
| CI·스크립트 환경 변수 | KUBECTL_REMOTE_COMMAND_WEBSOCKETS, KUBECTL_PORT_FORWARD_WEBSOCKETS 삭제 | 아무 효과 없이 남는다 |
| kuberc 허용 목록 | 항목의 name을 command로 | 정식 v1 형식에서 읽히지 않는다 |

kubectl은 1.30부터 exec·attach·cp를, 1.31부터 port-forward를 WebSocket으로 먼저 연결해 왔다. 위 두 변수는 그걸 끄는 스위치였는데 1.38에서 사라진다. 1.38 kubectl은 변수가 있든 없든 WebSocket으로 먼저 붙고 필요할 때만 예전 방식인 SPDY로 넘어간다. 변수로 WebSocket을 꺼 두던 스크립트라면 1.38 kubectl로 바꾸는 순간부터 WebSocket으로 붙는다.

kuberc는 kubectl 별칭·기본 옵션 같은 개인 설정을 클러스터 접속 정보와 따로 두는 파일이다. 1.38에서 정식 기능이 될 예정인데 실행을 허락할 인증 플러그인 목록에서 command 대신 쓰던 name 칸이 새 형식에는 없다. 1.36부터 쓰지 말라고 예고된 칸이다.

## 스왑을 쓰는 노드라면 한 번 더

파드 전체에 CPU·메모리 한도를 한 번에 거는 기능(Pod-level resources)도 1.38에서 정식이 될 예정이다. cgroup v2에 스왑을 제한적으로 허용(LimitedSwap)한 리눅스 노드에서는 이때부터 kubelet이 파드 단위 메모리 설정을 기준으로 스왑 한도를 건다.

그래서 파드 단위 메모리 요청값과 한도를 똑같이 적은 파드는 스왑을 전혀 못 쓴다. 안에 든 컨테이너가 요청값을 한도보다 낮게 잡아 뒀어도 마찬가지다. 메모리가 빠듯할 때 스왑으로 넘기던 서비스가 있다면 그 파드의 메모리 요청값과 한도가 같은지부터 본다.

{: .note }
새로 들어오는 것도 있다. 노드를 비우거나 파드를 옮기기 전에 앱이 하던 일을 마무리할 시간을 주는 EvictionRequest API가 알파로 들어온다. 기능 스위치를 켜야 쓸 수 있고 PodDisruptionBudget을 대신하지는 않는다. GPU 한 장을 통째로도 잘게 나눠서도 내놓게 하는 DRA 분할 장치 기능은 정식이 될 예정이다. 이 글은 11월 23일 공개된 미리보기 기준이라 16일 릴리스 노트에서 바뀐 곳이 있는지 다시 본다.

## 마무리

다음 차례는 cgroup v1이다. 1.35부터 v1 노드는 kubelet 설정에 `failCgroupV1: false`를 넣어야 뜨고 1.38에서도 이 우회는 남지만 지원 자체를 없앨 계획이 잡혀 있다. 이번에 containerd를 올리느라 노드 이미지를 다시 굽는다면 cgroup v2 전환까지 같이 넣어 두면 v1 지원이 끊기는 판에서 이미지를 또 구울 일이 없다.

<details markdown="1">
<summary>출처 7곳</summary>

- Kubernetes Blog, 「Kubernetes v1.38 Sneak Peek」(2026-11-23): [kubernetes.io](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/)
- Kubernetes Enhancements, 「KEP-4033: Discover cgroup driver from CRI」: [github.com](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/4033-group-driver-detection-over-cri)
- Kubernetes 문서, 「Container Runtimes」(cgroup 드라이버·주의): [kubernetes.io](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- Kubernetes 문서, 「About cgroup v2」(버전 확인 명령): [kubernetes.io](https://kubernetes.io/docs/concepts/architecture/cgroups/)
- Kubernetes 문서, 「Find Out What Container Runtime is Used on a Node」: [kubernetes.io](https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/find-out-runtime-you-use/)
- Kubernetes 문서, 「Kubernetes Metrics Reference」(kubelet_cri_losing_support)와 「Node metrics data」(노드 프록시 요청): [kubernetes.io](https://kubernetes.io/docs/reference/instrumentation/metrics/), [kubernetes.io](https://kubernetes.io/docs/reference/instrumentation/node-metrics/)
- Kubernetes 문서, 「Configuring each kubelet in your cluster using kubeadm」(config.yaml·kubelet-config ConfigMap): [kubernetes.io](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)

</details>
