---
title: Syslog Viewer — AI 자동 분석 로그 플랫폼
thumbnail: /img/thumbs/syslog.png
date: 2026-12-03
categories: projects
tags:
  - FastAPI
  - asyncio
  - PostgreSQL
  - Gemini
  - syslog
  - Python
sticky: 90
---

네트워크 장비·서버의 syslog를 UDP 514로 실시간 수집하고, Gemini AI가 자동으로 요약·분석하는 중앙 로그 뷰어입니다.
30일 보관 정책과 자동 정리로 운영 부담을 최소화합니다.

<a href="/demo-syslog/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#059669;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🖥 데모 보기</a>

<!-- more -->

## 프로젝트 개요

syslog는 네트워크 장비(라우터, 스위치, 방화벽)와 서버가 보내는 표준 로그 프로토콜(UDP 514, RFC 3164)입니다. 이 프로젝트는 여러 장비의 syslog를 한 곳에서 수집하고, AI로 자동 분석하는 플랫폼입니다.

---

## 아키텍처

```
네트워크 장비 / 서버
    │ UDP 514 (syslog)
    ▼
FastAPI UDP Listener (threading)
    │ queue.Queue
    ▼
asyncio drain_queue() 배치 처리
    │ 0.5초 / 최대 200건
    ▼
PostgreSQL (asyncpg 커넥션 풀)
    │
    ├── Gemini AI 배치 분석 (ai_summary IS NULL)
    │
    └── 웹 UI (FastAPI + Jinja2 + SSE)
```

---

## 주요 구현 내용

### 1. UDP 수신 — threading + asyncio 혼합

`socket.recvfrom()`은 blocking I/O이므로 메인 asyncio 루프를 블록합니다. 별도 스레드에서 수신하고 `queue.Queue`로 asyncio 루프에 넘깁니다.

```python
import threading, queue, asyncio

log_queue = queue.Queue()

def udp_listener():
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind(("0.0.0.0", 514))
    while True:
        data, addr = sock.recvfrom(65535)   # blocking — 별도 스레드
        log_queue.put((data, addr))

threading.Thread(target=udp_listener, daemon=True).start()

async def drain_queue():
    while True:
        batch = []
        while not log_queue.empty() and len(batch) < 200:
            batch.append(log_queue.get_nowait())
        if batch:
            await bulk_insert(batch)
        await asyncio.sleep(0.5)
```

### 2. RFC 3164 파서 — 비표준 장비 대응

RFC 3164 형식: `<PRI>TIMESTAMP HOSTNAME PROCESS: MESSAGE`

```
<189>Dec  3 10:23:45 switch01 %SYS-5-CONFIG_I: Configured from console
 └─┘                                            └── MSG
 PRI = Facility(23) × 8 + Severity(5) = 189
```

비표준 장비(날짜 형식 다름, PRI 없음 등)를 위해 단계별 fallback 파서를 구현했습니다.

```python
def parse_syslog(raw: bytes) -> dict:
    text = raw.decode("utf-8", errors="replace")

    # 1단계: RFC 3164 완전 형식
    m = re.match(r"<(\d+)>(\w{3}\s+\d+\s+\d+:\d+:\d+)\s+(\S+)\s+(.*)", text)
    if m:
        pri, timestamp, hostname, msg = m.groups()
        facility, severity = int(pri) >> 3, int(pri) & 0x7
        return {"facility": facility, "severity": severity,
                "hostname": hostname, "message": msg, "raw": text}

    # 2단계: PRI 없는 경우
    m = re.match(r"(\w{3}\s+\d+\s+\d+:\d+:\d+)\s+(\S+)\s+(.*)", text)
    if m:
        ...

    # 3단계: 완전 비표준 → raw 그대로 저장
    return {"facility": 1, "severity": 6, "hostname": "unknown",
            "message": text, "raw": text}
```

### 3. Gemini AI 자동 분석

`ai_summary IS NULL`인 로그를 배치로 Gemini API에 전송하고, JSON 응답을 파싱해 DB에 저장합니다.

```python
async def analyze_batch(logs: list[dict]):
    prompt = "다음 syslog 로그들을 분석하여 JSON 배열로 요약해줘:\n"
    for log in logs:
        prompt += f"- [{log['severity']}] {log['message']}\n"
    prompt += '\n형식: [{"id":1,"summary":"요약","ai_severity":"WARNING"}]'

    response = await gemini_client.generate(prompt)
    # JSON 추출 (응답에 마크다운 코드블록이 있을 수 있음)
    json_match = re.search(r"\[.*\]", response, re.DOTALL)
    results = json.loads(json_match.group())
    await update_ai_summaries(results)
```

### 4. systemd 서비스 등록

```ini
# /etc/systemd/system/syslog-viewer.service
[Unit]
Description=Syslog Viewer FastAPI

[Service]
ExecStart=/usr/bin/python3 -m uvicorn main:app --host 0.0.0.0 --port 8000
Restart=always

[Install]
WantedBy=multi-user.target
```

### 5. 30일 retention (cron)

```bash
# crontab -e
0 2 * * * psql -U syslog -c "DELETE FROM logs WHERE created_at < NOW() - INTERVAL '30 days'; VACUUM ANALYZE logs;"
```

---

## 기술 과제

**대량 로그 손실 방지**: UDP는 TCP와 달리 재전송이 없습니다. 배치 INSERT(0.5초, 최대 200건)와 asyncpg 커넥션 풀로 처리 속도를 높여 큐 overflow를 방지합니다.

**비표준 장비 호환**: 제조사마다 RFC 3164를 다르게 구현합니다. 3단계 파서와 graceful fallback으로 모든 장비의 로그를 손실 없이 저장합니다.

---

## 발표 슬라이드

<a href="https://recoderbin.github.io/syslog/" target="_blank" style="display:inline-block; padding:8px 20px; background:#059669; color:#fff; border-radius:6px; text-decoration:none;">▶ Reveal.js 슬라이드 보기</a>

---

## 기술 스택 요약

`FastAPI` `asyncpg` `PostgreSQL` `Gemini API` `UDP / RFC 3164` `asyncio` `threading` `systemd` `Python`
