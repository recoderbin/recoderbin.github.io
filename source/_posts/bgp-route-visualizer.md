---
title: BGP Route Visualizer — 실시간 인터넷 경로 시각화 대시보드
date: 2026-11-16
categories: projects
tags:
  - C++
  - CSharp
  - JavaScript
  - D3.js
  - Docker
  - SQLite
  - 네트워크
  - 시각화
---

BGP(Border Gateway Protocol) 경로 이벤트를 실시간으로 받아 D3.js Force-Directed 그래프로 시각화하는 대시보드. C++ 시뮬레이터 → SQLite → C# REST API + SSE → 브라우저의 3계층 풀스택 구조.

<!-- more -->

## 프로젝트 개요

라우터 CLI에서 텍스트로만 보던 BGP 경로를 색·애니메이션이 있는 AS 토폴로지 그래프로 바꿔 보여주는 학습·시연용 대시보드입니다. NSO 워크샵에서 BGP 개념을 직관적으로 설명하기 위해 제작했습니다.

| 항목 | 내용 |
|------|------|
| 기간 | 2026-11 |
| 서버 | 144번 서버 (`/opt/bgp-viz`) |
| 접속 | SSH 터널 → `localhost:8081` |

---

## 기술 스택

| 계층 | 기술 | 역할 |
|------|------|------|
| 데이터 생성 | **C++17** | BFS 경로 탐색, SQLite INSERT |
| API 서버 | **C# .NET 8 / ASP.NET Core** | REST API + SSE 실시간 스트림 |
| 프론트엔드 | **JavaScript + D3.js v7** | Force-Directed 토폴로지 그래프 |
| 저장소 | **SQLite 3** | 두 컨테이너가 볼륨으로 공유 |
| 인프라 | **Docker Compose** | 컨테이너 2개 단일 명령 운영 |

---

## 아키텍처

```
C++ 시뮬레이터 (2~7초마다 이벤트)
    ↓ INSERT
SQLite bgp.db (Docker Volume 공유)
    ↓ SELECT (1.5초 폴링)
C# ASP.NET Core API  ──→  REST /api/nodes · /api/links
    ↓ SSE /api/events/stream
브라우저 D3.js 그래프  ←──  경로 에지 2.5초 하이라이트
```

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| AS 토폴로지 그래프 | 19개 AS, 30개 링크, 노드 크기 = 연결 수 |
| 실시간 이벤트 로그 | SSE로 최신순 100건 유지 |
| 경로 애니메이션 | 이벤트 수신 시 해당 에지를 2.5초간 색상으로 강조 |
| 통계 카드 | UPDATE / WITHDRAW / PATH_CHANGE 집계, 10초 갱신 |
| 줌·드래그 | D3 zoom으로 그래프 확대·이동 |

**BGP 이벤트 유형**

| 이벤트 | 비율 | 의미 |
|--------|:---:|------|
| `UPDATE` | 67% | 새 경로 광고 |
| `WITHDRAW` | 17% | 경로 철회 |
| `PATH_CHANGE` | 17% | 경로 변경 |

---

## AS 구성

19개 AS를 4가지 유형으로 분류:
- 🔵 **Research**: KREONET, TEIN, GÉANT, Internet2, ESnet, SINET, CERNET, AARNet
- 🟡 **ISP**: KT, SKB, LGU+
- 🔴 **Hyperscaler**: Google, Amazon, Meta, Cloudflare
- 🟣 **Transit**: Lumen, NTT, HE, Cogent

**허브 분석**: Lumen(AS3356)이 11개 링크로 가장 많이 연결된 핵심 트랜짓 AS.

---

## 핵심 알고리즘 — BFS 경로 탐색

출발 AS → 도착 AS 사이의 최단 홉 경로를 BFS(O(V+E))로 탐색합니다.

```cpp
// KREONET → Google: 3홉 경로 예시
// KREONET → KT → Lumen → Google
// KREONET → GÉANT → Internet2 → Google
```

---

## 발표 슬라이드

<a href="/bgp/" style="display:inline-block;padding:10px 24px;background:#60A5FA;color:#fff;border-radius:8px;text-decoration:none;font-weight:bold;">📊 BGP Route Visualizer 슬라이드 →</a>

---

## 한계와 확장 방향

| 현재 한계 | 확장 방향 |
|-----------|----------|
| 시뮬레이션 데이터 (실제 BGP 미연동) | RIPE NCC RIS Live WebSocket 연동 |
| 고정 토폴로지 | D3 + TopoJSON 세계 지도 오버레이 |
| SQLite (소규모) | ClickHouse / TimescaleDB 전환 |
| 필터·알림 없음 | AS 유형·국가 필터, Slack Webhook 경보 |
