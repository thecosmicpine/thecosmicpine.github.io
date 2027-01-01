---
layout: post
title: "설치 없이 브라우저에서 AI 이미지 만드는 법, Diffusers.js 용량·속도와 상업 이용 되는 모델"
date: 2027-01-01 11:50:00 +0900
categories: ["AI와 기술"]
tags: ["AI이미지", "로컬AI", "DiffusersJS", "WebGPU", "허깅페이스"]
permalink: /posts/2027-01-01-diffusers-js-browser-ai-image/
description: "가입도 설치도 없이 크롬에서 AI 그림을 만드는 Diffusers.js 데모 사용법. 처음 받는 용량, 한 장에 걸리는 시간, 실수로 10.5GB를 더 받지 않는 법, 업무에 써도 되는 모델을 고를 수 있다."
image: /assets/img/posts/2027-01-01-diffusers-js-browser-ai-image.png
mermaid: true
---

발표 자료에 넣을 그림 한 장이 필요해 AI 이미지 사이트를 열면 가입부터 하라고 한다. 몇 장 뽑고 나면 무료 횟수도 끝난다. 허깅페이스가 12월 15일 공개한 Diffusers.js는 이 일을 내 컴퓨터의 그래픽 장치(GPU)로 옮겼다. 크롬에서 페이지를 열면 그림은 물론 짧은 영상과 노래까지 만들어 준다. 이 글을 읽으면 데모에서 첫 그림을 뽑고 회사 일에 써도 되는 모델을 고를 수 있다.

{: .summary }
> - 가입·설치·횟수 제한이 없는 대신 처음에 모델을 받는다. 가장 무난한 Bonsai Image가 **3.9GB**다.
> - M5 Pro 맥에서 1024×1024 그림 한 장에 **27~28초** 걸렸고 모델을 불러온 뒤에는 **인터넷을 끊어도** 만들어졌다.
> - 업무용이면 모델 이용 조건부터 본다. 데모에 있는 그림 생성 모델 네 개 중 조건 없이 상업 이용이 되는 건 **Bonsai Image**뿐이다.

## 첫 그림은 주소 하나로 시작한다

PC에서 크롬이나 엣지로 열면 되는데 그래픽 성능과 메모리는 어느 정도 받쳐 줘야 한다. 몇 GB를 받기 전에 주소창에 `chrome://gpu`를 넣어 WebGPU 줄이 `Hardware accelerated`인지부터 본다. 아니라면 그래픽 드라이버를 업데이트한다.

1. [Diffusers.js 데모](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)를 연다. 위쪽 탭이 Image, 입력창 아래 모델이 Bonsai Image인지 본다.
2. 입력창 오른쪽 아래의 크기를 눌러 512×512나 1024×1024를 고른다. 이 모델은 1024×1024에 맞춰 만들어졌고 512×512는 빠른 시안용이다.
3. 만들 장면을 적고 화살표 버튼을 누른다.
4. 모델 창이 뜨면 `Download & send`를 누른다. 다 받으면 그림이 이어서 만들어진다.
{: .steps }

다음에 다시 열면 받아 둔 모델을 쓴다. 이때는 같은 창에 `Load & send`가 나온다.

문장은 한국어로 써도 통했다. "눈 오는 아침 카페 창가에서 신문을 읽는 작은 여우, 3D 애니메이션 풍, 따뜻한 조명"이라고 적자 여우와 신문, 눈 내리는 창밖이 다 들어간 그림이 나왔다. 맨 위 화면은 거의 같은 내용을 영어로 넣은 결과다.

대신 그림 속 글자는 엉망이었다. 신문 제목도 간판도 읽을 수 없는 모양이다. 만든 회사도 작은 글씨와 물건 개수는 따로 확인하라고 적어 뒀으니, 문구가 들어갈 자리는 비워 두고 파워포인트에서 얹는 편이 빠르다.

## 한 장에 30초 안쪽, 인터넷은 끊겨도 된다

