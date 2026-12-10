---
title: 쓰레기 무단투기 신고 시스템
thumbnail: /img/thumbs/trash.png
date: 2023-06-29
categories: projects
tags:
  - Java
  - JSP
  - MySQL
  - Servlet
  - 웹개발
---

CCTV 연동 기반 쓰레기 무단투기 신고 및 처리 웹 시스템. 주민 신고 → 관리자 승인 → 처리 완료 워크플로우를 JSP + Servlet + MySQL로 구현했습니다.

<a href="/demo-trash/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#1B4332;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

쓰레기 무단투기 현장을 주민이 신고하면 관리자가 확인·승인하고, 처리 결과를 열람할 수 있는 민원 관리 시스템입니다. CCTV 화면 연동과 신고 게시판을 함께 제공합니다.

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 회원 관리 | 가입 / 로그인 / 정보 수정 / 탈퇴 |
| 신고(Report) | 무단투기 현장 신고 접수 / 조회 / 검색 |
| 승인(Approve) | 관리자 신고 내용 검토 및 승인 처리 |
| 열람(Open) | 처리 완료된 신고 내역 공개 조회 |
| 게시판(BBS) | 커뮤니티 게시판 (글쓰기/수정/삭제/검색) |
| 관리자 | 사용자 관리, CCTV 화면 조회 |

---

## 신고 처리 워크플로우

```
주민
 │ 신고 접수 (report/reportForm.jsp)
 ▼
신고 목록 (report/search.jsp)
 │
 ▼
관리자 검토 (admin/AdminAcceptForm.jsp)
 │ 승인 (approve.jsp)
 ▼
처리 완료 → 열람 공개 (open/openForm.jsp)
```

---

## 디렉토리 구조

```
WebContent/
├── report/        # 신고 접수 · 조회
├── approve.jsp    # 승인 처리
├── open/          # 처리 결과 열람
├── bbs/           # 커뮤니티 게시판
├── admin/
│   ├── cctvForm.jsp        # CCTV 화면
│   ├── AdminAcceptForm.jsp # 신고 승인
│   └── AdminUserList.jsp   # 사용자 관리
├── view/          # 회원 관련 JSP
└── res/           # 정적 리소스
```

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/trash/" target="_blank" style="display:inline-block; padding:8px 20px; background:#065F46; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## 기술 스택

`Java EE` `JSP` `Servlet` `MySQL` `Eclipse` `Bootstrap` `HTML5/CSS3`

## GitHub

[github.com/recoderbin/Trash_web](https://github.com/recoderbin/Trash_web)
