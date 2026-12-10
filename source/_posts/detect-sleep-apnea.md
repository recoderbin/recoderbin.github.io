---
title: 수면 무호흡 탐지 — 신경망 분류 모델
thumbnail: /img/thumbs/sleep.png
date: 2025-06-10
categories: projects
tags:
  - Python
  - TensorFlow
  - 분류
  - 머신러닝
  - 헬스케어
---

Sleep Health & Lifestyle 데이터셋으로 수면 장애(정상 / 수면무호흡 / 불면증)를 분류하는 신경망 모델입니다.

<a href="/demo-sleep/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

수면 건강과 생활 습관 데이터를 기반으로 수면 장애 여부와 종류를 예측합니다. Dense 레이어 3층의 Sequential 모델을 사용하며, 범주형·수치형 특성을 각각 다르게 전처리합니다.

---

## 모델 구조

```python
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Dense

model = Sequential([
    Dense(64, activation='relu', input_shape=(n_features,)),
    Dense(32, activation='relu'),
    Dense(3, activation='softmax')   # 정상 / 수면무호흡 / 불면증
])

model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)
model.fit(X_train, y_train, epochs=30)
```

---

## 데이터 전처리

| 컬럼 유형 | 처리 방법 |
|-----------|-----------|
| 수치형 (Age, Sleep Duration 등) | StandardScaler 정규화 |
| 범주형 (Gender, Occupation, BMI Category, Blood Pressure) | OneHotEncoder 인코딩 |
| 타깃 (Sleep Disorder) | LabelEncoder → 0/1/2 |

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder, LabelEncoder

preprocessor = ColumnTransformer([
    ('num', StandardScaler(), numeric_cols),
    ('cat', OneHotEncoder(), categorical_cols)
])

X = preprocessor.fit_transform(df[features])
y = LabelEncoder().fit_transform(df['Sleep Disorder'])
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
```

---

## 분류 클래스

- **0**: 정상 (None)
- **1**: 수면 무호흡 (Sleep Apnea)
- **2**: 불면증 (Insomnia)

---

## 기술 스택

`Python` `TensorFlow/Keras` `pandas` `scikit-learn` `StandardScaler` `OneHotEncoder`

## GitHub

[github.com/recoderbin/detectSleepApnea](https://github.com/recoderbin/detectSleepApnea)
