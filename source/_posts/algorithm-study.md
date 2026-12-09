---
title: CMD 동아리(Python 알고리즘 학습)
date: 2025-01-10
categories: study
tags:
  - 알고리즘
  - Python
  - 코딩테스트
---

백준 등 알고리즘 문제를 풀며 기록한 풀이 모음. 그리디, 스택, 정렬, 시뮬레이션 유형을 중심으로 정리했습니다.
정렬 알고리즘 동작 과정을 브라우저에서 직접 시각화하는 인터랙티브 데모도 함께 제공합니다.


<!-- more -->

## 풀이 목록

| 문제 | 유형 |
|------|------|
| 거스름돈 | 그리디 |
| 공 바꾸기 | 시뮬레이션 |
| 과제 안 한 사람 | 집합 |
| 괄호 | 스택 |
| 덩치 | 완전탐색 |
| 막대기 | 스택 |
| 보물 | 그리디 |
| 영화 감독 숌 | 완전탐색 |
| 전자레인지 | 그리디 |
| 카드2 | 큐 |

---

## 예시 — 괄호 (스택)

```python
import sys
input = sys.stdin.readline

def check(s):
    stack = []
    for c in s:
        if c == '(':
            stack.append(c)
        else:
            if not stack:
                return "NO"
            stack.pop()
    return "YES" if not stack else "NO"

T = int(input())
for _ in range(T):
    print(check(input().rstrip()))
```

---

## 예시 — 카드2 (큐)

```python
from collections import deque

N = int(input())
cards = deque(range(1, N + 1))

while len(cards) > 1:
    cards.popleft()          # 맨 위 카드 버리기
    cards.append(cards.popleft())  # 다음 카드 맨 아래로

print(cards[0])
```

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/algorithm/" target="_blank" style="display:inline-block; padding:8px 20px; background:#701A75; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## GitHub

[github.com/recoderbin/algorithm-study](https://github.com/recoderbin/algorithm-study)

---

## 이 학습을 바탕으로 만든 팀 프로젝트

동아리에서 배운 선형 탐색·나머지 연산·큐 자료구조를 실제 서비스에 적용해보기 위해 팀원 5명과 함께 주차장 무인 키오스크를 개발했습니다.

<a href="/projects/parking-kiosk/" style="display:inline-block;padding:8px 20px;background:#1e40af;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🅿 주차장 무인 키오스크 프로젝트 보기 →</a>
