# PyTorch Study — 실습 노트북

**《파이토치 기초부터 강화학습까지》 교재의 실습 코드**입니다.
설치 없이 **구글 코랩에서 바로** 열어 실행할 수 있습니다.

> 이애본 (Aebon, Ph.D) · DreamIT Biz
> 교재 · 학습 사이트: https://pytorch-study.dreamitbiz.com

---

## 이 저장소에 있는 것 / 없는 것

**있는 것** — 실행할 코드 전부(주석 포함)와 절 제목 · 학습 목표
**없는 것** — 개념 설명 · 수식 유도 · 도해

설명은 학습 사이트에 있습니다. 노트북 첫 칸의 링크가 그 장으로 갑니다.
**코드 안의 주석은 그대로 두었으니** 한 줄씩 읽으며 따라오시면 대부분 이해됩니다.

---

## 코랩에서 여는 법

아래 표의 **[코랩에서 열기]** 를 누르면 됩니다. 주소는 이런 꼴입니다.

```
https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch03.ipynb
```

파일 이름은 장 번호입니다 — `ch03.ipynb` 는 3장, `a1.ipynb` 는 부록 A-1, `b1.ipynb` 는 부록 B-1 입니다.

> **처음이라면** — 코랩에서 연 노트북은 읽기 전용입니다.
> [파일] → [드라이브에 사본 저장]을 누르면 내 것이 되어 마음대로 고칠 수 있습니다.

---

## 노트북 63개

### 제1부 파이토치 기초