<div class="stat-row">
  <div class="stat"><b>약 1분 35초</b><span>모델 3.9GB 받기(초당 40MB 안팎)</span></div>
  <div class="stat"><b>27~28초</b><span>1024×1024 한 장, 브라우저 기본 설정</span></div>
  <div class="stat"><b>22초</b><span>같은 크기, 실험 기능을 켰을 때</span></div>
</div>

메모리 48GB인 M5 Pro 맥에서 설정마다 두 장씩 만들어 본 값이다. 그래픽 성능이 낮은 노트북이면 더 걸리고, 메모리가 모자라면 아예 안 돌아갈 수도 있다.

22초는 크롬 주소창에 `chrome://flags/#enable-unsafe-webgpu`를 넣고 실험 기능을 켠 결과다. 허깅페이스가 속도를 위해 권하는 설정이지만 이름에 unsafe가 붙은 브라우저 전체 설정이다. 5초 아끼자고 평소 쓰는 크롬에서 켜 둘 이유는 크지 않다.

모델을 불러온 뒤 네트워크를 끊고 새 문장을 넣어도 그림이 나왔다. 허깅페이스도 입력한 문장과 결과물이 기기를 떠나지 않는다고 설명한다. 아직 공개하지 않은 제품의 시안처럼 외부 사이트에 적기 꺼려지는 내용에 쓸 만하다.

{: .warning }
만든 그림은 브라우저를 껐다 켜도 데모의 보관함(Library)에 남는다. 여럿이 쓰는 PC라면 끝나고 보관함에서 `Delete all generations`를 누르고, 모델 창의 `Remove`로 받은 파일도 지운다.

## 두 번째 문장을 그냥 치면 10.5GB짜리 창이 뜬다

첫 그림이 나온 화면에서 입력창은 '새로 만들기'가 아니라 '방금 그림 고치기'로 바뀐다. 여기에 새 장면을 적고 화살표를 누르면 그림 편집을 맡는 Qwen-Image를 받으라는 창이 뜬다. 편집용 파일까지 더해 10.5GB다.

새 그림을 원하면 왼쪽 위 로고를 눌러 처음 화면으로 돌아간 다음 적는다. 받기 버튼에는 늘 용량이 적혀 있으니 누르기 전에 그 숫자만 봐도 실수를 막는다.

## 회사 일에 쓸 거면 모델부터 고른다

Diffusers.js 자체는 Apache 2.0이라 상업 이용이 자유롭다. 그런데 안에서 도는 모델은 저마다 조건이 다르다.

| 모델과 받는 크기 | 하는 일 | 상업 이용 |
|---|---|---|
| Bonsai Image 3.9GB | 그림 | 가능(Apache 2.0) |
| DreamLite 3.6GB | 그림, 가장 빠름 | 불가(CC BY-NC) |
| Qwen-Image 2.1 9.3GB | 그림·편집 | 불가, 별도 계약 필요 |
| FLUX.3 Klein 13.1GB | 그림 | 연 매출 500만 달러 미만 등 조건부 |
| Kandinsky ImageSR 4.4GB | 그림 확대 | 가능(MIT) |
| Wan 2.1 6.7GB | 최대 5초 영상 | 모델은 가능, 아래 주의 |
| ACE-Step 1.5 10.8GB | 노래 | 가능(MIT) |

개발용 라이브러리에는 Ideogram 4.6도 있지만 비상업용이고 데모 목록에는 없다.

영상은 한 번 더 봐야 한다. Wan 2.1은 상업 이용이 되는데, 데모가 추천하는 가속 부품 CausVid는 비상업용이다. 업무 영상이면 모델 창의 LoRA를 `None`으로 바꾼다. 그러면 4단계면 끝날 계산이 30단계로 늘어 훨씬 오래 걸린다.

