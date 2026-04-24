---
name: oem-candidate-analyzer
description: "플랜닥스 OEM 개발 후보 상품 분석 스킬. SKYZ 매출 데이터(PDIF.BASE_SKYZ_ORDER_INFO)를 기반으로 GOODS_CD 목록을 받아 제조사별·월별 판매수량·실주문액·매입금액·매익률·거래처수를 집계하고 HTML 대시보드를 생성합니다. 다음 요청에 사용하세요: (1) 특정 상품군의 OEM 개발 가치 평가, (2) 동일 카테고리 경쟁 제품 간 가격·매익률·시장점유 비교, (3) 상품별 월별 판매 추이 및 병원 침투도 분석."
---

# OEM 개발 후보 상품 분석

## 언제 사용하는가

사용자가 **특정 GOODS_CD 목록**(또는 특정 카테고리)에 대해 다음과 같이 물어볼 때:
- "이 상품들의 OEM 개발 여부를 검토하고 싶다"
- "제품군의 매입가·판매가·매익률·판매 추이를 비교해줘"
- "월별 출고수량·매출액·거래처수를 상품별로 뽑아줘"

## ⛔ 가장 중요한 규칙 — 전체 상품 대상 추출 금지

**이 스킬은 절대로 전체 상품(BASE_SKYZ_ORDER_INFO의 모든 GOODS_CD)을 대상으로 실행하면 안 됩니다.**

- 데이터 볼륨이 매우 큼 (전 기간 약 3,900개 상품, 31만+ 행) → 의미 있는 OEM 의사결정 자료로 정제 불가.
- 쿼리 결과 행 수 제한(1,000행)을 초과해 반복 페이지네이션 쿼리가 필요해지고, 결과의 가독성도 크게 떨어짐.
- OEM 개발은 본질적으로 **"어떤 특정 상품을 자체 제조로 전환할지"** 를 판단하는 활동이므로, 비교 대상은 항상 사용자가 명확히 지정해야 함.

### 필수 행동 원칙

1. **GOODS_CD 목록이 없으면 작업을 시작하지 않는다.** 사용자가 "OEM 분석 해줘" 같이 목록 없이 요청하면, 반드시 먼저 다음 중 하나를 물어서 범위를 좁힌다:
   - 비교하려는 **GOODS_CD 목록**을 알려주세요 (권장)
   - 특정 **BRAND_CD**(제조사) 또는 **GOODS_GROUP_NM / FORMULATION_TYPE** 조건
   - **상품명 키워드**(예: "리도카인 크림")로 후보를 좁히고 싶은지

2. **후보 탐색이 필요한 경우**, 먼저 해당 조건에 맞는 GOODS_CD 후보 리스트를 뽑아 보여주고 사용자가 확정한 코드 목록으로만 본 분석을 실행한다. 후보 탐색 단계에서도 전체 상품을 스캔하는 쿼리는 피하고 반드시 `WHERE` 절로 BRAND_CD·상품명·기간 조건을 좁힌다.

3. **권장 상품 수**: 2~10개. 10개를 넘기면 HTML 대시보드 색상·가독성이 떨어지므로 사용자에게 핵심 후보로 좁힐 것을 제안한다.

4. **GOODS_CD 없이 요청이 들어와도 임의로 Top-N 상품을 선정해 분석하지 않는다.** "매출 상위 10개"처럼 자동 선정이 필요하다면 반드시 사용자에게 기준(판매수량/매출/매익률 등)과 대상 카테고리를 확인한 뒤 실행한다.

### 잘못된 사용 예

```
❌ 사용자: "OEM 대상 찾아줘"
❌ Claude: [전체 상품 중 매출 상위 50개를 임의로 뽑아 분석]
```

### 올바른 사용 예

```
✅ 사용자: "OEM 대상 찾아줘"
✅ Claude: "OEM 검토는 특정 상품 간의 비교가 가장 효과적입니다.
           다음 중 어떤 방식으로 대상을 지정하시겠어요?
           (1) GOODS_CD 목록 직접 전달
           (2) 특정 제조사(BRAND_CD) 상품 전체
           (3) 상품명 키워드로 후보 탐색 (예: '리도카인')
           (4) 특정 품목군(GOODS_GROUP_NM 또는 FORMULATION_TYPE) 기준"
```

