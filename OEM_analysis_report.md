# OEM 개발 후보 분석 리포트 — 리도카인크림 500g

**작성일**: 2026-04-23
**분석 대상**: 5개 상품 (동일 카테고리: 리도카인 500g 외용제제)
**분석 기간**: **2025-01-01 ~ 2026-03-31** (조회 시점 전월 말일까지, 당월 미반영)
**데이터 원천**: Oracle PDIF `BASE_SKYZ_ORDER_INFO`
**결과물**: `oem_lidocaine_cream_analysis.html`

---

## 1. 배경 및 목적

SKYZ 매출 데이터를 기반으로 과거 판매 이력을 파악하여, OEM 자체 개발로 전환했을 때 수익성이 확보되는 상품을 선정하기 위한 기반 자료 구축.

직접 대체 가능한 동일 성분·용량 제품군을 하나의 비교 셋으로 묶어, 제조사별 매입가·판매가·매익률·판매 추이·거래처 침투도를 동시에 관찰한다.

---

## 2. 분석 대상

| GOODS_CD | 상품명 | 제조사 | 제형 |
|---|---|---|---|
| 00383 | 대한뉴팜 리도칸크림 500g 1개 | 대한뉴팜(주) | 외용제제 |
| 00963 | 비보존 유카인크림(리도카인) 500g 1개 | (주)유유제약 | 외용제제 |
| 03355 | 한국파바스 웰스카인크림(리도카인) 500g×1EA | (주)한국파비스제약 | 외용제제 |
| 04215 | 리도케인크림(리도카인) 500g/1개 | 아이월드제약 | 내복제(ERP 분류 오류로 추정) |
| 06119 | 리도플랜크림(리도카인) 500g/1개 | 태극제약(주) | 내복제(ERP 분류 오류로 추정) |

---

## 3. 분석 방법론

### 3.1 데이터 원천
- Oracle PDIF `BASE_SKYZ_ORDER_INFO` (SKYZ 주문/매출/원가 통합 테이블)

### 3.2 필수 필터
- **기간**: 2025-01-01 ~ 조회 시점 전월 말일(본 작업은 2026-03-31). 당월 데이터는 미마감이므로 제외
- **테스트 회원 제외**: PostgreSQL `analytics.erp_vendor_integration`에서 `UPPER(PD_TEST_FL)='Y'` 인 144명의 `MEM_NO` 목록을 Oracle `MEM_NO NOT IN (...)` 조건으로 적용
- **금액 기준**: `PAY_AMOUNT` (VAT 미포함) 사용
- **매입액 기준**: `ERP_COST_AMOUNT` (VAT 미포함) 사용

### 3.3 핵심 지표 정의
| 지표 | 공식 |
|---|---|
| 매입가(고정) | `MAX(ERP_COST_PRICE)` |
| 최저/최고 판매가 | `MIN/MAX(GOODS_PRICE)` |
| 평균 판매가(가중) | `SUM(PAY_AMOUNT) / SUM(GOODS_CNT)` |
| 매익률 | `(SUM(PAY_AMOUNT) - SUM(ERP_COST_AMOUNT)) / SUM(PAY_AMOUNT) × 100` |
| 고유 거래처수 | `COUNT(DISTINCT VENDER_CODE)` |

### 3.4 거래처수 집계 원칙 (필수)
거래처수는 **모든 집계에서 `COUNT(DISTINCT VENDER_CODE)` 고유값**으로 표시. 상품별·월별·연도별·전체 기간 통합 합계 모두 동일 원칙 적용. 단순 합산으로 "-" 처리나 총합 생략 금지.

---

## 4. 결과 요약

### 4.1 제품별 가격·매익률

| 상품 | 제조사 | 매입가 | 평균 판매가 | 매익률 |
|---|---|---:|---:|---:|
| 00383 | 대한뉴팜 | 17,001 | 19,141 | 19.26% |
| 00963 | 유유제약 | 21,000 | 23,183 | 17.65% |
| 03355 | 한국파비스 | 20,000 | 22,727 | 20.00% |
| 04215 | 아이월드 | 16,500 | 17,493 | 14.25% |
| 06119 | **태극제약** | **14,000** | 16,477 | **22.76%** |

### 4.2 2025년 실적

