---
title: Oracle Cafe — 웹 기반 카페 키오스크 (팀 프로젝트)
thumbnail: /img/thumbs/kiosk.png
date: 2025-12-01
categories: projects
tags:
  - Java
  - JSP
  - Servlet
  - MySQL
  - AJAX
  - 웹개발
---

팀 프로젝트(2인)로 구현한 웹 기반 카페 키오스크. 회원/비회원 로그인, 메뉴 조회, AJAX 장바구니, 주문·결제·스탬프 적립까지 MVC 패턴으로 풀스택 구현.

<a href="/demo-kiosk/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

일상에서 쉽게 접하는 카페 키오스크를 직접 구현해 DB 연동 웹 개발을 학습했습니다. JSP(View) + Servlet(Controller) + DAO(Model) MVC 구조로 설계했습니다.

| 항목 | 내용 |
|------|------|
| 팀 | 김동준, 최영준 |
| 기술 | Java EE, JSP, Servlet, MySQL |
| 서버 | Apache Tomcat 10.1 |
| IDE | Eclipse IDE |

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| View | **JSP** (login.jsp, menu.jsp) |
| Controller | **Java Servlet** (LoginServlet, MenuServlet, CartServlet, OrderServlet) |
| Model | **DTO** (Menu.java, Customer.java, ShoppingCart.java) |
| 데이터베이스 | **MySQL** (ALL_MENU, CUSTOMER, SHOPPINGCART, ORDERS) |
| 비동기 통신 | **AJAX** (장바구니 추가·수정·삭제) |

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 로그인 / 비회원 주문 | DB 대조 로그인 + `formnovalidate` 비회원 세션 |
| 메뉴 조회 | ALL_MENU 테이블 → JSP 카드 UI |
| AJAX 장바구니 | 페이지 새로고침 없이 추가·수량 변경·삭제 |
| 결제 & 스탬프 | 주문 금액 계산 → ORDERS 기록 → 스탬프(PC) +1 트랜잭션 |

---

## Servlet 역할

| Servlet | 역할 |
|---------|------|
| `LoginServlet` | ID/PW 검증 → 세션 생성 (회원 / 게스트) |
| `MenuServlet` | 메뉴 목록 + 로그인 사용자 장바구니 로딩 |
| `CartServlet` | AJAX INSERT / UPDATE / DELETE |
| `OrderServlet` | 결제 트랜잭션 (ORDERS 기록 + 스탬프 적립 + 장바구니 초기화) |

---

## 발표 슬라이드

<a href="/kiosk/" style="display:inline-block;padding:10px 24px;background:#A78BFA;color:#fff;border-radius:8px;text-decoration:none;font-weight:bold;">📊 Oracle Cafe 슬라이드 →</a>

---

## 후기

비동기 통신(AJAX)과 클라이언트-서버 데이터 흐름 제어가 주요 난관이었습니다. 팀원과 협업하며 트랜잭션 처리(결제 → 스탬프 적립 → 장바구니 초기화)를 원자적으로 묶는 로직을 구현하면서 DB 트랜잭션의 중요성을 직접 경험했습니다.