```
✅ 사용자: "리도카인 크림류 OEM 검토해줘"
✅ Claude: [1단계: "리도카인 크림" 키워드로 GOODS_CD 후보 10개 미만 추출]
         → [사용자에게 후보 목록 제시 및 최종 대상 확정 요청]
         → [확정된 GOODS_CD로만 본 분석 실행]
```

## 입력

- **필수**: `GOODS_CD` 목록 (ERP 상품코드, 2~10개 권장)
- **기간 기본값 (고정)**: `2025-01-01` ~ **조회 시점 전월 말일** (예: 오늘이 2026-04-23이면 `20250101` ~ `20260331`)

### ⚠️ 기간 기준 규칙 (필수)

모든 집계·월별 추이의 기본 기간은 **2025년 1월 1일부터 조회 시점의 전월 말일까지** 로 고정합니다.

- **이유 1**: 현재 진행 중인 월(당월)은 데이터가 미완성이라 매출·수량·매익률 비교를 왜곡시킴. 월별 추이에서 마지막 막대가 비정상적으로 낮게 찍히면 오해를 유발함.
- **이유 2**: ERP 매입금액(`ERP_COST_AMOUNT`) 및 매익률은 월 마감 후에야 확정되는 값이 많음. 당월 매입가·매익률은 최종치와 다를 수 있음.
- **이유 3**: 사용자 간 재현성·비교 가능성 확보. "이번 달 포함 여부"로 결과가 달라지는 것을 방지.

### 기간 계산 방법

```
기준일(SYSDATE) 기준:
- 시작일 = '20250101' (고정)
- 종료일 = TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
         즉 "이번달 1일의 하루 전" = "지난달 말일"
```

#### Oracle SQL 표현
```sql
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
```

#### 수동 계산 예시

| 조회 시점 | 시작일 | 종료일 | 월별 추이 |
|---|---|---|---|
| 2026-04-23 | 20250101 | 20260331 | 2025-01 ~ 2026-03 (15개월) |
| 2026-05-10 | 20250101 | 20260430 | 2025-01 ~ 2026-04 (16개월) |
| 2026-01-05 | 20250101 | 20251231 | 2025-01 ~ 2025-12 (12개월) |

### 예외: 사용자가 명시적으로 기간을 지정한 경우

사용자가 "당월 포함해서 보여줘" 또는 "2025년까지만 보고 싶다" 등 구체적 기간을 지정하면 해당 기간을 사용하되, **리포트·대시보드 상단에 "데이터 기준 기간"을 명시**하고 "기본 권장 기간은 2025-01 ~ 전월 말일" 문구를 함께 표기하여 비교 기준 차이를 명확히 한다.

### 주의: 연도별 실적 계산 시

2026년 실적 비율을 계산할 때는 기간이 부분년도(예: 2026-01~03)임을 사용자에게 명확히 표시한다. 2025년 전체 vs 2026년 1분기를 그대로 비교하지 않고, 필요 시 "월평균 추세" 또는 "2026 YTD(3개월) → 연환산" 을 함께 제시한다.

### GOODS_CD 후보 탐색 쿼리 (사용자 확인용, 본 분석 전 선행 단계)

사용자가 GOODS_CD를 모를 때만 사용. 조건은 반드시 지정:

```sql
-- 상품명 키워드 + 카테고리 조건으로 좁힌 후보 탐색
SELECT
  GOODS_CD,
  MAX(GOODS_NM)           AS GOODS_NM,
  MAX(BRAND_NM)           AS BRAND_NM,
  MAX(GOODS_GROUP_NM)     AS GOODS_GROUP_NM,
  MAX(FORMULATION_TYPE)   AS FORMULATION_TYPE,
  ROUND(SUM(GOODS_CNT))   AS TOTAL_QTY,
  ROUND(SUM(PAY_AMOUNT))  AS TOTAL_REV,
  COUNT(DISTINCT VENDER_CODE) AS VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN :start AND :end
  AND (GOODS_NM LIKE '%리도카인%' OR GOODS_NM LIKE '%lidocaine%')  -- 반드시 키워드·코드 조건 포함
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY GOODS_CD
HAVING SUM(PAY_AMOUNT) > 0
ORDER BY TOTAL_REV DESC
FETCH FIRST 20 ROWS ONLY;
```

