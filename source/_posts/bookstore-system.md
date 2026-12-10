---
title: 온라인 서점 시스템 — Java + MySQL 도서 구매 애플리케이션
thumbnail: /img/thumbs/bookstore.png
date: 2023-01-01
categories: projects
tags:
  - Java
  - MySQL
  - 데스크톱앱
  - 차트
---

Java + MySQL로 구현한 도서 구매 시스템. 회원 로그인, 도서 정보 조회, 수령 기간 선택, 장르별 인기 도서 차트, 친구에게 선물 보내기 기능을 갖춘 데스크톱 애플리케이션.

<a href="/demo-bookstore/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

MySQL과 Java를 연동해 온라인 서점의 주요 기능을 직접 구현한 애플리케이션입니다. DB 연결 로딩 화면부터 도서 구매·선물 보내기까지 전 과정을 담았습니다.

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| 애플리케이션 | **Java** |
| 데이터베이스 | **MySQL** |
| 연동 | JDBC |

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 로그인 / 로딩 | DB 연결 상태를 로딩 화면으로 표시 → 완료 시 메인 화면 이동 |
| 도서 정보 조회 | 선택한 책의 이름·가격·평점 등 상세 정보 조회 (MySQL 연동) |
| 수령 기간 선택 | 달력 UI에서 날짜 클릭 → 구매 정보란에 자동 입력 |
| 인기 도서 차트 | 장르별 구매 횟수를 차트로 시각화, 평점순 목록 제공 |
| 친구에게 선물 | 친구 목록 전체/선택 조회 → 선물 받을 사람 선택 후 전송 |

---

## 화면 흐름

```
로그인 화면 (DB 연결 로딩)
    ↓ 연결 100% 완료 → "연동 끝"
메인 화면
    ├── 구매 책 정보 (이름 · 가격 · 평점)
    │       └── 수령 선호일 → 기간 선택 화면
    ├── 인기 도서 차트 (장르별 구매 횟수 · 평점순)
    └── 친구에게 보내기 (친구 목록 조회 → 선물 전송)
```

---

## 발표 슬라이드

<a href="/bookshop/" style="display:inline-block;padding:10px 24px;background:#FB923C;color:#fff;border-radius:8px;text-decoration:none;font-weight:bold;">📊 온라인 서점 슬라이드 →</a>
