---
title: Arduino DC 모터 제어
date: 2023-12-30
categories: projects
tags:
  - Arduino
  - 임베디드
  - C++
  - 모터제어
---

Arduino와 AFMotor 라이브러리를 사용해 DC 모터 2개를 제어하는 프로그램. 전진·후진·좌회전·우회전을 시퀀스로 동작시킵니다.

<!-- more -->

## 프로젝트 개요

Arduino Uno와 모터 드라이버 쉴드(Adafruit Motor Shield)를 연결해 DC 모터 2개를 제어합니다. 순서대로 전진 → 정지 → 후진 → 정지 → 좌회전 → 정지 → 우회전을 반복 실행합니다.

---

## 동작 시퀀스

```
전진 (2초) → 정지 (0.5초)
후진 (2초) → 정지 (0.5초)
좌회전 (1초) → 정지 (0.5초)
우회전 (1초) → 정지 (0.5초)
→ 반복
```

---

## 코드

```cpp
#include <AFMotor.h>

AF_DCMotor motor1(2);   // M2 포트
AF_DCMotor motor2(1);   // M1 포트

int spd    = 4000;   // 최대 속도
int minspd = 50;     // 최소 속도 (회전 시 한쪽 감속)

void loop() {
    forward();  delay(2000);
    sstop();    delay(500);
    back();     delay(2000);
    sstop();    delay(500);
    left();     delay(1000);
    sstop();    delay(500);
    right();    delay(1000);
    sstop();    delay(500);
}

void forward() {
    motor1.setSpeed(spd); motor1.run(FORWARD);
    motor2.setSpeed(spd); motor2.run(FORWARD);
}

void left() {
    motor1.setSpeed(minspd); motor1.run(FORWARD);  // 왼쪽 감속
    motor2.setSpeed(spd);    motor2.run(FORWARD);
}
```

좌회전은 왼쪽 모터를 `minspd(50)`로 줄이고 오른쪽은 `spd(4000)` 유지해 속도 차로 방향 전환합니다.

---

## 하드웨어 구성

| 부품 | 역할 |
|------|------|
| Arduino Uno | 메인 컨트롤러 |
| Adafruit Motor Shield | DC 모터 드라이버 |
| DC Motor × 2 | M1, M2 포트 연결 |

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/bookstore/" target="_blank" style="display:inline-block; padding:8px 20px; background:#92400E; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## 기술 스택

`Arduino` `C++` `AFMotor` `Adafruit Motor Shield`

## GitHub

[github.com/recoderbin/BookStore_web](https://github.com/recoderbin/BookStore_web)