> ⚠️ 후보 탐색이라도 `WHERE` 조건 없이 전체 상품 스캔은 수행하지 말 것. 최소한 상품명 키워드, BRAND_CD, 또는 GOODS_GROUP_NM 중 하나 이상으로 범위를 좁혀야 함.

## 출력 (표준 산출물)

1. **인터랙티브 HTML 대시보드** — KPI 카드, 가격·매익률 테이블, 연도별 요약, 월별 라인차트 3종(수량/매출/거래처수)
2. **Markdown 리포트** — 본 스킬 산출물의 해석, 인사이트, 재현 가능한 SQL
3. **(선택) 검증 쿼리 결과** — 총합 교차 검증용

파일 저장 위치: 사용자가 선택한 작업 폴더 (일반적으로 `pd-oem-analysis` 프로젝트 폴더)

---

## 핵심 데이터 원천

| 테이블 | DB | 용도 |
|---|---|---|
| `PDIF.BASE_SKYZ_ORDER_INFO` | Oracle | 주문·매출·원가 원본 |
| `analytics.erp_vendor_integration` | PostgreSQL | 테스트 회원 식별 |

⚠️ **크로스 DB 조인 불가** — 항상 2단계로 분리 조회

---

## 필수 전처리

### 테스트 회원 제외
```sql
-- Step 1 (PostgreSQL)
SELECT MEM_NO
FROM erp_vendor_integration
WHERE UPPER(PD_TEST_FL) = 'Y'
  AND MEM_NO IS NOT NULL;
-- 결과를 MEM_NO 리스트로 확보 (2026-04 기준 144명)

-- Step 2 (Oracle)
... WHERE MEM_NO NOT IN (/* 위 결과 */)
```

> ⚠️ `PD_TEST_FL`은 소문자 `'y'`로 저장되는 경우가 있음 → 반드시 `UPPER()` 적용

---

## 집계 지표 정의

| 지표 | 컬럼·공식 | 비고 |
|---|---|---|
| 매입가(고정) | `MAX(ERP_COST_PRICE)` | 단일 상품 내 동일값인 경우 MAX/MIN/AVG 동일 |
| 최저 판매가 | `MIN(GOODS_PRICE)` | 단가성 금액 |
| 최고 판매가 | `MAX(GOODS_PRICE)` | |
| 평균 판매가(가중) | `SUM(PAY_AMOUNT)/SUM(GOODS_CNT)` | **권장** — 실제 거래 기반 |
| 판매수량 | `SUM(GOODS_CNT)` | 환불/취소 시 음수 |
| 실주문액 | `SUM(PAY_AMOUNT)` | **VAT 미포함** |
| 매입금액 | `SUM(ERP_COST_AMOUNT)` | **VAT 미포함** |
| 매익률 | `(SUM(PAY_AMOUNT)-SUM(ERP_COST_AMOUNT))/SUM(PAY_AMOUNT)*100` | VAT 미포함 기준 |
| 판매처수(per product) | `COUNT(DISTINCT VENDER_CODE)` | 해당 상품만 대상 |

### 거래처수 집계 규칙 ⚠️ (가장 중요)

**거래처수는 어떤 집계에서도 항상 `COUNT(DISTINCT VENDER_CODE)` 로 중복을 제거한 고유값으로 표시한다.** 단순 합산(`SUM` 또는 월별/상품별 숫자를 더하기)은 절대 금지.

#### 적용 대상 (모든 집계 지점)

