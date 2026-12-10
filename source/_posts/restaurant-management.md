---
title: 식당 관리 시스템 — Django 기반 사내 식당 운영 도구
thumbnail: /img/thumbs/restaurant.png
date: 2026-06-01
categories: projects
tags:
  - Python
  - Django
  - SQLite
  - 웹개발
  - 재고관리
---

Django로 구축한 사내 식당 운영 도구. 재고 현황 (바 차트), 냉장고 재고, 근무표, 공지사항, FAQ를 하나의 웹 인터페이스에서 관리합니다.

<a href="/demo-restaurant/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

사내 식당의 일상적인 운영 업무를 웹으로 관리하기 위한 시스템입니다. 재고 품목·냉장고 현황·근무표를 한 곳에서 조회·수정할 수 있으며, 그래프를 통해 재고 수량을 한눈에 파악할 수 있습니다.

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| 백엔드 | **Python / Django** |
| 데이터베이스 | **SQLite 3** |
| 프론트엔드 | Django Template + Chart.js |
| 기타 | 샘플 데이터 자동 생성 (`populate_data.py`) |

---

## 주요 모듈

| 앱 | 역할 |
|----|------|
| `inventory` | 재고 품목, 냉장고 재고, 유제품 관리 |
| `schedule` | 근무표 (날짜·장소·시간·비고) |
| `community` | 공지사항, FAQ |

---

## 주요 화면

| 화면 | 내용 |
|------|------|
| 메인 화면 | 메뉴 카드 대시보드 |
| 재고 현황 | 재고 품목을 수량별 가로 막대 그래프로 표시 |
| 냉장고 현황 | 냉장·주류·전처리(유제품) 섹션 분리 |
| 근무표 | 날짜별 근무 장소·시간 조회 |
| 공지사항 / FAQ | 직원 공지 및 자주 묻는 질문 |

---

## 발표 슬라이드

<a href="/restaurant/" style="display:inline-block;padding:10px 24px;background:#FBBF24;color:#1a1a1a;border-radius:8px;text-decoration:none;font-weight:bold;">📊 식당 관리 시스템 슬라이드 →</a>
