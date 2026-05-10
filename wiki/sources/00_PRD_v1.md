# 00_PRD_v1.md

**원본 경로:** `raw/00_PRD_v1.md`

## 개요
감정 제어 투자 SaaS의 제품 요구사항 정의서(PRD v0.1). 문제 정의부터 KPI, 사용자 스토리, 기능/비기능 요구사항, 시스템 아키텍처 결정(ADR)까지 전반적인 제품 명세를 다루고 있습니다.

## 핵심 내용 추출

### 1. 문제 정의 및 목표
- **문제:** 데이터 기반 투자를 지향하나 검증 도구가 없어 뇌동매매 반복.
- **목표(Outcome):** 주간 뇌동매매 0회, 매매 복기 3분 미만, 일일 매매 횟수 50% 감축.
- **KPI:** 북극성 지표(WAU 중 주간 뇌동매매 0회 비율 ≥ 40%), D7 리텐션(≥ 35%).

### 2. 사용자 여정과 페르소나
- **초기 집중 타겟:** '각성적 학습자' (시행착오~자립 단계).
- **여정 Pain Point:** 정보 과부하 → 뇌동매매 반복 → 조건검색 부재 → API 연동 한계.

### 3. 기능 요구사항 (MoSCoW)
- **Must (MVP):**
  - F1: 뇌동매매 방지 강제 제어 (핵심, 대체 불가능한 가치)
  - F2: 멀티 증권사 API 통합 연동 (기반 인프라)
  - F3: 자동 매매 복기 일지
  - F5: 통계 대시보드 + 매매횟수 브레이크
- **Should / Could (Post-MVP):**
  - F4: 노코드 백테스트/시그널 알람 (Phase 2)
  - F6: 24h 파생/코인 타점 모니터링 (Phase 2)

### 4. 아키텍처 및 설계 결정 (ADR)
- **증권사 연동:** 공식 Open API 우선, 스크래핑을 폴백으로 사용.
- **알람 시스템:** 서버 사이드 이벤트(SSE) 기반 단방향 알림 (비용 및 성능 최적화).
- **데이터 저장:** 클라우드 중앙 저장(PostgreSQL+S3)을 통한 '데이터 락인' 전략 구현.

## 관련 위키 문서
- **Entities:** [Target Audience](../entities/target-audience.md), [SaaS Product](../entities/saas-product.md)
- **Concepts:** [뇌동매매 (Impulsive Trading)](../concepts/impulsive-trading.md), [MVP Features](../concepts/mvp-features.md)
