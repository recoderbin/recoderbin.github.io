---
title: 주차장 무인 키오스크 — Python
thumbnail: /img/thumbs/parking.png
date: 2025-03-20
categories: projects
tags:
  - Python
  - Tkinter
  - SQLite
  - GUI
  - 팀프로젝트
---

CMD 동아리에서 Python 기초(자료구조·정렬·탐색·함수)를 학습한 뒤, 그 내용을 실제 서비스에 적용해보기 위해 팀원 5명과 함께 진행한 첫 번째 팀 프로젝트입니다.
실생활에서 흔히 접하는 주차장 무인 키오스크의 핵심 기능을 순수 Python으로 구현했습니다.

<a href="/demo-parking/" target="_blank" style="display:inline-block;margin:8px 0 16px;padding:8px 20px;background:#22c55e;color:#fff;border-radius:6px;text-decoration:none;font-size:14px;font-weight:600;">🅿 데모 보기</a>

<!-- more -->

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 기간 | 2개월 (5인 팀 프로젝트) |
| 언어 | Python 3 |
| 라이브러리 | Tkinter (GUI), SQLite3 (DB), datetime |
| 실행 환경 | VS Code — `python main.py` |

---

## 구조

```
parking-kiosk/
├── main.py              # 메인 화면 + 화면 전환
├── db/
│   └── database.py      # SQLite 초기화, 테이블 생성
├── logic/
│   └── parking.py       # 입차·출차·요금 계산·조회 로직
└── ui/
    ├── entry_screen.py  # 입차 화면
    ├── exit_screen.py   # 출차 화면
    ├── status_screen.py # 주차 현황 그리드
    └── admin_screen.py  # 관리자 화면
```

---

## 주요 구현 내용

### 1. 입차 — 번호판 입력 및 공간 배정

화면 키패드(0~9, ← 삭제)로 번호판을 입력하면 빈 주차 공간을 자동으로 탐색·배정합니다.

```python
def assign_slot(plate):
    cur.execute("SELECT id, number FROM slots WHERE is_used=0 LIMIT 1")
    slot_id, slot_number = cur.fetchone()
    entry_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    cur.execute("UPDATE slots SET is_used=1 WHERE id=?", (slot_id,))
    cur.execute("INSERT INTO records (plate, slot_id, entry_time) VALUES (?,?,?)",
                (plate, slot_id, entry_time))
    conn.commit()
    return slot_number, entry_time
```

### 2. 출차 — 요금 계산 및 영수증

번호판 입력 → 입차 기록 조회 → 주차 시간 계산 → 요금 산출 → 영수증 팝업 출력

```python
def calc_fee(entry_str, exit_str, conn):
    base_min, base_fee, extra = 30, 1000, 500
    delta = datetime.strptime(exit_str, fmt) - datetime.strptime(entry_str, fmt)
    minutes = int(delta.total_seconds() // 60)
    if minutes <= base_min:
        return base_fee
    extra_blocks = (minutes - base_min + 9) // 10  # 올림 처리
    return base_fee + extra_blocks * extra
```

| 주차 시간 | 계산 | 요금 |
|-----------|------|------|
| 30분 이하 | 기본 요금 | 1,000원 |
| 45분 | (45-30+9)//10 = 2블록 | 2,000원 |
| 60분 | (60-30+9)//10 = 3블록 | 2,500원 |

### 3. 주차 현황 — 색상 그리드

전체 20칸(A1~B5)을 나머지 연산으로 5열 격자에 배치하고, `is_used` 값으로 색상을 분기합니다.

```python
for i, (sid, number, is_used) in enumerate(slots):
    bg = "#ef4444" if is_used else "#22c55e"   # 빨강 / 초록
    cell.grid(row=i // 5, column=i % 5)
```

### 4. 관리자 — 요금 설정 및 이용 내역

요금 정책(기본 무료 시간·기본 요금·10분당 추가)을 직접 수정·저장하고,
최근 50건 이용 내역을 `ttk.Treeview` 표로 조회합니다.

---

## 사용 알고리즘

| 알고리즘 | 적용 |
|----------|------|
| 선형 탐색 | 빈 주차 공간 순차 탐색 |
| 올림 나눗셈 | `(n + k - 1) // k` 패턴으로 요금 블록 계산 |
| 나머지 연산 | `i // 5`, `i % 5`로 2D 격자 좌표 계산 |
| 상태 플래그 | `is_used (0/1)`로 주차 공간 상태 관리 |

---

## 팀 역할 분담

| 담당 | 내용 |
|------|------|
| A | DB 설계 및 SQLite 연동 |
| B | 입차 화면 UI 및 키패드 |
| C | 출차 화면 및 요금 계산 |
| D | 주차 현황 색상 그리드 |
| E | 관리자 화면 + 핵심 로직 |

---

## 기술 스택

`Python 3` `Tkinter` `SQLite3` `datetime` `ttk.Treeview`
