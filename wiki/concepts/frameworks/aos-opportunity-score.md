# AOS 기회점수 프레임워크 (Adjusted Opportunity Score)

## 정의
페르소나별 Pain Point의 중요도(Importance)와 기존 대안에 대한 만족도(Satisfaction)를 기반으로 **혁신 기회의 크기**를 정량화하는 분석 프레임워크.

## 수식
```
AOS = Importance × (1 - Satisfaction / 5)
DOS = AOS × TAM(%)  (시장 규모 반영)
```
- **5점 척도** 사용, 기준점 3.0
- AOS가 높을수록 = 중요하지만 기존 대안이 부족 = **혁신 기회**

## 사분면 매핑
| 사분면 | 조건 | 전략 |
|---|---|---|
| **Q1 혁신기회 🔥** | High Importance + Low Satisfaction | MVP 핵심 타겟 — 자원 100% 집중 |
| **Q2 개선기회** | High Importance + High Satisfaction | 프리미엄 Tier로 고도화 검토 |
| **Q3 유지보완** | Low Importance + Low Satisfaction | UX 성숙 후 전환 허들 낮추기 |
| **Q4 과잉투자** | Low Importance + High Satisfaction | 마케팅 배제 — Pain 공감도 없음 |

## 프로젝트 적용 결과 (핵심)
- **최고 AOS (4.0):** 김민수 (Core), 송민철 (Extreme) — 뇌동매매 통제
- **최고 DOS (3.2):** 김민수 — 시장 규모도 가장 넓음
- **Non-user (0.2~0.4):** 권기태, 윤희영 — 완전 배제

## 출처
- [AOS 매트릭스](../sources/10_AOS.md) · [JTBD 심층리포트](../sources/11_JTBD-report.md)
