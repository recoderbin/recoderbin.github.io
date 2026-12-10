---
title: 위험 야생동물 인식 — SIFT 특징점 매칭
thumbnail: /img/thumbs/wildlife.png
date: 2025-06-10
categories: projects
tags:
  - Python
  - OpenCV
  - SIFT
  - 컴퓨터비전
  - PyQt5
---

SIFT 특징점 매칭 알고리즘으로 멧돼지·고라니·까치 등 위험 야생동물을 실시간 인식하고 경고음을 재생하는 GUI 애플리케이션입니다.

<a href="/demo-wildlife/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

SIFT(Scale-Invariant Feature Transform)를 사용해 야생동물을 인식합니다. 이미지·영상 파일·웹캠 세 가지 입력 방식을 PyQt5 GUI로 제공하며, 위험 동물 인식 시 경고음을 재생합니다.

---

## 인식 대상 클래스

| 클래스 | 종류 |
|--------|------|
| 멧돼지 | 위험 동물 |
| 고라니 | 위험 동물 |
| 까치 | 조류 |
| 사람 | 비교 기준 |

---

## SIFT 매칭 원리

```
1. 등록 단계
   클래스별 폴더의 이미지 → 그레이스케일 변환
   → SIFT.detectAndCompute() → keypoint + descriptor 추출·저장

2. 인식 단계
   입력 프레임 → 그레이스케일 변환
   → SIFT.detectAndCompute()
   → 저장된 descriptor와 BFMatcher 매칭
   → 매칭 수 최다 클래스 → 종 판별
```

```python
import cv2
import numpy as np

sift = cv2.SIFT_create()
bf = cv2.BFMatcher()

def register_images(class_dir):
    descriptors = {}
    for cls in os.listdir(class_dir):
        imgs = glob(f"{class_dir}/{cls}/*.jpg")
        descs = []
        for img_path in imgs:
            img = cv2.imread(img_path, cv2.IMREAD_GRAYSCALE)
            _, des = sift.detectAndCompute(img, None)
            descs.append(des)
        descriptors[cls] = descs
    return descriptors

def recognize(frame, descriptors):
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    _, des_query = sift.detectAndCompute(gray, None)
    scores = {}
    for cls, descs in descriptors.items():
        total = 0
        for des in descs:
            matches = bf.knnMatch(des_query, des, k=2)
            good = [m for m, n in matches if m.distance < 0.75 * n.distance]
            total += len(good)
        scores[cls] = total
    return max(scores, key=scores.get)
```

---

## 주요 기능

- **이미지 등록** (`signFunction`) — 클래스별 이미지 폴더에서 descriptor 사전 추출
- **영상 인식** (`roadFunction`) — 동영상 파일을 프레임 단위로 분석
- **웹캠 실시간 인식** (`webcamFunction`) — 카메라 스트림 실시간 처리
- **경고음** — `playsound` + `threading`으로 인식과 동시에 비동기 재생

---

## 기술 스택

`Python` `OpenCV` `SIFT` `PyQt5` `NumPy` `playsound` `threading`

## GitHub

[github.com/recoderbin/detectDangerousWildAnimal](https://github.com/recoderbin/detectDangerousWildAnimal)
