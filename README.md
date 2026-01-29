# 📈 KOSPI Factor Analysis: Data Pipeline & Preprocessing

![Status](https://img.shields.io/badge/Status-Completed-success) ![Category](https://img.shields.io/badge/Category-Data%20Engineering-blue)

> **"KOSPI 전 종목의 시계열 데이터를 안정적으로 수집하고, 퀀트 분석에 최적화된 통계적 전처리 파이프라인을 구축한다."**

## 📅 Project Period: 2025.06 ~ 2025.07 (1개월)

본 프로젝트는 금융 AI 엔지니어로서 필요한 데이터 수집 및 정제 역량을 증명하기 위해 수행되었다. 단순히 API를 호출하는 수준을 넘어, 대규모 시계열 데이터의 효율적인 관리와 금융 지표 특성을 고려한 통계적 전처리 로직을 객체지향 방식으로 구현하였다.
---

## 🛠️ Tech Stacks

* **Language**: Python 3.10+ 
* **Libraries**: `pykrx`, `Pandas`, `Scikit-learn`, `NumPy` 
* **Data Format**: Apache Parquet 

---

## 🏗️ System Architecture: Incremental ETL

금융 시계열 데이터의 중복 수집을 방지하고 I/O 성능을 최적화하기 위해 다음과 같은 설계를 채택하였다.

* **Incremental Ingestion**: 기존 저장된 `.parquet` 파일의 최종 업데이트 일자를 확인하여, 누락된 기간의 데이터만 선별적으로 수집하는 로직을 구현하였다 (`loader.py`).
* **Storage Efficiency**: 대용량 데이터를 처리할 때의 메모리 효율성을 극대화하기 위해 CSV 대신 열 기반 저장 형식인 **Parquet**을 사용하였다.
* **Data Integrity**: `excluded_tickers.json` 명세를 통해 상장폐지나 데이터 결측이 심한 종목을 파이프라인 상에서 체계적으로 필터링하였다 (`cleaner.py`).

---

## 🧠 Preprocessing Strategy: Domain-Specific Scaling

금융 데이터는 일반적인 데이터와 달리 이상치(Outlier)가 많고 업종별 편차가 심하다는 특성이 있다. 이를 해결하기 위해 다음과 같은 전처리 전략을 수립하였다.

### 1. Robust Feature Scaling

* **배경**: PER, EPS 등은 극단적인 값을 가지는 기업 데이터가 포함될 경우 평균 기반의 스케일러(StandardScaler 등)로는 데이터의 변별력을 확보하기 어렵다.
* **해결**: 중앙값(Median)과 사분위수(IQR)를 사용하는 **RobustScaler**를 적용하여 이상치에 강건한 특징 추출을 도출하였다 (`scaling.py`).

### 2. Sector-wise Normalization (Sector Neutralization)

* **배경**: 업종별로 기초적인 펀더멘털 지표의 기준이 다르기 때문에 단순 전체 비교는 편향된 결과를 낳을 수 있다.
* **해결**: `groupby('업종명')` 로직을 통해 동일 업종 내에서의 상대적 순위와 가치를 정규화하여 분석의 유효성을 높였다.

---

## 📂 Project Structure

```plaintext
KOSPI-Factor-ETL/
├── data/               # 관리 대상 티커 명세 및 기초 데이터 가이드
├── notebooks/          # 데이터 수집 및 EDA 과정 기록 (Jupyter Notebook)
├── src/                # 모듈화된 핵심 엔진 코드
│   ├── loader.py       # 증분 로딩 기반 ETL 엔진
│   ├── cleaner.py      # 데이터 정제 및 예외 처리
│   ├── scaling.py      # 통계적 전처리 및 섹터 중립화 모듈
│   └── returns.py      # 수익률 및 파생 지표 계산 로직
└── README.md

```

---

## 💡 Insights & Future Work

* **인사이트**: 데이터 분석의 성패는 모델의 복잡도보다 **데이터 무결성과 도메인에 최적화된 정규화 전략**에 달려 있음을 체감하였다.
* **향후 과제**: 현재의 수동 실행 파이프라인을 **GitHub Actions나 Airflow**를 활용한 배치 자동화 시스템으로 업그레이드할 계획이다.

---

### 👨‍💻 작성자

* **이름**: 김동환 (KIM DONGHWAN) 
* **관심 분야**: Financial AI, Data Engineering, MLOps