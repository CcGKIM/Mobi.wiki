# 🚕 모빌리티 배차 시스템 프로젝트

## 🧭 프로젝트 개요
- [[홈]]
- [[프로젝트 소개]]
- [[전체 아키텍처 개요]]

---

## 🗂 데이터베이스 설계
- [[ERD 개요]]
- [[정규화 (1NF · 2NF · 3NF · BCNF)]]
- [[테이블 명세]]
  - [[users 테이블]]
  - [[drivers 테이블]]
  - [[vehicles 테이블]]
  - [[ride_requests 테이블]]
  - [[assignment_attempts 테이블]]
  - [[trips 테이블]]
- [[SQL 스키마 (DDL)]]

---

## 🏗 백엔드(Spring Boot)
- [[백엔드 구조 개요]]
- [[프로젝트 패키지 구조]]
- [[DB 연결 설정 (JPA)]]
- [[엔티티(Entity) 문서]]
  - [[User 엔티티]]
  - [[Driver 엔티티]]
  - [[Vehicle 엔티티]]
  - [[RideRequest 엔티티]]
  - [[AssignmentAttempt 엔티티]]
  - [[Trip 엔티티]]
- [[리포지토리(Repository) 계층]]
- [[서비스(Service) 계층]]
- [[컨트롤러(Controller) 계층]]
- [[JWT · 인증/인가(Security)]]
- [[API 문서]]

---

## 🤖 AI 모듈
- [[AI 아키텍처 개요]]
- [[벡터 DB · 임베딩 구조 (ChromaDB)]]
- [[RAG 파이프라인]]
- [[LangGraph 기반 워크플로우]]
- [[배차 점수화 모델(Dispatch Scoring Model)]]

---

## ☁ 인프라 & 클라우드
- [[GCP 인프라 구성]]
- [[BigQuery 스키마]]
- [[Airflow ETL 파이프라인]]
- [[도커/컨테이너 및 배포]]

---

## 📊 분석 & 모니터링
- [[배차 성능 지표 분석]]
- [[드라이버 수락률 분석]]
- [[ETA/ETD 예측 모델]]

---

## 🧪 테스트
- [[유닛 테스트(Unit Test)]]
- [[통합 테스트(Integration Test)]]
- [[부하 테스트(Load Test)]]

---

## 📝 부록
- [[용어 정리]]
- [[참고 자료]]
- [[변경 이력(Changelog)]]