```mermaid
flowchart TD
  A[무엇을 만들까] --> B{업무용인가?}
  B -- 아니다 --> C[표에서 고르기]
  B -- 그렇다 --> D{그림인가?}
  D -- 그림 --> E[Bonsai Image]
  D -- 노래 --> F[ACE-Step 1.5]
  D -- 영상 --> G[Wan, LoRA 없음]
```

노래는 가사 언어 목록에 한국어가 있다. 허깅페이스가 M4 Max 맥북 프로에서 잰 속도로는 60초짜리 노래의 핵심 계산이 5초쯤이다(실험 기능을 켜고 한 단계 0.593초, 8단계). 모델을 불러오고 소리로 바꾸는 시간은 빠진 값이다.

{: .interpret }
그림 품질만 따지면 큰 유료 서비스를 두고 갈아탈 이유는 약하다. 이 방식은 시안을 여러 장 뽑을 때, 내용을 밖에 적기 싫을 때 값을 한다. 문서를 읽히는 일까지 내 컴퓨터에서 돌리고 싶다면 [노트북용 로컬 AI 고르는 법](/posts/2026-12-28-laptop-local-ai-model-gap/)이 이어진다.

## 내 웹페이지에 붙일 때는 확인 한 줄을 먼저 넣는다

개발자라면 `npm install --save-exact @huggingface/diffusers@preview`로 받아 자기 페이지에 넣을 수 있다. 아직 미리보기판이라 사용법이 바뀔 수 있어 버전을 고정해 둔다. 아래 코드는 Vite 같은 번들러를 쓰는 프로젝트 기준이고 일반 HTML이면 jsDelivr 주소로 불러온다.

```js
import { DiffusionPipeline } from "@huggingface/diffusers";

const model = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";
const { ok, reason } = await DiffusionPipeline.checkAvailability(model);
if (!ok) throw new Error(reason); // 받기 전에 멈춘다

const pipe = await DiffusionPipeline.from_pretrained(model);
const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  height: 1024,
  width: 1024,
  num_inference_steps: 4,
});
await images[0].save("lighthouse.png");
await pipe.dispose(); // GPU 메모리 비우기
```

`checkAvailability`는 이 브라우저와 GPU에서 모델이 도는지 미리 알려 준다. 빼먹으면 방문자가 몇 GB를 다 받고 나서야 안 된다는 걸 알 수 있다. 다만 브라우저는 GPU 메모리가 얼마나 있는지 알려 주지 않으니, 통과해도 큰 모델은 실제 기기에서 시험해야 한다. 페이지는 HTTPS나 localhost로 열어야 한다.

방문자에게 몇 GB를 받게 하는 일이니 버튼에 용량을 적어 두는 것까지 데모를 따라 하면 좋다.

<details markdown="1">
<summary>출처 9곳</summary>

- Hugging Face, 「Introducing Diffusers.js」(2026-12-15): [huggingface.co](https://huggingface.co/blog/diffusersjs)
- Hugging Face, Diffusers.js 데모(맨 위 화면, 12월 31일 실행): [huggingface.co](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)
- Hugging Face, Diffusers.js 저장소 README·AGENTS.md: [github.com](https://github.com/huggingface/diffusers.js)
- Prism ML, Bonsai Image 모델 설명: [huggingface.co](https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit)
- Qwen, Qwen-Image 2.1 Turbo 라이선스: [huggingface.co](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo/blob/main/LICENSE)
- Unsloth, FLUX.3 Klein 모델 설명과 라이선스: [huggingface.co](https://huggingface.co/unsloth/flux-3-image-klein-GGUF)
- carlofkl, DreamLite 모델 설명: [huggingface.co](https://huggingface.co/carlofkl/DreamLite-mobile)
- ACE-Step, 1.5 XL Turbo 모델 설명: [huggingface.co](https://huggingface.co/ACE-Music/acestep-v15-xl-turbo-diffusers)
- Chrome for Developers, WebGPU 문제 해결: [developer.chrome.com](https://developer.chrome.com/docs/web-platform/webgpu/troubleshooting-tips)

</details>
