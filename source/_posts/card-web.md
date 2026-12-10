---
title: 명함 관리 웹 애플리케이션
thumbnail: /img/thumbs/cardmanager.png
date: 2023-06-29
categories: projects
tags:
  - Java
  - JSP
  - MySQL
  - Servlet
  - 웹개발
---

Java EE(JSP + Servlet)로 구축한 반응형 명함 관리 웹사이트. 회원 가입/로그인부터 명함 등록·수정·삭제, 게시판, 관리자 페이지까지 풀스택으로 구현했습니다.

<a href="/demo-cardmanager/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#3730A3;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

개인 명함을 온라인에서 등록하고 관리할 수 있는 웹 애플리케이션입니다. MVC 패턴으로 JSP(View) + Servlet(Controller) + DAO(Model)를 분리해 구조화했습니다.

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 회원 관리 | 가입 / 로그인 / 정보 수정 / 탈퇴 / 아이디 중복 확인 |
| 명함 관리 | 명함 등록 / 수정 / 삭제 / 조회 |
| 게시판(BBS) | 글쓰기 / 조회 / 수정 / 삭제 / 검색 |
| 관리자 페이지 | 사용자 목록 / 수정 / 삭제 |

---

## 구조 (MVC 패턴)

```
WebContent/
├── view/          # JSP (View)
│   ├── JoinForm.jsp      # 회원가입
│   ├── LoginForm.jsp     # 로그인
│   ├── ModifyForm.jsp    # 정보 수정
│   └── addCard.jsp       # 명함 등록
├── card/          # 명함 CRUD
├── bbs/           # 게시판
├── bbsAct/        # 게시판 액션 처리
├── admin/         # 관리자 페이지
└── res/           # 정적 리소스 (CSS, JS, 이미지)

src/
├── mem/           # 회원 (Bean + DAO + DBConnection)
├── bbs/           # 게시판 (Bean + DAO)
└── com/example/servlet/   # Servlet
```

---

## 데이터베이스 연동

```java
// DBConnection.java
public class DBConnection {
    public static Connection getConnection() throws Exception {
        Class.forName("com.mysql.cj.jdbc.Driver");
        return DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/card", "root", "password"
        );
    }
}

// memDAO.java — 회원 조회 예시
public memBean getMember(String id) throws Exception {
    Connection conn = DBConnection.getConnection();
    PreparedStatement ps = conn.prepareStatement(
        "SELECT * FROM member WHERE id = ?"
    );
    ps.setString(1, id);
    ResultSet rs = ps.executeQuery();
    if (rs.next()) {
        memBean m = new memBean();
        m.setId(rs.getString("id"));
        m.setName(rs.getString("name"));
        return m;
    }
    return null;
}
```

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/card/" target="_blank" style="display:inline-block; padding:8px 20px; background:#1D4ED8; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## 기술 스택

`Java EE` `JSP` `Servlet` `MySQL` `Eclipse` `jQuery` `Bootstrap` `HTML5/CSS3`

## GitHub

[github.com/recoderbin/card_web](https://github.com/recoderbin/card_web)