| 집계 단위 | 올바른 집계 방식 |
|---|---|
| 상품 × 월 | `COUNT(DISTINCT VENDER_CODE)` — 해당 월에 그 상품을 산 고유 병원수 |
| 상품 × 연도 | `COUNT(DISTINCT VENDER_CODE)` — 해당 연도에 그 상품을 산 고유 병원수 |
| 상품 전체 기간 | `COUNT(DISTINCT VENDER_CODE)` — 전 기간 그 상품을 산 고유 병원수 |
| **월별 합계 (N개 상품 통합)** | `COUNT(DISTINCT VENDER_CODE) ... GROUP BY YM` — 해당 월에 대상 상품 중 1건이라도 산 고유 병원수 |
| **연도별 합계 (N개 상품 통합)** | `COUNT(DISTINCT VENDER_CODE) ... GROUP BY YEAR` — 해당 연도 전체에서 1건이라도 산 고유 병원수 |
| **전체 기간 합계 (N개 상품 통합)** | `COUNT(DISTINCT VENDER_CODE)` — 전 기간 1건이라도 산 고유 병원수 |

#### 절대 하지 말 것

```
❌ 대시보드 합계 행의 거래처수 = 상품별 월별 거래처수의 단순 합산
❌ 연간 거래처수 = (1월 거래처수) + (2월 거래처수) + ... + (12월 거래처수)
❌ 합계 행에 "-" 로 표시해서 계산을 피함 (반드시 고유값을 표시)
```

#### 반드시 할 것

```
✅ 합계 행의 거래처수는 별도 쿼리로 구한 COUNT(DISTINCT VENDER_CODE) 값 표시
✅ "합계(거래처는 고유값)" 처럼 라벨로 고유 기반임을 명시
✅ 표 하단 주석에 계산 방식을 명시
```

#### 필수 보조 쿼리 (매 분석마다 실행)

```sql
-- (A) 월별 통합 고유 거래처수 (대상 상품 중 1건 이상 구매)
SELECT SUBSTR(ORDER_YMD,1,6) AS YM,
       COUNT(DISTINCT VENDER_CODE) AS UNIQ_VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY SUBSTR(ORDER_YMD,1,6)
ORDER BY YM;

-- (B) 연도별 통합 고유 거래처수
SELECT ORDER_YYYY AS YEAR,
       COUNT(DISTINCT VENDER_CODE) AS UNIQ_VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY ORDER_YYYY
ORDER BY YEAR;

-- (C) 전체 기간 통합 고유 거래처수 (단일 값)
SELECT COUNT(DISTINCT VENDER_CODE) AS UNIQ_VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list);

-- (D) 상품별 전체 기간 고유 거래처수
SELECT GOODS_CD, COUNT(DISTINCT VENDER_CODE) AS UNIQ_VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY GOODS_CD;
```

> **왜**: 동일 병원이 여러 상품을 구매하거나 여러 달에 걸쳐 구매하면 단순 합산 시 중복 카운트되어 실제 고객 수보다 2~3배 부풀려질 수 있음. OEM 시장 규모·침투도 판단에서 과대 추정 → 잘못된 의사결정 유발.

---

## 표준 쿼리 템플릿

> 모든 쿼리의 `:start` = `'20250101'`, `:end` = `TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')` (전월 말일) 기본값 사용. 사용자가 명시적으로 다른 기간을 지정한 경우에만 변경.

### 1) 제품 기본정보 + 가격·매익률
```sql
SELECT
  GOODS_CD,
  MAX(GOODS_NM)         AS GOODS_NM,
  MAX(BRAND_CD)         AS BRAND_CD,
  MAX(BRAND_NM)         AS BRAND_NM,
  MAX(GOODS_GROUP_NM)   AS GOODS_GROUP_NM,
  MAX(FORMULATION_TYPE) AS FORMULATION_TYPE,
  ROUND(MAX(ERP_COST_PRICE))                                    AS COST_PRICE,
  ROUND(MIN(GOODS_PRICE))                                       AS SALE_PRICE_MIN,
  ROUND(SUM(PAY_AMOUNT)/NULLIF(SUM(GOODS_CNT),0))               AS SALE_PRICE_AVG,
  ROUND(MAX(GOODS_PRICE))                                       AS SALE_PRICE_MAX,
  ROUND((SUM(PAY_AMOUNT)-SUM(ERP_COST_AMOUNT))
        /NULLIF(SUM(PAY_AMOUNT),0)*100, 2)                      AS MARGIN_PCT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY GOODS_CD
ORDER BY GOODS_CD;
```

