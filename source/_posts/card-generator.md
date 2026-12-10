---
title: Business Card Generator — 실시간 명함 이미지 생성기
thumbnail: /img/thumbs/cardgen.png
date: 2026-06-02
categories: projects
tags:
  - Python
  - Flask
  - PIL
  - Docker
  - Canvas
  - 웹개발
---

Flask + Pillow로 구현한 명함 이미지 생성 웹앱. Canvas API로 실시간 미리보기를 제공하고, 서버에서 동일 레이아웃을 900×500 고해상도 PNG로 출력합니다.

<a href="/demo-cardgen/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

빌드 도구 없는 순수 Vanilla JS Canvas로 드래그 앤 드롭 실시간 편집을 구현하고, 백엔드에서 Flask + Pillow로 PNG를 생성합니다. Classic / Dark / Modern 3가지 템플릿을 제공합니다.

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| 백엔드 | **Python 3.9 / Flask / Pillow (PIL)** |
| 프론트엔드 | **HTML5 + CSS3 + Vanilla JS** |
| 그래픽 | **Canvas 2D API** (미리보기) + **PIL ImageDraw** (최종 출력) |
| 한글 폰트 | NanumGothic TTF (서버), Noto Sans KR (미리보기) |
| 인프라 | **Docker Compose** (포트 8082 → 5000) |

---

## 구조

```
app.py          Flask 백엔드 — POST /generate → PNG 반환
templates/
  index.html    Canvas 실시간 편집 SPA (739줄, 빌드 도구 없음)
static/
  font.ttf      NanumGothic (서버 PIL 렌더링용)
Dockerfile      python:3.9-slim 기반
```

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 실시간 미리보기 | Canvas 2D API로 텍스트 위치·크기 즉시 반영 |
| 드래그 앤 드롭 | 각 텍스트 요소를 마우스로 직접 이동 |
| 템플릿 3종 | Classic (흰 배경 + 보라 세로 바), Dark (다크 + 하단 바), Modern (그라디언트 헤더) |
| PNG 다운로드 | 서버 PIL로 900×500 고해상도 출력, 한국어 지원 |

---

## 핵심 구현 — Canvas ↔ PIL 좌표 변환

Canvas의 텍스트 baseline 기준 Y좌표와 PIL의 top-left 기준 Y좌표 사이의 변환:

```python
def canvas_y_to_pil(canvas_y, font_size):
    return int(canvas_y - font_size * 0.78)  # baseline → top-left 보정
```

---

## 발표 슬라이드

<a href="/cardgen/" style="display:inline-block;padding:10px 24px;background:#34D399;color:#fff;border-radius:8px;text-decoration:none;font-weight:bold;">📊 명함 생성기 슬라이드 →</a>
