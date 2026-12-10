---
title: 데모 목록
date: 2026-01-01
---

<style>
.demo-intro{color:#9AA3B5;font-size:.93rem;margin:-.5rem 0 1.8rem;line-height:1.6}
.demo-section{margin-bottom:2rem}
.demo-section-title{font-size:.7rem;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:#3A4255;margin-bottom:.8rem;padding-bottom:.4rem;border-bottom:1px solid #1C2130}
.demo-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-bottom:.5rem}
.demo-card{background:#111828;border:1px solid #1C2130;border-radius:10px;padding:16px;display:flex;flex-direction:column;gap:10px;transition:border-color .15s,transform .15s}
.demo-card:hover{border-color:#2A3A5A;transform:translateY(-2px)}
.demo-card-top{display:flex;align-items:center;justify-content:space-between}
.demo-tag{font-size:.65rem;font-weight:700;padding:2px 8px;border-radius:4px;letter-spacing:.05em}
.tag-infra{background:rgba(12,193,109,.15);color:#0CC16D}
.tag-web{background:rgba(59,130,246,.15);color:#3B82F6}
.tag-ml{background:rgba(168,85,247,.15);color:#A855F7}
.tag-iot{background:rgba(14,165,233,.15);color:#0EA5E9}
.tag-gui{background:rgba(234,160,32,.15);color:#E8A020}
.demo-card h3{font-size:.88rem;font-weight:600;color:#C8D2E8;margin:0;line-height:1.3}
.demo-card p{font-size:.78rem;color:#6B7A99;margin:0;line-height:1.5;flex:1}
.demo-btn{display:inline-block;text-align:center;padding:6px 14px;border-radius:6px;background:#192240;color:#3B82F6;font-size:.78rem;font-weight:600;text-decoration:none;border:1px solid #2A3A5A;transition:background .15s,color .15s}
.demo-btn:hover{background:#1E3060;color:#60A5FA;text-decoration:none}
</style>

<p class="demo-intro">직접 구현한 프로젝트 데모 모음입니다. 각 데모는 독립적으로 실행되며 실제와 유사한 모의 데이터를 사용합니다.</p>

<div class="demo-section">
<div class="demo-section-title">인프라 · 운영</div>
<div class="demo-grid">

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-infra">Infra</span></div>
  <h3>Syslog 뷰어</h3>
  <p>UDP 514 실시간 수집 + Gemini AI 자동 요약 분석 플랫폼</p>
  <a class="demo-btn" href="/demo-syslog/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-infra">Infra</span></div>
  <h3>eduroam 포털</h3>
  <p>FreeRADIUS 기반 국가 로밍 인프라 관리 (공용·직원·관리자·NRO)</p>
  <a class="demo-btn" href="/demo-eduroam/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-infra">Infra</span></div>
  <h3>서버 모니터링</h3>
  <p>Python 에이전트 + FastAPI + InfluxDB 실시간 시스템 메트릭 대시보드</p>
  <a class="demo-btn" href="/demo-netmon/">데모 열기 →</a>
</div>

</div>
</div>

<div class="demo-section">
<div class="demo-section-title">AI · ML</div>
<div class="demo-grid">

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-ml">ML</span></div>
  <h3>유해조수 탐지</h3>
  <p>SIFT 특징점 매칭으로 멧돼지·고라니 등 야생동물 실시간 인식</p>
  <a class="demo-btn" href="/demo-wildlife/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-ml">ML</span></div>
  <h3>수면장애 판단 AI</h3>
  <p>신경망 모델로 수면 무호흡·렘수면 장애를 분류하는 판단 시스템</p>
  <a class="demo-btn" href="/demo-sleep/">데모 열기 →</a>
</div>

</div>
</div>

<div class="demo-section">
<div class="demo-section-title">웹 애플리케이션</div>
<div class="demo-grid">

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>명함 생성기</h3>
  <p>Canvas API로 실시간 미리보기를 제공하는 명함 이미지 생성기</p>
  <a class="demo-btn" href="/demo-cardgen/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>사내 식당 관리</h3>
  <p>Django 기반 식단·냉장고 재고·근무표·공지사항 통합 관리</p>
  <a class="demo-btn" href="/demo-restaurant/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>웹 카페 키오스크</h3>
  <p>Oracle DB 기반 카페 POS — 메뉴 조회·주문·결제·AJAX 장바구니</p>
  <a class="demo-btn" href="/demo-kiosk/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>쓰레기 신고</h3>
  <p>위치 기반 쓰레기 무단투기 신고 및 처리 현황 관리 시스템</p>
  <a class="demo-btn" href="/demo-trash/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>명함 관리</h3>
  <p>Python 기반 명함 등록·조회·수정·삭제 CRUD 웹 애플리케이션</p>
  <a class="demo-btn" href="/demo-cardmanager/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-web">Web</span></div>
  <h3>도서 관리 — LibBook</h3>
  <p>Java + MySQL 기반 온라인 서점 도서 구매·관리 플랫폼</p>
  <a class="demo-btn" href="/demo-bookstore/">데모 열기 →</a>
</div>

</div>
</div>

<div class="demo-section">
<div class="demo-section-title">GUI · IoT</div>
<div class="demo-grid">

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-gui">GUI</span></div>
  <h3>주차장 키오스크</h3>
  <p>Python Tkinter + SQLite 기반 무인 주차 정산 키오스크 (팀 프로젝트)</p>
  <a class="demo-btn" href="/demo-parking/">데모 열기 →</a>
</div>

<div class="demo-card">
  <div class="demo-card-top"><span class="demo-tag tag-iot">IoT</span></div>
  <h3>IoT 스마트 화분</h3>
  <p>Arduino 센서 + 태양광 자동 추적 스마트 화분 제어 시스템</p>
  <a class="demo-btn" href="/demo-iot/">데모 열기 →</a>
</div>

</div>
</div>
