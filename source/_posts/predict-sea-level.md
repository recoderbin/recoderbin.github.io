---
title: 해수면 상승 예측 — RNN/LSTM 시계열 모델
date: 2025-06-10
categories: projects
tags:
  - Python
  - TensorFlow
  - LSTM
  - RNN
  - 시계열
  - 데이터분석
---

기후변화 데이터셋으로 해수면 상승을 예측하는 시계열 딥러닝 모델. SimpleRNN과 LSTM 두 아키텍처를 비교 실험합니다.

<!-- more -->

## 프로젝트 개요

기후변화 데이터(`climate_change_dataset.csv`)를 연도·국가 기준으로 집계하고, 시계열 시퀀스로 변환하여 해수면 상승 추이를 예측합니다. SimpleRNN과 LSTM 모델을 각각 학습해 성능을 비교합니다.

---

## 모델 아키텍처

**SimpleRNN**
```
Input → SimpleRNN(64) → Dropout → Dense(1)
```

**LSTM**
```
Input → LSTM(64) → Dropout → Dense(1)
```

두 모델 모두 EarlyStopping 콜백으로 과적합을 방지하고, MSE와 R² Score로 성능을 평가합니다.

---

## 데이터 처리

```python
import pandas as pd
from sklearn.preprocessing import MinMaxScaler

df = pd.read_csv("climate_change_dataset.csv")

# 연도·국가 기준 평균 집계
df_grouped = df.groupby(["Year", "Country"]).mean().reset_index()

# MinMaxScaler 정규화
scaler = MinMaxScaler()
scaled = scaler.fit_transform(df_grouped[features])

# 시계열 시퀀스 생성
def create_sequences(data, seq_len=10):
    X, y = [], []
    for i in range(len(data) - seq_len):
        X.append(data[i:i+seq_len])
        y.append(data[i+seq_len])
    return np.array(X), np.array(y)
```

---

## 성능 평가

| 모델 | MSE | R² Score |
|------|-----|----------|
| SimpleRNN | - | - |
| LSTM | - | - |

---

## 기술 스택

`Python` `TensorFlow/Keras` `SimpleRNN` `LSTM` `pandas` `NumPy` `scikit-learn` `matplotlib`

## GitHub

[github.com/recoderbin/predictSeaLevel](https://github.com/recoderbin/predictSeaLevel)
