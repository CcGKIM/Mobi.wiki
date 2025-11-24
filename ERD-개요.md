---

# ERD 개요 (Entity Relationship Diagram Overview)

이 문서는 모빌리티 배차 시스템(Mobility Dispatch System)의 핵심 데이터 구조를 정의한 ERD(Entity Relationship Diagram)를 설명.

- 링크: https://www.erdcloud.com/d/BskMhvccKkXKh9frz

<img width="800" height="510" alt="스크린샷 2025-11-24 오후 5 43 17" src="https://github.com/user-attachments/assets/b256dbf0-f26d-4485-b591-7cce7469f00b" />


---

# 설계 목적

본 ERD는 다음 요구사항을 충족하도록 설계되었습니다.

- **모빌리티 배차 서비스의 핵심 엔티티(Entity)** 구조화  
- **정규화(Normalization)** 원칙 적용(1NF·2NF·3NF·BCNF 수준)  
- 데이터 중복 최소화 및 데이터 무결성(Integrity) 보장  
- **배차 알고리즘 확장성** 확보  
- 다양한 서비스(택시/대리/블랙)로 확장이 가능한 구조  
- 실시간 서비스 모니터링(배차 성공률, 호출 패턴 분석)에 적합한 스키마 구성

---

# 주요 엔티티(Entity)

ERD는 총 6개의 핵심 테이블로 구성됩니다.

| 엔티티 | 설명 |
|--------|------|
| **users** | 모든 회원(일반 사용자·드라이버)의 기본 정보 |
| **drivers** | 드라이버 전용 정보 (user와 1:1 관계) |
| **vehicles** | 드라이버가 운행하는 차량 정보 |
| **ride_requests** | 사용자가 생성한 호출(배차 요청) 데이터 |
| **assignment_attempts** | 기사에게 보내는 개별 배차 시도 내역 |
| **trips** | 실제 운행 정보(운행 시작~종료) |

---

# 관계(Relationships)

ERD의 각 엔티티는 다음과 같은 관계를 가진다.

### ✔ users ↔ drivers (1:1)
- 한 사용자 계정은 하나의 드라이버 계정에 매핑될 수 있음.

### ✔ users ↔ ride_requests (1:N)
- 한 사용자가 여러 호출을 생성할 수 있음.

### ✔ drivers ↔ vehicles (1:N)
- 한 명의 드라이버가 여러 차량을 운행할 수 있음.

### ✔ ride_requests ↔ assignment_attempts (1:N)
- 한 호출은 여러 드라이버에게 배차 시도를 보낼 수 있음.

### ✔ drivers ↔ assignment_attempts (1:N)
- 한 드라이버는 여러 배차 요청을 받을 수 있음.

### ✔ ride_requests ↔ trips (1:1)
- 하나의 호출은 최대 하나의 운행 기록만 가짐.

### ✔ drivers ↔ trips (1:N)
- 한 명의 드라이버는 여러 운행을 수행할 수 있음.

### ✔ vehicles ↔ trips (1:N)
- 한 차량은 여러 운행 기록을 가질 수 있음.

---

# ERD 다이어그램

아래는 전체 ERD의 시각적 구조입니다.

첨부된 파일: **Mobility Dispatch ERD (엑셀 버전)**  
(프로젝트 리포지토리 내에 업로드하여 다이어그램으로도 참조 가능)

```

users ───< ride_requests ───< assignment_attempts
│                        │
│                        └────── trips ─────> vehicles
└────── drivers ──────────────────────────────┘

```

이 구조는 실제 카카오모빌리티·우버·타다와 같은  
모빌리티 플랫폼의 핵심 데이터 흐름을 반영.

---

# 설계 특징 요약

### ✔ 정규화(1NF·2NF·3NF·BCNF) 적용  
데이터 중복을 제거하고 무결성을 보장하는 방식으로 설계됨.

### ✔ 실시간 배차 알고리즘 구성에 최적화  
assignment_attempts를 중심으로  
ML 기반 기사 매칭에 확장 가능.

### ✔ 서비스 확장성  
택시 → 대리 → 블랙 → 랜드마크 기반 호출 등  
유형이 증가해도 구조를 변경할 필요가 없음.

### ✔ 분석 및 모니터링에 용이  
운행 시간, 매칭 속도, 기사 응답 시간, 요금 등  
KPI(Key Performance Indicator) 분석 가능.

---

# 참고 문서
- [[정규화 (1NF · 2NF · 3NF · BCNF)]]
- [[테이블 명세]]
- [[SQL 스키마 (DDL)]]
- [[프로젝트 소개]]