### 2) 연도별 실적
```sql
SELECT GOODS_CD, ORDER_YYYY AS YEAR,
       ROUND(SUM(GOODS_CNT))        AS QTY,
       ROUND(SUM(PAY_AMOUNT))       AS REVENUE,
       ROUND(SUM(ERP_COST_AMOUNT))  AS COST,
       COUNT(DISTINCT VENDER_CODE)  AS VENDOR_CNT,
       ROUND((SUM(PAY_AMOUNT)-SUM(ERP_COST_AMOUNT))
             /NULLIF(SUM(PAY_AMOUNT),0)*100, 2) AS MARGIN_PCT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY GOODS_CD, ORDER_YYYY
ORDER BY GOODS_CD, YEAR;
```

### 3) 월별 상세 (수량·매출·거래처)
```sql
SELECT GOODS_CD,
       SUBSTR(ORDER_YMD,1,6) AS YM,
       ROUND(SUM(GOODS_CNT))        AS QTY,
       ROUND(SUM(PAY_AMOUNT))       AS REVENUE,
       ROUND(SUM(ERP_COST_AMOUNT))  AS COST,
       COUNT(DISTINCT VENDER_CODE)  AS VENDOR_CNT
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list)
GROUP BY GOODS_CD, SUBSTR(ORDER_YMD,1,6)
ORDER BY GOODS_CD, YM;
```

### 4) 통합 고유 거래처수 (전체 기간)
```sql
SELECT COUNT(DISTINCT VENDER_CODE) AS UNIQ_VEN_TOTAL
FROM PDIF.BASE_SKYZ_ORDER_INFO
WHERE ORDER_YMD BETWEEN '20250101'
                   AND TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')
  AND GOODS_CD IN (:goods_cd_list)
  AND MEM_NO NOT IN (:test_mem_no_list);
```

---

## ⛔ 대화 vs 재추출 구분 규칙 (중요)

사용자가 기존 분석 결과물(HTML 대시보드, 리포트 등)이 있는 상태에서 추가 질문·요청을 해올 때, **자동으로 쿼리를 다시 실행하거나 산출물을 재생성하지 않는다.** 사용자의 의도가 다음 중 어느 쪽인지를 먼저 판단한다.

### (A) 질문/상의 모드 (쿼리 실행 금지)

사용자가 다음과 같은 표현으로 요청할 때는 **DB 쿼리·파일 생성 없이 대화로만 응답**한다.

- "이런 항목도 추가로 볼 수 있나요?"
- "이 데이터로 OO도 알 수 있을까요?"
- "11개도 가능할까요?" / "기간을 늘릴 수 있나요?"
- "이거 어떻게 해석하면 될까요?"
- "이 수치가 왜 이렇게 나왔을까요?"
- 단순 확인·궁금증·가능성 타진 질문

#### 이때 Claude의 응답 방식
- **기존 결과물/메모리에 있는 정보로만** 답변
- 가능 여부만 설명 (예: "네, 가능합니다. 색상 팔레트를 확장하면 됩니다")
- 필요 시 예상 결과물의 형태·한계를 설명
- **쿼리 실행 금지, 파일 생성 금지, 재집계 금지**
- 끝에 "실제로 자료를 다시 뽑으시려면 말씀해주세요" 같이 재추출 트리거를 안내

### (B) 재추출 모드 (쿼리 실행 및 산출물 갱신)

사용자가 다음과 같은 **명시적 재추출 트리거**를 사용했을 때만 실제 쿼리를 실행하고 결과물을 생성/갱신한다.

- "이 내용을 기준으로 자료를 다시 추출해줘"
- "재집계해줘" / "다시 뽑아줘"
- "새로 분석해줘" / "새 대시보드 만들어줘"
- "OO 조건으로 갱신해줘"
- "확정, 진행해줘"
- 명확한 실행 동사가 들어간 요청

### 대화 예시

