# 🚀 온라인 리테일 고객 행동 분석 기반 마케팅 페르소나 및 전략적 인사이트 도출  


## Executive Summary
|Category|Details|
|:--|:--|
|**Role**|End-to-End Data Analysis (문제정의 $\rightarrow$ 분석 $\rightarrow$ 타겟 마케팅 전략 제안)|
|**Dataset**|[UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (온라인 소매업체 트랜잭션 54만건, 거래기간: 2010/12/1 ~ 2011/12/9)|
|**Tech**|'Python', 'Pandas', 'Numpy', 'Scikit-learn (K-Means)', 'Seaborn', 'Matplotlib', 'WordCloud'|
|**Business Impact**|매스 마케팅의 한계 극복을 위한 5개 페르소나 정의 및 군집별 타겟 마케팅 전략 제안|


본 프로젝트는 온라인 소매업체의 1년간 거래 기록을 대상으로 하며, 소수의 고가치 고객이 매출의 대부분을 차지하는 매출 편중 구조에서 일률적인 매스 마케팅의 한계를 넘어 ROI 최적화를 위한 전략적 근거를 확보하기 위해 수행되었습니다. 정량 및 정성 분석을 통해 고객의 구매 행동을 5개의 핵심 페르소나로 정의 하고, 각 군집의 특성을 반영한 타켓 마케팅 전략을 제안 합니다.
## 1. 🎯 Business Problem & Hypothesis  
**[Problem Definition]**  
상위 20%의 고객이 전체 매출의 약 74%를 견인하는 파레토 구조에서, 고객별 가치 기여도와 행동 특성에 따른 차별화된 전략 수립을 통해 마케팅 ROI 최적화 필요성 존재
  
<p align="center">
  <img src="./images/01_pareto_chart.png" width="80%" alt="Pareto Chart">
</p>    

**[Hypothesis]**  
"고객의 최근성(Recency), 빈도(Frequency), 매출액(Monetary)의 정량 특성을 기반으로 고객을 세분화 하고 구매 패턴(Lift Score)을 식별하여, 군집별 페르소나를 도출함으로써 타겟 마케팅의 전략적 근거를 확보할 수 있을 것이다"   

## 2. 🛠 Tech Stack & Environment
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
   

## 3. 🏗 Analytical Pipeline 
분석의 신뢰뢰도와 재현성 확보를 위해 전 과정을 모듈화된 파이프라인으로 구축 하였습니다. 

### Step 1: Data Integrity & Cleaning (Data Yield: 72.86%)  
 - **Noise Removal:** 비정상 거래(단가 0 이하), 비판매용 코드(POST, BANK CHARGE), 고객 식별자 누락데이터 및 중복 거래 기록을 필터링하여 데이터의 '수율(Yield)' 관리.  
 - **Outlier Handling:** 통계적 왜곡을 방지하기 위해 극단적 이상치(Quantity 10,000개 이상) 제거.  
### Step 2: EDA  
 - **Pareto Analysis:** 고객별 매출 편중 구조(80/20 구조)를 식별하여 고객 세분화 및 타겟 마케팅 타당성 검증.
 - **Time-series Trend:** 월별/요일일/시간대별 매출 추이 분석을 통해 시즌/시간대별 마케팅 운영 리소스 최적화 근거 확보.
 - **Product Analysis:** 매출 및 수량 기준 Top20 상품의 기여도를 분석하여, 고객별 구매 맥락 식별 및 타겟 마케팅 타당성 검증.  
### Step 3: RFM Feature Engineering
 - **Monetary:** 취소거래를 반영한 순매출(Net Revenue) 산출. 
 - **Frequency:** 구매이력(Quantity > 0) 기준의 고유 주문 횟수. 
 - **Recency:** 구매이력(Quantity > 0) 기준 및 분석 기준일로부터의 경과일수.
### Step 4: Segmentation(K-Means Clustering)
 - **Log Transform:** RFM 지표 데이터의 왜도 완화를 위해 Log Transform 적용. 
 - **Optimization:** Elbow Method와 Silhouette Score를 상호 검증하여 군집 수 후보군($K=4$, $K=5$) 도출.
 - **Validation:** Snake Plot을 통해 군집 간 RFM 특성의 변별력과 마케팅 전략적 가치를 검증하여 최적 군집 수($K=5$) 선정. 
<p align="center">  
  <img src="./images/02_elbow_silhouette_chart.png" width="80%" alt="Inertia / Silhouette Score">   
</p>

<p align="center">
  <img src="./images/03_snake_plot.png" width="80%" alt="Snake plot">  
</p>  

### Step 5: Segment Profiling  
 - RFM 기반의 군집별 정량적 특성 식별.
 - Lift-Score 기반의 군집별 시그니처 아이템 식별.  
 

## 4. 💡 Key Insights: Persona Definition & Strategic Report
분석 결과를 기반으로 **'잠재 성장군(C-4)'** 과 **'핵심 우량군(C-1)'** 을 포함하여 **5개의 핵심 페르소나를 정의**하였으며, **Lift Score(전체 평균 대비 특정 군집의 구매 경향)** 기반의 **WordCloud** 를 활용하여여 각 군집이 '무엇(What)'을 '왜(Why)' 구매하는지 구매 행동 패턴을 구체화했습니다. 이를 바탕으로 **정량적 지표(RFM)**와 **정성적 특성(Lift)**을 결합한 맞춤형 타겟 마케팅 전략을 제안 합니다.  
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

---
**Author:** Moon Sungmin (Data Analyst | Application Engineer)  
**Contact:** [harold.nwrk@gmail.com](mailto:harold.nwrk@gmail.com)
