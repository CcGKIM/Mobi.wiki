---

# 정규화 (Normalization)

## 1. 개요

본 문서는 모빌리티 배차 시스템의 ERD에 실제로 적용된 정규화 과정을 설명한다.
데이터베이스의 구조를 정규화하여 데이터 중복을 줄이고, 무결성을 확보하며, 서비스 확장 시 안정적인 유지보수가 가능하도록 설계하였다.

본 프로젝트의 모든 테이블은 **1정규형(1NF)**, **2정규형(2NF)**, **3정규형(3NF)**, **BCNF**까지 충족하도록 구성되어 있다.

---

## 2. 제1정규형 (1NF) — 원자성 확보

### 정의

각 컬럼은 더 이상 나눌 수 없는 **원자값(Atomic Value)** 만을 가져야 한다.

### 적용된 내용

* `origin_lat`, `origin_lng`, `dest_lat`, `dest_lng` 를 배열로 두지 않고 각각의 컬럼으로 분리
* `brand`, `model`, `year` 등 차량 정보도 단일 필드에 JSON이나 문자열로 묶지 않고 개별 컬럼으로 분리
* 모든 테이블에서 반복되는 컬럼 그룹이나 중첩 구조 없음

따라서 전 테이블이 1NF를 충족한다.

---

## 3. 제2정규형 (2NF) — 부분 종속성 제거

### 정의

기본키가 2개 이상의 컬럼(복합키)일 경우, 기본키의 일부에만 종속하는 컬럼이 있으면 안 된다.
하지만 본 프로젝트는 모든 테이블에서 **기본키가 단일 컬럼(id)** 으로 구성되어 있어 2NF는 자동 충족된다.

### 적용된 내용

* `assignment_attempts`

  * PK는 `id` 단일 컬럼
  * 모든 컬럼은 `id` 에 완전 종속
* `trips`

  * 복합키 대신 단일 PK(id) + UNIQUE(request_id) 방식 사용
* 복합키 기반 테이블 없음

따라서 구조적으로 2NF 위반 요소가 없다.

---

## 4. 제3정규형 (3NF) — 이행적 종속 제거

### 정의

기본키가 아닌 컬럼이 다른 일반 컬럼에 종속되면 안 된다.

예: A → B, B → C 구조가 있으면 C는 A에 직접 종속되어야 한다.

### 적용된 내용

#### 1) users → drivers 구조

* `drivers.user_id` 는 users 테이블의 PK를 참조
* 드라이버 이름(name), 이메일(email) 등의 정보는 users 테이블에서만 관리
* drivers 테이블은 user_id에 직접 종속된 정보만 가짐
  → 이행적 종속 없음

#### 2) vehicles

* 모든 차량 정보(vehicle_type, brand, model, year)는 `vehicles.id` 에 직접 종속
* 특정 값이 다른 일반 컬럼에 종속되는 구조 없음
  → 3NF 충족

#### 3) ride_requests

* weather, status 등은 호출 ID(request_id)에 직접 종속
* 위치 정보가 다른 필드에 종속되는 구조 없음
  → 이행적 종속 없음

#### 요약

모든 테이블에서 일반 컬럼 간 종속 관계가 존재하지 않으므로 3NF 충족.

---

## 5. BCNF (Boyce–Codd Normal Form)

### 정의

모든 **결정자(Determinant)** 는 후보키(Candidate Key)여야 한다.
즉, 어떤 컬럼이 다른 컬럼을 결정한다면 그 컬럼은 반드시 후보키여야 한다.

### 적용된 내용

#### 1) vehicles(plate_number)

* `plate_number` 는 UNIQUE
* 차량을 식별할 수 있는 고유값 → 후보키
* plate_number → driver_id, model, year 등
  → 결정자가 후보키이므로 BCNF 충족

#### 2) drivers(user_id)

* user_id는 UNIQUE (논리적 후보키)
* user_id → rating_avg, status
  → BCNF 충족

#### 3) ride_requests(user_id)

* user_id는 결정자가 아님 (한 사용자가 여러 요청 가능)
* PK(id)만 결정자 역할을 수행
  → BCNF 충족

#### 4) trips(request_id)

* request_id는 UNIQUE
* request_id → driver_id, vehicle_id, fare 등
  → request_id는 후보키 역할을 할 수 있으므로 BCNF 충족

---

## 6. 정규화 적용 결과

프로젝트 ERD는 다음을 만족한다.

* 모든 테이블은 원자성을 지킴 → 1NF 충족
* 복합키가 없으므로 부분 종속 없음 → 2NF 충족
* 일반 컬럼 간 이행적 종속 없음 → 3NF 충족
* 모든 결정자가 후보키 또는 PK → BCNF 충족

정규화된 테이블 설계 덕분에:

1. 데이터 무결성 보장
2. 중복 최소화
3. 분석 및 확장 용이
4. 서비스 안정성 향상
5. 유지보수 및 스키마 확장 간편

---

## 7. 관련 문서

* [[ERD 개요]]
* [[SQL 스키마 (DDL)]]
* [[테이블 명세]]
* [[프로젝트 소개]]

---