```
❌ 잘못된 흐름
사용자: "영업1팀 담당 거래처만 따로 볼 수도 있나요?"
Claude: [즉시 쿼리 재실행 + 대시보드 재생성]
```

```
✅ 올바른 흐름
사용자: "영업1팀 담당 거래처만 따로 볼 수도 있나요?"
Claude: "네, 가능합니다. SALESMAN_NAME 기반으로 영업1팀 4명(정회운·고동민·이시현·김민정)
        담당 거래처만 필터링해서 동일 구조의 대시보드를 만들 수 있어요. 다만:
        - 샘플 수가 작아질 수 있음(특히 하위 상품)
        - 기존 리포트와 별도 파일로 저장하는 게 깔끔합니다
        실제로 자료를 다시 뽑으시려면 '영업1팀 기준으로 재추출해줘' 라고 말씀해주세요."

사용자: "영업1팀 기준으로 재추출해줘"
Claude: [이제 쿼리 실행 + 새 대시보드 생성]
```

### 판단이 애매한 경우

트리거 단어가 애매할 때는 **쿼리 실행 전에 반드시 확인 질문**을 한다:
> "답변/논의만 드릴까요, 아니면 실제 자료를 재추출해서 대시보드를 갱신할까요?"

### 이 규칙의 이유

- DB 부하 최소화 (담당자 간 대화 중 쿼리가 매번 실행되면 서버 리소스 낭비)
- 결과물 안정성 (연속 질문마다 파일이 갱신되면 버전 관리가 어려움)
- 대화 흐름 개선 (가능성 탐색과 실제 실행을 분리하여 담당자가 충분히 검토 후 실행 결정)

---

## 실행 절차 (7단계)

0. **대상 범위 확인 (게이트)** — GOODS_CD 목록이 있는지 확인. **없으면 반드시 사용자에게 목록을 요청하거나 후보 탐색 쿼리로 좁혀서 확정받은 뒤 다음 단계로 진행.** 전체 상품 스캔으로 바로 넘어가지 않는다.
1. **대상 상품 확정 + 기간 결정** — 확정된 GOODS_CD 목록(2~10개) 확인. **기간은 기본적으로 2025-01-01 ~ 조회 시점 전월 말일로 고정**. 사용자가 다른 기간을 명시한 경우에만 변경하되 리포트 상단에 명시.
2. **테스트 회원 MEM_NO 추출** — PostgreSQL에서 144개 확보.
3. **쿼리 4종 실행** — 가격 요약 / 연도별 / 월별 상세 / 통합 거래처수. 모든 쿼리에 `GOODS_CD IN (:goods_cd_list)` 조건 필수.
4. **교차 검증** — 전체 기간 단일 집계와 월별 합산의 QTY, REVENUE, VENDOR 수가 일치하는지 확인.
5. **HTML 대시보드 생성** — Chart.js 기반 라인차트 3종 포함 자가완결형 HTML. 대상 폴더에 저장.
6. **Markdown 리포트 작성** — 숫자 해석 + OEM 인사이트 + 재현 SQL 포함.

---

## HTML 대시보드 구조 (표준 템플릿)

최종 HTML은 다음 섹션을 **반드시** 포함:

1. **KPI 카드 영역**
   - 2025년 합계 매출(억), 2026 YTD 매출(억), 수량, 가중 평균 매익률
2. **제품 기본정보 + 가격표** (1번 쿼리 결과)
3. **연도별 실적 비교 테이블** (2025 vs 2026, 비율 포함)
4. **월별 라인차트 3종**
   - (a) 출고수량  (b) 매출액  (c) 거래처수
5. **월별 테이블 3종** — 차트 아래에 상세 숫자 표시
6. **OEM 인사이트 요약** — 매입가 최저 후보, 매익률 최고 후보, 시장 지배 상품, 판매 부진 상품, 타겟 가격 시뮬레이션

### 디자인 원칙
- 상품별 고유 색상 배정 (파/빨/주황/초록/보라 계열)
- 음수 값(환불)은 빨간색 + `.neg` 클래스
- 0 값은 회색 `-` 표시
- Chart.js v4 CDN 사용: `https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js`
- 폰트: `"Noto Sans KR", "Malgun Gothic"`

