# Tech Stack (기술 스택)

## 정의
감정 제어 투자 SaaS MVP v1.3의 기술 구현 스택. 1인 개발자/소규모 팀이 최소 비용으로 빠르게 MVP를 구축·배포할 수 있도록 설계.

## 스택 구성

| 레이어 | 기술 | 선택 이유 |
|---|---|---|
| **프론트/백엔드** | Next.js (App Router) | 풀스택 단일 코드베이스, Server Actions |
| **UI** | Tailwind CSS + shadcn/ui | AI 코드 생성 효율성, 일관성 강제 |
| **DB** | Supabase (PostgreSQL + RLS) | BaaS, Row-Level Security로 데이터 격리 |
| **AI** | Vercel AI SDK + Google Gemini | 복기 일지 프롬프트 기반 추론 |
| **결제** | Stripe | PCI DSS 준수 구독 결제 |
| **배포** | Vercel (Git Push 자동) | 서버리스, CI/CD 자동 |
| **개발 DB** | SQLite (로컬) | 개발 환경 간소화 |

## 월 예산
- Vercel Pro: $20/월
- Supabase Pro: $25/월
- **합계: $45/월**

## 아키텍처 결정 (ADR 요약)
- **ADR-001:** 증권사 연동 — MVP에서는 CSV 수동 업로드, 향후 공식 API 우선 + 스크래핑 폴백
- **ADR-002:** 알람 — SSE 기반 단방향 (WebSocket 대비 40% 비용 절감)
- **ADR-003:** 데이터 저장 — 클라우드 중앙 저장 ([데이터 락인](data-lock-in.md) 전략)

## 출처
- [SRS](../sources/05_SRS_v1.md) · [PRD](../sources/00_PRD_v1.md)