텐서에서 신경망까지

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 1장 | [파이토치 개요 및 설치](https://pytorch-study.dreamitbiz.com/#/ch/1-1) | `ch01.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch01.ipynb) |
| 2장 | [딥러닝 및 머신러닝 이론](https://pytorch-study.dreamitbiz.com/#/ch/1-2) | `ch02.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch02.ipynb) |
| 3장 | [텐서(Tensor)](https://pytorch-study.dreamitbiz.com/#/ch/1-3) | `ch03.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch03.ipynb) |
| 4장 | [자동미분 및 손실 함수](https://pytorch-study.dreamitbiz.com/#/ch/1-4) | `ch04.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch04.ipynb) |
| 5장 | [선형회귀 및 로지스틱회귀](https://pytorch-study.dreamitbiz.com/#/ch/1-5) | `ch05.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch05.ipynb) |
| 6장 | [신경망 구조 및 모듈](https://pytorch-study.dreamitbiz.com/#/ch/1-6) | `ch06.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch06.ipynb) |
| 7장 | [활성화 함수(Activation Function)](https://pytorch-study.dreamitbiz.com/#/ch/1-7) | `ch07.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch07.ipynb) |
| 8장 | [순전파 및 역전파](https://pytorch-study.dreamitbiz.com/#/ch/1-8) | `ch08.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch08.ipynb) |
| 9장 | [오버피팅 문제 해결](https://pytorch-study.dreamitbiz.com/#/ch/1-9) | `ch09.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch09.ipynb) |

### 제2부 딥러닝 모델

DNN · CNN · RNN

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 10장 | [심층신경망(DNN)을 이용한 회귀](https://pytorch-study.dreamitbiz.com/#/ch/2-1) | `ch10.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch10.ipynb) |
| 11장 | [CNN 모델: MNIST 손글씨 숫자 분류](https://pytorch-study.dreamitbiz.com/#/ch/2-2) | `ch11.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch11.ipynb) |
| 12장 | [CNN 모델: FashionMNIST 옷 그림 분류](https://pytorch-study.dreamitbiz.com/#/ch/2-3) | `ch12.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch12.ipynb) |
| 13장 | [순환 신경망(RNN)으로 시퀀스 다루기](https://pytorch-study.dreamitbiz.com/#/ch/2-4) | `ch13.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch13.ipynb) |

### 제3부 생성·언어 모델

GAN · 트랜스포머 · BERT

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 14장 | [GAN 모델: 이미지 생성](https://pytorch-study.dreamitbiz.com/#/ch/3-1) | `ch14.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch14.ipynb) |
| 15장 | [트랜스포머와 작은 챗봇 만들기](https://pytorch-study.dreamitbiz.com/#/ch/3-2) | `ch15.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch15.ipynb) |
| 16장 | [BERT: 사전학습 모델을 불러와 미세조정하기](https://pytorch-study.dreamitbiz.com/#/ch/3-3) | `ch16.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch16.ipynb) |
| 17장 | [영어 리뷰 감성 분석 (허깅페이스 datasets)](https://pytorch-study.dreamitbiz.com/#/ch/3-4) | `ch17.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch17.ipynb) |

### 제4부 비전 응용

분류 · 회귀 · 생성 실전

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 18장 | [날씨 사진 분류: 폴더에 든 사진과 전이 학습](https://pytorch-study.dreamitbiz.com/#/ch/4-1) | `ch18.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch18.ipynb) |
| 19장 | [꽃 사진 분류: 102가지 종류와 미리 뽑아 둔 특성](https://pytorch-study.dreamitbiz.com/#/ch/4-2) | `ch19.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch19.ipynb) |
| 20장 | [반려동물 사진 분류: 한 사진에 답이 둘인 모델](https://pytorch-study.dreamitbiz.com/#/ch/4-3) | `ch20.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch20.ipynb) |
| 21장 | [음식 사진 분류: 큰 데이터에서 골라 실험하고 미세조정 다듬기](https://pytorch-study.dreamitbiz.com/#/ch/4-4) | `ch21.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch21.ipynb) |

### 제5부 강화학습

MDP 에서 SAC/TAC 까지

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 22장 | [강화학습의 시작: 여러 팔 밴딧과 ε-탐욕](https://pytorch-study.dreamitbiz.com/#/ch/5-1) | `ch22.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch22.ipynb) |
| 23장 | [상태가 있는 문제: 마르코프 결정 과정과 4 × 4 격자 세계](https://pytorch-study.dreamitbiz.com/#/ch/5-2) | `ch23.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch23.ipynb) |
| 24장 | [정책 평가: 벨만 기대 방정식으로 상태 가치 계산하기](https://pytorch-study.dreamitbiz.com/#/ch/5-3) | `ch24.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch24.ipynb) |
| 25장 | [가장 좋은 정책 찾기: 정책 반복과 가치 반복](https://pytorch-study.dreamitbiz.com/#/ch/5-4) | `ch25.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch25.ipynb) |
| 26장 | [모델 없이 가치 추정하기: 몬테카를로와 시간차(TD) 방법](https://pytorch-study.dreamitbiz.com/#/ch/5-5) | `ch26.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch26.ipynb) |
| 27장 | [상태 가치에서 행동 가치로: SARSA 와 Q-러닝의 갱신 식](https://pytorch-study.dreamitbiz.com/#/ch/5-6) | `ch27.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch27.ipynb) |
| 28장 | [절벽 걷기에서 견주는 두 방법: SARSA 와 Q-러닝의 구현](https://pytorch-study.dreamitbiz.com/#/ch/5-7) | `ch28.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch28.ipynb) |
| 29장 | [표에서 신경망으로: DQN 의 생각과 경험 재현 버퍼](https://pytorch-study.dreamitbiz.com/#/ch/5-8) | `ch29.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch29.ipynb) |
| 30장 | [목표값 계산하기: 타깃 네트워크와 Double DQN](https://pytorch-study.dreamitbiz.com/#/ch/5-9) | `ch30.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch30.ipynb) |
| 31장 | [강화학습에 쓰는 파이토치: Q 네트워크와 한 번의 갱신, 행동의 확률 분포](https://pytorch-study.dreamitbiz.com/#/ch/5-10) | `ch31.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch31.ipynb) |
| 32장 | [DQN 의 구현: CartPole 에서 DQN 과 Double DQN 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/5-11) | `ch32.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch32.ipynb) |
| 33장 | [정책 경사: REINFORCE 로 CartPole 의 정책을 직접 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/5-12) | `ch33.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch33.ipynb) |
| 34장 | [Actor-Critic: 정책과 가치를 함께 내놓는 신경망과 손실의 세 항](https://pytorch-study.dreamitbiz.com/#/ch/5-13) | `ch34.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch34.ipynb) |
| 35장 | [A2C 의 구현: CartPole 에서 Actor-Critic 을 끝까지 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/5-14) | `ch35.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch35.ipynb) |
| 36장 | [연속 행동으로 넘어가기: DDPG 의 Actor 와 Critic, 타깃 네트워크의 소프트 업데이트](https://pytorch-study.dreamitbiz.com/#/ch/5-15) | `ch36.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch36.ipynb) |
| 37장 | [DDPG 의 구현: Pendulum 에서 Actor 와 Critic 을 함께 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/5-16) | `ch37.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch37.ipynb) |
| 38장 | [최대 엔트로피 강화학습: 보상에 엔트로피를 더한 목표와 온도 alpha](https://pytorch-study.dreamitbiz.com/#/ch/5-17) | `ch38.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch38.ipynb) |
| 39장 | [SAC 의 확률적 Actor: 평균과 표준편차를 내놓는 신경망, 재매개변수화, tanh 와 로그 확률 보정](https://pytorch-study.dreamitbiz.com/#/ch/5-18) | `ch39.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch39.ipynb) |
| 40장 | [q-로그와 Tsallis 엔트로피: 로그를 바꾼 엔트로피와 확률이 0이 되는 정책](https://pytorch-study.dreamitbiz.com/#/ch/5-19) | `ch40.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch40.ipynb) |
| 41장 | [SAC 의 구현: Pendulum 에서 Critic 둘과 온도를 함께 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/5-20) | `ch41.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch41.ipynb) |
| 42장 | [TAC 의 구현: SAC 의 2줄을 q-로그로 바꾸어 Pendulum 에서 비교하고 5부를 돌아보기](https://pytorch-study.dreamitbiz.com/#/ch/5-21) | `ch42.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch42.ipynb) |

### 제6부 비전·NLP 실전

Faster R-CNN → YOLO → Video → 말뭉치

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 43장 | [이미지 과제의 종류와 라벨: 사진 1장에 분류 · 탐지 · 분할의 라벨 그려 보기](https://pytorch-study.dreamitbiz.com/#/ch/6-1) | `ch43.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch43.ipynb) |
| 44장 | [사전학습된 Faster R-CNN: 구조를 읽고 출력 층을 2종용으로 바꾸기](https://pytorch-study.dreamitbiz.com/#/ch/6-2) | `ch44.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch44.ipynb) |
| 45장 | [모델이 받는 것 알아내기: 학습 모드의 입력과 사진 목록 파일](https://pytorch-study.dreamitbiz.com/#/ch/6-3) | `ch45.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch45.ipynb) |
| 46장 | [사진과 상자를 함께 변형하기: PetHeadDataset 과 DataLoader](https://pytorch-study.dreamitbiz.com/#/ch/6-4) | `ch46.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch46.ipynb) |
| 47장 | [탐지 모델 학습하기: 손실 4가지를 더해 학습하고 IoU 로 평가하기](https://pytorch-study.dreamitbiz.com/#/ch/6-5) | `ch47.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch47.ipynb) |
| 48장 | [학습한 가중치로 머리 찾기: 겹친 상자 정리하기와 문턱 정하기](https://pytorch-study.dreamitbiz.com/#/ch/6-6) | `ch48.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch48.ipynb) |
| 49장 | [YOLO 모델의 Input 분석하기](https://pytorch-study.dreamitbiz.com/#/ch/6-7) | `ch49.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch49.ipynb) |
| 50장 | [YOLO 모델에 맞게 데이터 변형하기](https://pytorch-study.dreamitbiz.com/#/ch/6-8) | `ch50.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch50.ipynb) |
| 51장 | [YOLO 모델 학습하기](https://pytorch-study.dreamitbiz.com/#/ch/6-9) | `ch51.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch51.ipynb) |
| 52장 | [YOLO 모델의 가중치로 추론 수행하기](https://pytorch-study.dreamitbiz.com/#/ch/6-10) | `ch52.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch52.ipynb) |
| 53장 | [Video 모델 선정 및 모델 input 분석하기](https://pytorch-study.dreamitbiz.com/#/ch/6-11) | `ch53.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch53.ipynb) |
| 54장 | [Video 모델의 학습 수행하기](https://pytorch-study.dreamitbiz.com/#/ch/6-12) | `ch54.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch54.ipynb) |
| 55장 | [Video 모델의 학습 수행하기](https://pytorch-study.dreamitbiz.com/#/ch/6-13) | `ch55.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch55.ipynb) |
| 56장 | [말뭉치 정제하기_영어 자연어의 전처리](https://pytorch-study.dreamitbiz.com/#/ch/6-14) | `ch56.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch56.ipynb) |
| 57장 | [말뭉치 정제하기_한국어 자연어의 전처리](https://pytorch-study.dreamitbiz.com/#/ch/6-15) | `ch57.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch57.ipynb) |
| 58장 | [웹에서 글 모아 워드클라우드 만들기](https://pytorch-study.dreamitbiz.com/#/ch/6-16) | `ch58.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/ch58.ipynb) |

### 부록 A · 포즈 추정

안내 없이 처음부터

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 부록 A-1 | [사람의 자세 알아내기](https://pytorch-study.dreamitbiz.com/#/ch/A-1) | `a1.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/a1.ipynb) |
| 부록 A-2 | [모바일넷 기반 포즈 추정 모델](https://pytorch-study.dreamitbiz.com/#/ch/A-2) | `a2.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/a2.ipynb) |
| 부록 A-3 | [훈련과 검증](https://pytorch-study.dreamitbiz.com/#/ch/A-3) | `a3.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/a3.ipynb) |

### 부록 B · 얼굴 이미지 실습

웹에서만 제공 — 책에는 싣지 않습니다. 데이터는 공식 배포처에서 직접 받습니다.

| 장 | 제목 | 노트북 | 코랩 |
|---|---|---|---|
| 부록 B-1 | [얼굴로 나이 예측](https://pytorch-study.dreamitbiz.com/#/ch/B-1) | `b1.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/b1.ipynb) |
| 부록 B-2 | [CelebA를 이용한 이미지 분류](https://pytorch-study.dreamitbiz.com/#/ch/B-2) | `b2.ipynb` | [코랩에서 열기](https://colab.research.google.com/github/dreamitbiz/pytorch-study-lab/blob/main/b2.ipynb) |

---

## 실행 환경

**코랩을 권합니다.** 설치할 것이 없고 GPU 도 쓸 수 있습니다.
장마다 필요한 설치는 노트북 안에 `%pip install` 로 적어 두었습니다.

내 컴퓨터에서 돌리실 경우 알아 둘 것이 있습니다.

| 상황 | 알아 둘 것 |
|---|---|
| GPU 가 없다 | 그대로 돌아갑니다. `.to(device)` 가 CPU 로 잡힐 뿐입니다 |
| 인텔 맥 | 파이토치가 2.2 대에 묶입니다. BERT 장은 `pip install "transformers<5"` 로 낮추세요 |
| 학습이 오래 걸림 | 제5부 SAC 는 CPU 로 약 9분, BERT 는 약 40분입니다. 멈춘 게 아닙니다 |

**"PyTorch is not installed" 인데 파이토치는 깔려 있다면** — 버전 충돌입니다.
`transformers` 5.x 와 파이토치 2.2 대의 조합에서 납니다. `transformers<5` 로 낮추면 됩니다.

---

## 데이터

MNIST · FashionMNIST · CIFAR-10 은 코드가 **자동으로 내려받습니다.**

직접 준비해야 하는 것도 있습니다 — 노트북 안 "이 장에 필요한 데이터" 를 보세요.
COCO8 · UCF101 · 커스텀 이미지셋 등이 해당합니다.

**가중치 파일(`.pth`)과 데이터셋은 이 저장소에 없습니다.** 용량 때문입니다.

---

## 이 저장소는 자동 생성됩니다

원고 저장소에서 만들어 올립니다. **여기 직접 고치지 마세요** — 다음 생성 때 덮어써집니다.

---

*이애본 (Aebon, Ph.D) · © 2026 DreamIT Biz*

코드는 학습 목적으로 자유롭게 쓰셔도 됩니다.
교재 본문(설명 · 도해)의 저작권은 저작자에게 있습니다.
