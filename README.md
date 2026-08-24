# AI 대학원 진학 준비 — 코드 저장소

인공지능 대학원 진학을 목표로 공부하며 구현한 코드들을 정리하는 저장소입니다.
학습 로드맵과 진행률 대시보드는 별도로 관리합니다 (레포에는 코드/노트만 둡니다).

## 구성

| 폴더 | 내용 |
| --- | --- |
| `linear-algebra/` | 선형대수학 개념 구현 (고유값 분해, SVD, 벡터공간 등) |
| `statistics-islr/` | *An Introduction to Statistical Learning* (ISLR) 예제 및 연습문제 |
| `models/cnn/` | CNN 아키텍처 직접 구현 (LeNet → ResNet 순서로 확장 예정) |
| `models/transformer/` | Transformer 아키텍처 직접 구현 (Attention → Encoder-Decoder) |
| `models/attention-basics/` | Transformer로 가기 전 어텐션 메커니즘만 따로 뜯어보는 미니 구현 |

## 학습 순서

1. **선형대수학** — 벡터/행렬 연산, 고유값·고유벡터, SVD
2. **통계학 (ISLR)** — 회귀, 분류, 리샘플링, 트리 기반 모델
3. **CNN 구현** — 합성곱, 풀링부터 시작해 이미지 분류 모델까지
4. **Transformer 구현** — Self-Attention부터 시작해 전체 인코더-디코더까지

## 사용 스택

- Python 3.x, NumPy, PyTorch
- Jupyter Notebook (탐색/실험용), `.py` 스크립트 (정리된 구현용)

## 참고 자료

- ISLR (An Introduction to Statistical Learning): https://www.statlearning.com/
- Attention Is All You Need (Transformer 원 논문): https://arxiv.org/abs/1706.03762
- 3Blue1Brown 선형대수 시리즈: https://www.3blue1brown.com/topics/linear-algebra
