# 🚀 온라인 리테일 고객 행동 분석 기반 마케팅 페르소나 및 전략적 인사이트 도출  

## Table Of Contents
> [**Track 1:** [Python] RFM 기반 고객 세분화를 통한 마케팅 페르소나 및 타겟 마케팅 전략 도출](#track-1-python-rfm-기반-고객-세분화를-통한-마케팅-페르소나-및-타겟-마케팅-전략-도출)  
> [**Track 2:** [SQL] 코호트 기반 재구매 리텐션 및 고객당 누적 매출 분석을 통한 수익성 강화 전략 도출](#track-2-sql-코호트-기반-재구매-리텐션-및-고객당-누적-매출-분석을-통한-수익성-강화-전략-도출)  

## Dataset Overview
**Source:** [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)  
**Period:** 2010-12-01 ~ 2011-12-09  
**Scale:** 541,909 Records | 4,372 Customers  
**Key Columns:** <details> <Summary> 컬럼 정보 보기 (Click to expand) </Summary>
|Columns|Description|
|:--|:--|
|**InvoiceNo**|거래 고유 번호|
|**CustomerID**|고객 ID|
|**Quantity**|구매 수량|
|**UnitPrice**|상품 단가 (GBP)|
|**Description**|상품 설명|
|**InvoiceDate**|거래 일시|
</details>

## **Track 1:** [Python] RFM 기반 고객 세분화를 통한 마케팅 페르소나 및 타겟 마케팅 전략 도출 
### Executive Summary
|Category|Details|
|:--|:--|
|**Role**|End-to-End Data Analysis (문제정의 $\rightarrow$ 분석 $\rightarrow$ 타겟 마케팅 전략 제안)|
|**Tech**|Python, Pandas, Numpy, Scikit-learn (K-Means), Seaborn, Matplotlib, WordCloud|
|**Business Impact**|매스 마케팅의 한계 극복을 위한 5개 페르소나 정의 및 군집별 타겟 마케팅 전략 제안|

본 프로젝트는 온라인 소매업체의 1년간 거래 기록을 대상으로 하며, 소수의 고가치 고객이 매출의 대부분을 차지하는 매출 편중 구조에서 일률적인 매스 마케팅의 한계를 넘어 ROI 최적화를 위한 전략적 근거를 확보하기 위해 수행되었습니다. 정량 및 정성 분석을 통해 고객의 구매 행동을 5개의 핵심 페르소나로 정의 하고, 각 군집의 특성을 반영한 타켓 마케팅 전략을 제안 합니다.

### 1. 🎯 Business Problem & Hypothesis  
**[Problem Definition]**  
상위 20%의 고객이 전체 매출의 약 74%를 견인하는 파레토 구조에서, 고객별 가치 기여도와 행동 특성에 따른 차별화된 전략 수립을 통해 마케팅 ROI 최적화 필요성 존재
  
<p align="center">
  <img src="./images/01_pareto_chart.png" width="80%" alt="Pareto Chart">
</p>    

**[Hypothesis]**  
"고객의 최근성(Recency), 빈도(Frequency), 매출액(Monetary)의 정량 특성을 기반으로 고객을 세분화 하고 구매 패턴(Lift Score)을 식별하여, 군집별 페르소나를 도출함으로써 타겟 마케팅의 전략적 근거를 확보할 수 있을 것이다"   

### 2. 🛠 Tech Stack & Environment
 - Language: Python 3.13.7

 - Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, SciPy, WordCloud

 - Environment: Conda Virtual Environment (프로젝트 실행에 필요한 라이브러리는 'requirements.txt'에 명시되어 있습니다.)  
 ```bash
 # 가상환경 생성 및 활성화
 python -m venv venv
 venv\Scripts\activate   # Mac/Linux: source venv/bin/activate

 # 필수 라이브러리 설치
 pip install -r requirements.txt
 ```
   

### 3. 🏗 Analytical Pipeline 
분석의 신뢰도와 재현성 확보를 위해 전 과정을 모듈화된 파이프라인으로 구축 하였습니다. 

#### Step 1: Data Integrity & Cleaning (Data Yield: 72.86%)  
 - **Noise Removal:** 비정상 거래(단가 0 이하), 비판매 상품코드(POST, BANK CHARGE 등), 고객 식별자 누락데이터 및 중복 거래 기록을 필터링하여 데이터의 '수율(Yield)' 관리.  
 - **Outlier Handling:** 통계적 왜곡을 방지하기 위해 극단적 이상치(Quantity 10,000개 이상) 제거.  
#### Step 2: EDA  
 - **Pareto Analysis:** 고객별 매출 편중 구조(80/20 구조)를 식별하여 고객 세분화 및 타겟 마케팅 타당성 검증.
 - **Time-series Trend:** 월별/요일별/시간대별 매출 추이 분석을 통해 시즌/시간대별 마케팅 운영 리소스 최적화 근거 확보.
 - **Product Analysis:** 매출 및 수량 기준 Top20 상품의 기여도를 분석하여, 고객별 구매 맥락 식별 및 타겟 마케팅 타당성 검증.  
#### Step 3: RFM Feature Engineering
 - **Monetary:** 취소거래를 반영한 순매출(Net Revenue) 산출. 
 - **Frequency:** 구매이력(Quantity > 0) 기준의 고유 주문 횟수. 
 - **Recency:** 구매이력(Quantity > 0) 기준 및 분석 기준일로부터의 경과일수.
#### Step 4: Segmentation(K-Means Clustering)
 - **Log Transform:** RFM 지표 데이터의 왜도 완화를 위해 Log Transform 적용. 
 - **Optimization:** Elbow Method와 Silhouette Score를 상호 검증하여 군집 수 후보군($K=4$, $K=5$) 도출.
 - **Validation:** Snake Plot을 통해 군집 간 RFM 특성의 변별력과 마케팅 전략적 가치를 검증하여 최적 군집 수($K=5$) 선정. 
<p align="center">  
  <img src="./images/02_elbow_silhouette_chart.png" width="80%" alt="Inertia / Silhouette Score">   
</p>

<p align="center">
  <img src="./images/03_snake_plot.png" width="80%" alt="Snake plot">  
</p>  

#### Step 5: Segment Profiling  
 - RFM 기반의 군집별 정량적 특성 식별.
 - Lift-Score 기반의 군집별 시그니처 아이템 식별.  
 

### 4. 💡 Key Insights and Conclusion: Persona Definition & Strategic Report
분석 결과를 기반으로 **'잠재 성장군(C-4)'** 과 **'핵심 우량군(C-1)'** 을 포함하여 **5개의 핵심 페르소나를 정의**하였으며, **Lift Score(전체 평균 대비 특정 군집의 구매 경향)** 기반의 **WordCloud** 를 활용하여여 각 군집이 '무엇(What)'을 '왜(Why)' 구매하는지 구매 행동 패턴을 구체화했습니다. 이를 바탕으로 **정량적 지표(RFM)** 와 **정성적 특성(Lift)** 을 결합한 맞춤형 타겟 마케팅 전략을 제안 합니다.  
|Cluster|Share|Segment|Persona|RFM Summary|Key Strategy|
|:--|:--|:--|:--|:--|:--|
|C-1|7.3%|High Value & Activity|"개성과 심미적 가치에 소비하는 핵심 VIP"|R:최고, F:최고, M:최고|프리미엄 큐레이션 및 전용 혜택을 통한 고가치 고객의 Lock-in 및 이탈 방지|
|C-0|22.2%|Loyalists & Steady|"생활 밀착형 실용성을 추구하는 꾸준한 고객"|R:높음, F:높음, M:높음|교차 판매(Cross-selling) 및 연관 카테고리 확장 유도를 통해 LTV 확대|
|C-4|23.8%|Potential|"고풍적 공간연출에 관심있는 성장 가능 고객"|R:낮음, F:보통, M:보통|취향 중심의 공간 연출 테마 큐레이션을 통해 재활성화 유도 및 고객 가치 증대|
|C-3|19.1%|Recency|시즌 소품을 최근 구매한 단발성 구매 고객|R:보통, F:낮음, M:낮음|Frequency와 Monetary가 낮으나 상대적으로 최근 구매 이력이 존재 하므로, 시즌/이벤트 상품 및 연관 상품 제안을 통해 재구매 유도|
|C-2|27.6%|Low Value & Activity|매출 기여도 낮은 일회성/저활성 고객|R:최저, F:최저, M:최저|저활성 군집이나 고객 비중이 높으므로, 저비용 자동화 채널 중심으로 접점 유지 및 반응 고객 선별을 통해 마케팅 효율 최적화|

<p align="center">
  <img src="./images/04_rfm_radar_chart.png" width="80%" alt="Radar Chart">
</p>  

<p align="center">
  <img src="./images/05_wordcloud_chart.png" width=80% height=650 alt="WordCloud">
</p>  

[[**🔝 Back to Table Of Contents**]](#table-of-contents)  
  
## **Track 2:** [SQL] 코호트 기반 재구매 리텐션 및 고객당 누적 매출 분석을 통한 수익성 강화 전략 도출  
### Executive Summary
|Category|Details|
|:--|:--|
|**Role**|End-to-End Data Analysis (문제정의 $\rightarrow$ 지표 설계 및 분석 $\rightarrow$ 수익성 강화 전략 도출)|
|**Tech**|SQL, DuckDB, Python(Pandas, Numpy, Seaborn, Matplotlib)|
|**Business Impact**|재구매 패턴 및 매출 기여 구조를 분석하여, 고가치 코호트를 식별하고 수익성 강화 전략 도출|

본 분석은 2010/12/1부터 2011/12/9까지의 online retail 거래 데이터를 기반으로 고객의 **재구매 유지율(Retention)** 과 **수익 기여도(LTV Proxy)** 를 분석하여 수익성 강화 전략을 도출하기 위해 수행 되었습니다. **SQL(DuckDB)** 을 활용하여 거래 데이터로 부터 코호트별 지표 산출 및 시각화를 통해 골든 코호트 및 리텐션 급락 구간을 식별하고, 마케팅 자원 배분 최적화 및 수익성 강화를 위한 전략을 제안합니다.  

### 1. 🎯 Business Problem & Hypothesis  
**[Problem Definition]**  
코호트별 고객의 재구매 전환 패턴과 매출 기여 구조를 분석하여, 수익성 강화를 위해 마케팅 자원 재배분 및 전략적 액션아이템 근거 확보 필요성 존재.   

**[Hypothesis]** 
"코호트별 첫 구매 이후 재구매 활동 패턴 및 고객당 누적 매출 기여 구조를 분석하여 코호트의 특성을 식별 하고 대응되는 수익성 강화 전략의 근거를 확보할 수 있을 것이다."  

### 2. 🛠 Tech Stack & Environment
 - Language: SQL | Python 3.13.7

 - Libraries: DuckDB, Pandas, NumPy, Matplotlib, Seaborn

 - Environment: Conda Virtual Environment (프로젝트 실행에 필요한 라이브러리는 'requirements.txt'에 명시되어 있습니다.)  
 ```bash
 # 가상환경 생성 및 활성화
 python -m venv venv
 venv\Scripts\activate   # Mac/Linux: source venv/bin/activate

 # 필수 라이브러리 설치
 pip install -r requirements.txt
 ```
   
### 3. 📊 Metric Definition and Refinement 
|Metrics|Description|
|:--|:--|
|**Cohort Size (N)**|해당 월(T0)에 첫 구매를 발생 시킨 고객 수| 
|**Cohort Month (T0)**|고객별 최초 구매 기준 월|
|**Purchase Retention Rate (%)**|특정 코호트의 최초 구매 월(T0) 대비, 특정 경과월(T+n)에도 구매 활동을 유지하고 있는 고객의 비율. <br> $$Purchase\ Retention\ Rate\ (T_n)= \frac {Active\ Buyers\ at\ T_n}{Cohort\ Size\ (T_0)} \times 100$$|
|**Total Revenue**|특정 코호트의 경과월별 발생 총 매출액|
|**Cumulative Revenue Per User**|첫 구매후 n개월까지의 인당 누적 매출 기여도(LTV Proxy) <br> $$CRPU\ (T_n) = \frac{\sum_{i=0}^{n}(Revenue\ at\ T_i)}{Cohort\ Size\ (T_0)}$$|
|**Active Buyers (AU)**|특정 월에 1회 이상 결제 이력이 있는 고유 고객 수|

### 3. 🏗 Analytical Process 
#### Step 1: Data Cleaning & Base Table Creation  
 - **Noise Removal:** 비정상 거래(단가 및 수량 0 이하), 취소거래, 비판매 상품코드(POST, BANK CHARGE 등), 고객 식별자 누락데이터 및 중복 거래 기록을 필터링하여 데이터 정제.  
 - **Outlier Handling:** 통계적 왜곡을 방지하기 위해 극단적 이상치(Quantity 10,000개 이상) 제거.  

#### Step 2: Metric Design and Data Mart Creation 
 - **Metric Design:** 정제된 Base Table을 기준으로 N, T0, Purchase Retention 등 지표 설계.
 - **Data Mart Creation:** 시각화 및 분석을 위해 재사용 가능한 완결된 형태의 Data Mart 생성.  

 ||CohortMonth|MonthDiff|N_size|AU|RetentionRate|TotalRevenue|CumRev_PerUser|ARPU|AOV|
 |:--|:--|:--|:--|:--|:--|:--|:--|:--|:--|
 |0|2010-12-01|0|884|884|1.0000|565199.56|639.37|639.37|405.45|
 |...|...|...|...|...|...|...|...|...|...|
 |90|2011-12-01|0|41|41|1.0000|26658.46|650.21|650.21|619.96|

  
#### Step 3: Data Visualization and Analysis 
 - **Retention Heatmap:** 코호트별 경과월에 따른 구매 활동 유지율과 활성 고객수를 Heatmap으로 시각화.  
 <p align="center">  
  <img src="./sql_outputs/images/01_cohort_retention_anlaysis.png" width="80%" alt="Inertia / Silhouette Score">   
</p>  

 - **Cumulative Revenue per User Growth Curve (LTV Proxy)  :** 시간 흐름에 따른 규모 상위 5개 코호트의 누적 매출 트렌드 시각화.  

 <p align="center">  
  <img src="./sql_outputs/images/02_cum_ltv_growth.png" width="80%" alt="Inertia / Silhouette Score">   
</p>

### 4. 💡 Key Insights & Strategic Action Item  

#### **4.1. Key Insights**  
**2010년 12월 유입된 초기 코호트(Golden Cohort)** 가 타 그룹 대비 압도적인 유지율과 수익성을 보였으나, 전반적으로 **첫 구매 후 1개월 차에 발생하는 70~80%의 높은 구매활동 감소 현상**이 비즈니스의 주요 해결 과제로 파악됨.  

**[골든 코호트(2010-12)의 압도적 성과]**  
 - **현상:** 2010-12 코호트는 가장 큰 규모(n=884)로 시작했으며, 11개월 차 리텐션이 **50.2%** 를 기록하며 시즌성 요인(블랙 프라이데이, 연말 성수기 등)으로 인해 유지 및 재활성화 현상을 보임.
 - **수익성:** 누적 매출 성장 곡선에서 2010-12 코호트의 인당 누적 매출은 타 코호트의 약 2~3배 수준인 5,000pt에 이름.
 - **시사점:** 해당 기간의 프로모션 전략과 연말 시즌 효과가 결합된 결과로 보이며, 고가치 고객 유치 전략의 벤치마킹 대상으로 적합함.  

**[신규 고객의 초기 리텐션 급락]**  
 - **현상:** 거의 모든 코호트에서 첫 구매(Month 0) 후 다음 달(Month 1)에 높은 구매 활동 감소 현상(평균 약 79.6%)을 보임.
 - **시사점:** 첫 구매 경험에서 재방문 유인이 부족하거나, 단발성 구매에 그치는 체리피커 비중이 높을 가능성이 큼.  

#### **4.2. Strategic Action Item**  

**[리텐션 방어 캠페인]** 
 - **Action:** 첫 구매 후 1개월 이내 재방문 유도를 위해 '재구매 감사 쿠폰' 및 '연관 상품 추천' 메시지 발송 자동화.
 - **Goal:** Month 1 리텐션을 현재의 25% 수준에서 35%까지 상향.  

**[우수 코호트 특징 분석]**
 - **Action:** 2010-12 코호트 고객들의 주요 구매 품목 및 상품 구매 성향을 분석하여, 이와 유사한 특성을 가진 타겟 세그먼트 발굴 및 마케팅 리소스 우선 배분.
 - **Goal:** 고가치 고객 유입 비중 증대를 통해 전체 LTV 상향 평준화.  

**[고가치 코호트 대상 VIP 프로그램 운영]**
 - **Action:** 누적 매출 성장 곡선에서 높은 수익성이 검증된 2010-12, 2011-01 코호트 고객군을 대상으로 '무료 배송'과 같은 전용 혜택 제공.
 - **Goal:** 핵심 고가치 고객의 이탈(Churn) 방지 및 수익성 유지.

[[**🔝 Back to Table Of Contents**]](#table-of-contents)  

---
**Author:** Moon Sungmin (Data Analyst | Application Engineer)  
**Contact:** [harold.nwrk@gmail.com](mailto:harold.nwrk@gmail.com)