| 상품 | 수량 | 매출액 | 수량비율 | 매출비율 | 거래처수(고유) |
|---|---:|---:|---:|---:|---:|
| 00383 대한뉴팜 | 7,993 | 152,640,267 | 57.57% | 59.28% | 348 |
| 00963 유유 | 255 | 5,797,759 | 1.84% | 2.25% | 16 |
| 03355 파비스 | 240 | 5,454,545 | 1.73% | 2.12% | 27 |
| 04215 아이월드 | 5,396 | 93,593,636 | 38.86% | 36.35% | 293 |
| 06119 태극 | 0 | 0 | 0.00% | 0.00% | 0 |
| **합계 (거래처는 고유값)** | **13,884** | **257,486,207** | 100% | 100% | **520** |

### 4.3 2026년 YTD 실적 (2026-01 ~ 03, 3개월, 전월 마감)

| 상품 | 수량 | 매출액 | 수량비율 | 매출비율 | 거래처수(고유) |
|---|---:|---:|---:|---:|---:|
| 00383 대한뉴팜 | 2,723 | 52,471,369 | 46.68% | 49.03% | 176 |
| 00963 유유 | -22 | -396,091 | -0.38% | -0.37% | 6 |
| 03355 파비스 | 87 | 1,977,273 | 1.49% | 1.85% | 10 |
| 04215 아이월드 | 1,939 | 34,720,923 | 33.24% | 32.45% | 142 |
| 06119 태극 | 1,107 | 18,239,992 | 18.98% | 17.04% | 143 |
| **합계 (거래처는 고유값)** | **5,834** | **107,013,466** | 100% | 100% | **394** |

> 합계 행의 거래처수는 상품별 수치를 더한 값이 아니라 `COUNT(DISTINCT VENDER_CODE)`로 계산한 고유 병원 수입니다. 동일 병원이 여러 상품을 구매해도 1번만 카운트됩니다.

### 4.4 월별 5개 상품 통합 고유 거래처수 (중복 제거)

| 월 | 고유 병원수 | 월 | 고유 병원수 | 월 | 고유 병원수 |
|---|---:|---|---:|---|---:|
| 25.01 | 87 | 25.06 | 118 | 25.11 | 166 |
| 25.02 | 96 | 25.07 | 125 | 25.12 | 191 |
| 25.03 | 131 | 25.08 | 136 | 26.01 | 180 |
| 25.04 | 138 | 25.09 | 144 | 26.02 | 185 |
| 25.05 | 121 | 25.10 | 139 | 26.03 | **233** |

**전체 기간 고유 병원수(5개 상품 통합): 619개**

---

## 5. OEM 관점 인사이트

- **카테고리 동질성 확보**: 5개 상품 모두 리도카인 500g 외용제제로 완전 대체 가능 → 직접적 OEM 경쟁군 성립.
- **시장 지배 상품**: 대한뉴팜(00383)이 2025년 59.3% → 2026 1분기 49.0%로 비중이 줄고 있음. 신규 상품(태극) 진입에 따른 자연스러운 점유율 분산.
- **가격 경쟁력 1위 후보**: 태극제약(06119)은 매입가 14,000원으로 최저, 매익률 22.76%로 최고. 2026-02 본격 진입 후 1분기 143곳 병원·1,107개 판매 → **OEM 벤치마크 매입가 설정의 1순위 기준**.
- **2위 후보**: 아이월드(04215)는 2025 하반기 급성장(12월 1,040개 피크, 거래처 103곳)으로 수요 기반 탄탄. 단 매익률 14.3%로 최저 → 가격 민감형 시장의 존재 확인.
- **판매 부진 상품**: 유유제약(00963)은 2026 1분기 환불(-22개)로 실질 퇴출 가능성. 한국파비스(03355)도 연 200~300개 수준.

### OEM 타겟 가격 시뮬레이션
- 현재 대한뉴팜+아이월드 합산 월간 판매량(2026-03 기준): **1,355개 × 12개월 = 연 약 16,000개 수요 가시성 확보**
- OEM 매입가를 태극제약 수준(14,000원)으로 확보 가정
- 기존 평균 판매가 19,141원(대한뉴팜 수준) 유지 시
- **예상 매익률: (19,141 − 14,000) / 19,141 × 100 ≈ 26.9%**
- 현재 대한뉴팜 매익률(19.26%) 대비 +7.6%p 개선 여지

---

## 6. 재현 가능한 SQL

### 6.1 테스트 회원 목록 (PostgreSQL analytics)
```sql
SELECT MEM_NO
FROM erp_vendor_integration
WHERE UPPER(PD_TEST_FL) = 'Y'
  AND MEM_NO IS NOT NULL;
-- 결과: 144명
```

### 6.2 제품별 가격·매익률 요약 (Oracle PDIF)