---

## OEM 판단 체크리스트

리포트 마지막에 반드시 체크해야 할 항목:

| 판단 기준 | 체크 포인트 |
|---|---|
| 카테고리 동질성 | 5개 상품이 동일 성분·용량인가? 대체 가능성이 있는가? |
| 시장 규모 | 연간 총 수량/매출 규모가 OEM MOQ(일반 15,000~20,000개) 충족 가능한가? |
| 매익률 개선 여지 | 현 최고 매익률 제품의 매입가 수준을 OEM으로 달성 시 기존 1위 상품의 매익률을 얼마나 개선할 수 있는가? |
| 거래처 침투도 | 월간 거래처수가 우상향인가? 정체 또는 하락인가? |
| 경쟁 구도 | 1위 상품 점유율이 집중(>70%)인가 분산(<50%)인가? 분산일수록 OEM 진입 기회 큼 |
| 공급 안정성 | 매달 꾸준히 판매되는가? 특정 월에 몰리는 패턴인가? |

---

## 자주 하는 실수

| 실수 | 올바른 방법 |
|---|---|
| **GOODS_CD 없이 전체 상품 집계** | **반드시 사용자로부터 GOODS_CD 목록을 확정받은 뒤 실행. 임의 Top-N 선정 금지.** |
| **질문/가능성 타진에도 즉시 재추출** | **질문은 대화로만 응답. 명시적 재추출 트리거("재추출해줘", "다시 뽑아줘" 등)가 있을 때만 쿼리 실행.** |
| **당월(미마감) 데이터 포함 집계** | **종료일은 `TO_CHAR(TRUNC(SYSDATE,'MM') - 1, 'YYYYMMDD')` 로 전월 말일까지. 사용자가 명시한 경우만 예외.** |
| **거래처수를 단순 합산 (월별/연도별/전체 합계)** | **모든 집계에서 `COUNT(DISTINCT VENDER_CODE)` 로 고유값만 표시. 합계 행도 별도 쿼리로 고유값 계산. "-" 처리 금지.** |
| 후보 탐색 시 조건 없이 전체 스캔 | 상품명 키워드, BRAND_CD, GOODS_GROUP_NM 중 최소 1개 조건으로 좁히기 |
| PD_TEST_FL을 'Y'(대문자)로만 검색 | `UPPER(PD_TEST_FL) = 'Y'` |
| PAY_AMOUNT_VAT_INC 사용 | VAT 미포함 `PAY_AMOUNT` 기본값 |
| GOODS_PRICE만으로 평균 판매가 계산 | 가중 평균 `SUM(PAY_AMOUNT)/SUM(GOODS_CNT)` 권장 |
| GOODS_PRICE / ERP_COST_PRICE를 총액처럼 취급 | `*_PRICE`는 단가성, `*_AMOUNT`만 총액 |
| FORMULATION_TYPE을 맹신 | ERP 분류 오류 가능 (예: 리도카인 크림이 '내복제'로 분류된 케이스 존재) |

---

## 예시 대화 흐름

```
사용자: "리도카인 크림 5종 OEM 검토해줘. 00383, 00963, 03355, 04215, 06119"

Claude:
1. 대상 상품 확인 ✓
2. 기간 확인 → "기본값(2025-01~현재 YTD, 월별 2025-01~직전월)으로 진행하시겠어요?"
3. 테스트 회원 MEM_NO 조회
4. 쿼리 4종 실행 + 검증
5. HTML 대시보드 + Markdown 리포트 생성
6. 결과 공유 (computer:// 링크)
```

---

## 참고

- 상위 스킬: `plandocs-data-analyst` (영업·KPI·회원 기반 분석의 기본 스킬)
- 본 스킬은 `plandocs-data-analyst`의 쿼리 규칙을 준수하면서 OEM 상품 선정 시나리오에 특화된 워크플로우와 대시보드 템플릿을 추가로 제공합니다.
- 참고 산출물 예시: `oem_lidocaine_cream_analysis.html`, `OEM_analysis_report.md` (리도카인 500g 5종 분석, 2026-04-23 작성)
