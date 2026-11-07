# PyTorch Study — 실습 노트북

**《파이토치 기초부터 강화학습까지》 교재의 실습 코드**입니다.
설치 없이 **구글 코랩에서 바로** 열어 실행할 수 있습니다.

> 이애본 (Aebon, Ph.D) · DreamIT Biz
> 교재·학습 사이트: 준비 중

---

## 이 저장소에 있는 것 / 없는 것

**있는 것** — 실행할 코드 전부(주석 포함)와 절 제목
**없는 것** — 개념 설명·수식 유도·도해

설명은 교재와 학습 사이트에 있습니다.
==코드 안의 주석은 그대로 두었으니== 한 줄씩 읽으며 따라오시면 대부분 이해됩니다.

---

## 코랩에서 여는 법

노트북 경로 앞에 이 주소를 붙이면 바로 열립니다.

```
https://colab.research.google.com/github/jungaistar/pytorch-study-lab/blob/main/<경로>
```

예시 — 제1부 2장 텐서

```
https://colab.research.google.com/github/jungaistar/pytorch-study-lab/blob/main/notebooks/part1_기초/2_기본_텐서(Tensor).ipynb
```

GitHub 에서 `.ipynb` 파일을 연 뒤 **[Open in Colab]** 배지를 눌러도 됩니다.

> **처음이라면** — 코랩에서 연 노트북은 읽기 전용입니다.
> 위쪽 **[드라이브에 사본 저장]** 을 누르면 내 것이 되어 마음대로 고칠 수 있습니다.

---

## 구성 — 60개

| 폴더 | 장 | 내용 |
|---|---|---|
| `notebooks/part1_기초` | 9 | 텐서 · 자동미분 · 신경망 · 활성화 · 역전파 · 오버피팅 |
| `notebooks/part2_모델` | 4 | DNN 회귀 · CNN · RNN |
| `notebooks/part3_생성언어` | 4 | GAN · 트랜스포머 · BERT · 영어 감성분석 |
| `notebooks/part4_비전응용` | 3 | 날씨 분류 · 나이 예측 · CelebA |
| `notebooks/part5_강화학습` | 21 | MDP → DQN → PG/A2C → DDPG → SAC/TAC |
| `notebooks/part6_비전NLP실전` | 16 | Faster R-CNN → YOLO → Video → 말뭉치 정제 |
| `notebooks/부록A_실전프로젝트` | 3 | 포즈 추정 |

---

## 실행 환경

**코랩을 권합니다.** 설치할 것이 없고 GPU 도 쓸 수 있습니다.
장마다 필요한 설치는 노트북 안에 `%pip install` 로 적어 두었습니다.

내 컴퓨터에서 돌리실 경우 알아 둘 것이 있습니다.

| 상황 | 알아 둘 것 |
|---|---|
| GPU 가 없다 | 그대로 돌아갑니다. `.to(device)` 가 CPU 로 잡힐 뿐입니다 |
| 인텔 맥 | 파이토치가 2.2 대에 묶입니다. BERT 장은 `pip install "transformers<5"` 로 낮추세요 |
| GPU 학습이 오래 걸림 | 제5부 SAC 는 CPU 로 약 9분, BERT 는 약 40분입니다. 멈춘 게 아닙니다 |

**"PyTorch is not installed" 인데 파이토치는 깔려 있다면** — 버전 충돌입니다.
`transformers` 5.x 와 파이토치 2.2 대의 조합에서 납니다. `transformers<5` 로 낮추면 됩니다.

---

## 데이터

MNIST·FashionMNIST·CIFAR-10 은 코드가 **자동으로 내려받습니다.**

직접 준비해야 하는 것도 있습니다 — 노트북 안 "이 장에 필요한 데이터" 를 보세요.
COCO8 · UCF101 · 커스텀 이미지셋 등이 해당합니다.

**가중치 파일(`.pth`)과 데이터셋은 이 저장소에 없습니다.** 용량 때문입니다.

---

## 이 저장소는 자동 생성됩니다

원고 저장소에서 `node scripts/build-lab.mjs` 로 만듭니다.
**여기 직접 고치지 마세요** — 다음 생성 때 덮어써집니다.
고칠 것이 있으면 원고 쪽을 고쳐 주세요.

---

*Aebon, Ph.D & Claude Code 협작 전자출판 · © 2026 DreamIT Biz*

코드는 학습 목적으로 자유롭게 쓰셔도 됩니다.
교재 본문(설명·도해)의 저작권은 저작자에게 있습니다.