기간 규칙: 시작일 = `'20250101'` 고정, 종료일 = `TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')` (조회 시점 전월 말일)

```sql
SELECT
  GOODS_CD,
  MAX(GOODS_NM)         AS GOODS_NM,
  MAX(BRAND_NM)         AS BRAND_NM,
  MAX(FORMULATION_TYPE) AS FORMULATION_TYPE,
  ROUND(MAX(ERP_COST_PRICE))                                   AS COST_PRICE,
  ROUND(MIN(GOODS_PRICE))                                      AS SALE_PRICE_MIN,
  ROUND(SUM(PAY_AMOUNT)/NULLIF(SUM(GOODS_CNT),0))              AS SALE_PRICE_AVG,
  ROUND(MAX(GOODS_PRICE))                                      AS SALE_PRICE_MAX,
  ROUND((SUM(PAY_AMOUNT)-SUM(ERP_COST_AMOUNT))
        / NULLIF(SUM(PAY_AMOUNT),0) * 100, 2)                  AS MARGIN_PCT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN ('00383','00963','03355','04215','06119')
  AND MEM_NO NOT IN (/* 테스트 회원 MEM_NO 144개 */)
GROUP BY GOODS_CD
ORDER BY GOODS_CD;
```

### 6.3 연도별 실적
```sql
SELECT
  GOODS_CD,
  ORDER_YYYY                                                    AS YEAR,
  ROUND(SUM(GOODS_CNT))                                         AS QTY,
  ROUND(SUM(PAY_AMOUNT))                                        AS REVENUE,
  ROUND(SUM(ERP_COST_AMOUNT))                                   AS COST,
  COUNT(DISTINCT VENDER_CODE)                                   AS VENDOR_CNT,
  ROUND((SUM(PAY_AMOUNT)-SUM(ERP_COST_AMOUNT))
        / NULLIF(SUM(PAY_AMOUNT),0) * 100, 2)                   AS MARGIN_PCT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN ('00383','00963','03355','04215','06119')
  AND MEM_NO NOT IN (/* 테스트 회원 */)
GROUP BY GOODS_CD, ORDER_YYYY
ORDER BY GOODS_CD, YEAR;
```

### 6.4 월별 판매량·매출·거래처수
```sql
SELECT
  GOODS_CD,
  SUBSTR(ORDER_YMD,1,6)        AS YM,
  ROUND(SUM(GOODS_CNT))        AS QTY,
  ROUND(SUM(PAY_AMOUNT))       AS REVENUE,
  ROUND(SUM(ERP_COST_AMOUNT))  AS COST,
  COUNT(DISTINCT VENDER_CODE)  AS VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN ('00383','00963','03355','04215','06119')
  AND MEM_NO NOT IN (/* 테스트 회원 */)
GROUP BY GOODS_CD, SUBSTR(ORDER_YMD,1,6)
ORDER BY GOODS_CD, YM;
```

### 6.5 월별 통합 고유 거래처수 (중복 제거)
```sql
SELECT
  SUBSTR(ORDER_YMD,1,6)        AS YM,
  COUNT(DISTINCT VENDER_CODE)  AS UNIQ_VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN ('00383','00963','03355','04215','06119')
  AND MEM_NO NOT IN (/* 테스트 회원 */)
GROUP BY SUBSTR(ORDER_YMD,1,6)
ORDER BY YM;
```

---

## 7. 산출물 목록

| 파일 | 설명 |
|---|---|
| `oem_lidocaine_cream_analysis.html` | 인터랙티브 HTML 대시보드 (KPI, 가격표, 연도별·월별 테이블, Chart.js 라인차트) |
| `OEM_analysis_report.md` | 본 리포트 |
| `SKILL.md` | 동일 분석 방법론을 다른 상품군에 재적용할 수 있는 재사용 스킬 |

---

## 8. 다음 단계 제안

1. **태극제약 06119의 품질/공급 안정성 확인**: 신규 진입 상품이라 품질 검증 필요. 3개월 이상 지켜본 후 벤치마크로 삼을지 결정.
2. **아이월드 04215 공급처와의 재협상**: 매입가 16,500원 → 15,000원 수준으로 낮출 수 있다면 OEM 전환 없이도 매익률 개선 가능.
3. **OEM 제조사 후보 탐색**: 리도카인 500g 기준 매입가 13,000~14,000원, MOQ 15,000~20,000개 수준의 제조 파트너 발굴.
4. **직접 경쟁 품목 확장**: 리도카인 250g, 100g 용량 또는 유사 국소마취제(프릴로카인 등) 품목으로 분석 확장.
