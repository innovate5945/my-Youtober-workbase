# 05_SRS_v1.md

**원본 경로:** `raw/05_SRS_v1.md`
**문서 유형:** Software Requirements Specification (SRS v1.3)
**표준:** ISO/IEC/IEEE 29148:2018

## 개요
감정 제어 투자 SaaS의 소프트웨어 요구사항 정의서. PRD v0.1에서 정의된 제품 비전을 구현 가능한 기술 명세로 변환한 핵심 엔지니어링 문서.

## 핵심 내용

### 기술 스택 (MVP v1.3)
- **프론트엔드/백엔드:** Next.js (App Router) 풀스택 단일 코드베이스
- **DB:** Supabase (PostgreSQL + RLS), 개발 시 로컬 SQLite
- **AI:** Vercel AI SDK + Google Gemini API (복기 일지 추론)
- **결제:** Stripe
- **배포:** Vercel (Git Push 자동 배포)
- **월 인프라 예산:** $45 이내 (Vercel Pro $20 + Supabase Pro $25)

### SRS v1.3 MVP 변경 사항 (PRD 대비)
- **F2 데이터 섭취 방식 변경:** 증권사 OpenAPI 실시간 연동 → **CSV 수동 업로드**로 다운사이징 (비용/리스크 감소)
- **알람 트리거:** 실시간 시세 → **CSV 업로드 시점 트리거** (사후 분석 방식)
- **복기 일지:** 매크로 뉴스 자동 매칭 → **Gemini API 프롬프트 기반 추론**으로 대체

### 핵심 엔터티 (ERD)
USER → ACCOUNT → TRADE → TRADE_REVIEW
USER → ALERT_RULE → ALERT_LOG

### 비기능 요구사항 (NFR)
- 대시보드 p95 응답 ≤ 500ms
- CSV 파싱+적재 ≤ 5초 (1,000건 기준)
- Gemini 복기 생성 ≤ 30초
- 보안: TLS 1.3, RLS, 개인정보보호법 준수

### 비즈니스 KPI (MVP 최소 측정)
- 북극성: WAU 중 주간 뇌동매매 0회 유저 ≥ 40%
- D7 리텐션 ≥ 35%
- 평균 복기 시간 ≤ 3분 (p50)

## 관련 문서
- [SaaS Product](../entities/saas-product.md) · [MVP Features](../concepts/mvp-features.md)
- [Tech Stack](../concepts/tech-stack.md) · [데이터 락인](../concepts/data-lock-in.md)
