---
title: eduroam Korea NRO Portal 구축
thumbnail: /img/thumbs/eduroam.png
date: 2026-12-03
categories: projects
tags:
  - eduroam
  - FreeRADIUS
  - RadSec
  - Docker
  - Flask
  - ClickHouse
  - Loki
sticky: 100
---

국내 eduroam 로밍 인프라(NRO) 전체를 단일 서버에 Docker 기반으로 구축한 프로젝트입니다.
관리자·모니터링·직원용 3개 포털을 통합 운영하며, 국제 로밍(ETLR)까지 연동합니다.

<div style="display:flex;flex-wrap:wrap;gap:8px;margin:8px 0 16px">
  <a href="/demo-eduroam/employee.html" target="_blank" style="display:inline-block;padding:7px 16px;background:#166534;color:#fff;border-radius:6px;text-decoration:none;font-size:13px;font-weight:600;">👤 기관 직원</a>
  <a href="/demo-eduroam/inst-admin.html" target="_blank" style="display:inline-block;padding:7px 16px;background:#6b21a8;color:#fff;border-radius:6px;text-decoration:none;font-size:13px;font-weight:600;">🔧 기관 관리자</a>
  <a href="/demo-eduroam/portal.html" target="_blank" style="display:inline-block;padding:7px 16px;background:#1e40af;color:#fff;border-radius:6px;text-decoration:none;font-size:13px;font-weight:600;">🌐 공용 포털</a>
  <a href="/demo-eduroam/nro-admin.html" target="_blank" style="display:inline-block;padding:7px 16px;background:#92400e;color:#fff;border-radius:6px;text-decoration:none;font-size:13px;font-weight:600;">👑 NRO 관리자</a>
  <a href="/demo-eduroam/nro-manager.html" target="_blank" style="display:inline-block;padding:7px 16px;background:#1a6fd4;color:#fff;border-radius:6px;text-decoration:none;font-size:13px;font-weight:600;">🛡 NRO 담당자</a>
</div>

<!-- more -->

## 프로젝트 개요

eduroam(Education Roaming)은 전 세계 대학·연구기관이 Wi-Fi를 상호 개방하는 국제 로밍 서비스입니다. 사용자는 자신의 소속 기관 계정으로 다른 나라의 eduroam 가입 기관 Wi-Fi에 자동 접속할 수 있습니다.

본 프로젝트는 국내 eduroam 중계 역할을 담당하는 **NRO(National Roaming Operator)** 서버와, 한 기관의 **IdP(Identity Provider)** 서버를 하나의 Docker 환경에 통합 구축한 것입니다.

---

## 아키텍처

```
사용자 단말
    │ EAP-TTLS/MSCHAP
    ▼
기관 AP (Authenticator)
    │ RADIUS UDP 1812
    ▼
기관 FreeRADIUS (IdP)        ← realm 미일치
    │ RadSec TLS 2083         ← realm 타기관
    ▼
NRO FreeRADIUS (kr-nro)
    │ RadSec TLS 2083
    ▼
ETLR (국제 중계, flr1/flr2.eduroam.org)
    │
    ▼
상대국 NRO → 기관 IdP → 인증 결과 반환
```

국내 기관 간 로밍은 kr-nro에서 처리하고, 해외 기관 접속은 ETLR(European Top-Level RADIUS)로 연결됩니다.

---

## 주요 구현 내용

### 1. FreeRADIUS realm 기반 중계

사용자 ID의 `@` 뒤 realm을 보고 어느 기관 IdP로 보낼지 결정합니다.

```
# proxy.conf (kr-nro)
realm "institution-a.ac.kr" {
    authhost = idp.institution-a.ac.kr:2083
    type = radsec
}
realm DEFAULT {
    authhost = flr1.eduroam.org:2083
    type = radsec
}
```

### 2. EAP-TTLS/MSCHAP 인증 파이프라인

- 외부 TLS 터널 → 내부 MSCHAPv2 챌린지
- NT-Hash 방식으로 패스워드 저장 (평문 불필요)
- FreeRADIUS `mschap`, `eap` 모듈 연동

```
# eap.conf
eap {
    default_eap_type = ttls
    ttls {
        default_eap_type = mschapv2
        virtual_server = "inner-tunnel"
    }
}
```

### 3. 실시간 로그 파이프라인

| 경로 | 목적 |
|------|------|
| FreeRADIUS → Vector → ClickHouse | 통계, Sankey 시각화 |
| FreeRADIUS → Promtail → Loki | 실시간 로그 조회 |
| radius-mysql (radpostauth) | 인증 이력 DB 저장 |

```yaml
# vector.toml 일부
[sources.radius_log]
type = "file"
include = ["/var/log/freeradius/radius.log"]

[sinks.clickhouse]
type = "clickhouse"
endpoint = "http://clickhouse:8123"
database = "eduroam"
table = "auth_log"
```

### 4. 3개 포털 (Jekyll + Flask JWT API)

- **관리자 포털**: 기관 등록, 사용자 관리, 로그 대시보드
- **NRO 모니터링**: Sankey 다이어그램, 국가별 통계, 실시간 로그
- **직원 포털**: Wi-Fi 프로파일 발급, 패스워드 변경, 공지사항

```python
# Flask JWT 인증 미들웨어
@app.before_request
def require_auth():
    token = request.headers.get("Authorization", "").removeprefix("Bearer ")
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    g.user = payload
```

### 5. Docker 멀티 컨테이너 설계

```yaml
# docker-compose.yml 구조
services:
  kr-nro:        # FreeRADIUS NRO
  kisti-idp:     # FreeRADIUS IdP
  radius-mysql:  # 인증 이력 DB
  api:           # Flask JWT API
  clickhouse:    # 통계 DB
  loki:          # 로그 저장소
  promtail:      # 로그 수집
  vector:        # 로그 파이프라인
  nginx:         # 리버스 프록시

networks:
  radius_net:
    ipam:
      config:
        - subnet: 172.20.0.0/24  # 고정 서브넷으로 IP 충돌 방지
```

---

## 기술 과제

**RadSec 인증서 관리**: 각 기관 IdP와 양방향 TLS 인증이 필요하며, 인증서 만료 시 로밍 단절이 발생합니다. 자동 갱신 및 만료 알림 로직을 별도 구현했습니다.

**NT-Hash 마이그레이션**: 기존 평문/bcrypt 패스워드를 MSCHAPv2 호환 NT-Hash로 전환하는 마이그레이션 스크립트 작성이 필요했습니다.

**ClickHouse Sankey**: 출발 기관 → 도착 기관 흐름을 D3.js Sankey로 시각화하기 위해 ClickHouse에서 집계 쿼리를 최적화했습니다.

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/eduroam/" target="_blank" style="display:inline-block; padding:8px 20px; background:#0369a1; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## 기술 스택 요약

`FreeRADIUS` `RadSec` `EAP-TTLS` `Docker` `Flask` `JWT` `ClickHouse` `Loki` `Vector` `Promtail` `Jekyll` `MySQL` `nginx` `D3.js`
