---
title: 서버 실시간 모니터링 — Python 에이전트 + FastAPI + InfluxDB
thumbnail: /img/thumbs/netmon.png
date: 2026-09-01
categories: projects
tags:
  - Python
  - FastAPI
  - InfluxDB
  - 모니터링
  - SSH
  - 시계열
---

Python 에이전트가 서버 메트릭(CPU·RAM·디스크·네트워크)을 수집하고 InfluxDB에 저장, FastAPI로 제공하는 실시간 서버 모니터링 시스템. SSH 접속 이벤트 조회 및 Top 공격 IP 시각화 기능 포함.

<a href="/demo-netmon/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#4f46e5;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

방화벽 환경에서 SSH 터널 기반 Pull 방식으로 에이전트가 서버 메트릭을 수집합니다. 수집된 데이터는 InfluxDB 시계열 DB에 저장되며, Chart.js 기반 대시보드에서 실시간 라인 차트로 확인할 수 있습니다.

---

## 기술 스택

| 영역 | 기술 |
|------|------|
| 백엔드 | **FastAPI (Python)** |
| 시계열 DB | **InfluxDB** |
| 에이전트 | Python (`psutil`, `subprocess`) |
| 프론트엔드 | HTML / Chart.js |
| 접근 방식 | **SSH 터널 기반 Pull 방식** |

---

## 주요 기능

| 기능 | 내용 |
|------|------|
| 메트릭 수집 | CPU·RAM·디스크·네트워크 사용률 주기적 수집 |
| 시계열 차트 | 서버별 메트릭 라인 차트 (최근 1시간) |
| SSH 로그 조회 | 접속 IP·계정·결과·날짜 필터링 테이블 |
| 공격 IP 집계 | 실패 로그 기준 Top 공격 IP 시각화 |
| 경고 감지 | CPU > 80% / RAM > 85% 초과 시 경고 표시 |

---

## 아키텍처

```
Python 에이전트 (각 서버)
        ↓ SSH 터널
FastAPI 서버
        ↓
InfluxDB (시계열 저장)
        ↓
웹 대시보드 (Chart.js)
```
