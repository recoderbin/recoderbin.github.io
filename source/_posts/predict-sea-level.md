---
title: 해수면 상승 데이터로 딥러닝 모델 성능 비교 — RNN / ANN / DNN
date: 2025-06-10
categories: projects
tags:
  - Python
  - TensorFlow
  - RNN
  - ANN
  - DNN
  - 딥러닝
  - 데이터분석
---

기후변화 데이터셋을 활용해 해수면 상승에 영향을 주는 요소들을 입력으로 RNN, ANN, DNN 세 가지 딥러닝 모델을 각각 학습하고, MSE와 결정계수(R² Score)를 기준으로 모델별 성능을 비교한 프로젝트입니다.

<!-- more -->

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 목적 | RNN·ANN·DNN 세 모델의 성능을 동일 데이터셋으로 비교 |
| 기간 | 2024.10.21 ~ 2024.12.12 (약 2개월) |
| 환경 | Python, Google Colab |
| 평가 지표 | MSE (Mean Squared Error), R² Score (결정계수) |

---

## 입력 데이터

`climate_change_dataset.csv`에서 아래 항목을 입력값으로 사용합니다.

- 연도, 국가, 평균 기온, CO2 배출량, 강수량, 재생 에너지 사용 비율 등
- 위 요소들이 해수면 상승에 영향을 줄 수 있는 변수로 선정

---

## 모델 구성

**RNN**
```python
rnn_model = Sequential([
    SimpleRNN(50, activation='relu', input_shape=(X_train.shape[1], 1)),
    Dense(1)
])
rnn_model.compile(optimizer='adam', loss='mse', metrics=['mae'])
```

**ANN**
```python
ann_model = Sequential([
    Dense(64, activation='relu', input_shape=(X_train.shape[1],)),
    Dense(32, activation='relu'),
    Dense(1)
])
ann_model.compile(optimizer='adam', loss='mse', metrics=['mae'])
```

**DNN**
```python
dnn_model = Sequential([
    Dense(128, activation='relu', input_shape=(X_train.shape[1],)),
    Dense(64, activation='relu'),
    Dense(32, activation='relu'),
    Dense(1)
])
dnn_model.compile(optimizer='adam', loss='mse', metrics=['mae'])
```

---

## 성능 비교 결과

| 모델 | MSE | R² Score |
|------|-----|----------|
| ANN  | 약 0.67 | -0.144 |
| DNN  | 약 0.55 |  0.055 |
| RNN  | 약 0.53 |  0.087 |

RNN이 세 모델 중 MSE가 가장 낮고 R² Score가 가장 높아 상대적으로 성능이 우수하였으나, 전반적으로 R² Score가 낮아 모델 개선의 여지가 있습니다.

---

## 주요 작업 내용

1. ANN·RNN·DNN 모델을 각각 구축
2. 연도별 해수면 데이터를 각 모델에 학습
3. 결정계수(R²)와 MSE를 각각 구한 뒤 성능 비교

---

## 기술 스택

`Python` `TensorFlow/Keras` `SimpleRNN` `Dense` `pandas` `NumPy` `scikit-learn` `Google Colab`

---

## GitHub

[github.com/recoderbin/predictSeaLevel](https://github.com/recoderbin/predictSeaLevel)
