# 🏗️ Modern Crypto Analytics Platform - Architecture Design

## 🎯 Project Goal
Transform a notebook-based cryptocurrency analysis project into a **production-grade, scalable data platform** that:
- Ingests real-time crypto price data
- Processes data through medallion architecture layers
- Generates predictive models for price forecasting
- Provides interactive dashboards for insights
- Runs automated workflows on schedule

---

## 🏛️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA INGESTION LAYER                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │ Yahoo Finance│    │ CoinGecko API│    │ Binance API  │     │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘     │
└─────────┼────────────────────┼────────────────────┼─────────────┘
          │                    │                    │
          └────────────────────┼────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                   ORCHESTRATION LAYER                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Apache Airflow (Scheduler)                  │  │
│  │  • DAG: crypto_data_pipeline                            │  │
│  │  • DAG: technical_indicators                            │  │
│  │  • DAG: portfolio_optimization                          │  │
│  │  • DAG: price_prediction_ml                             │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│              MEDALLION ARCHITECTURE (Storage)                   │
│                                                                 │
│  🥉 BRONZE LAYER (Raw Data)                                    │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ • Raw OHLCV data from APIs                             │   │
│  │ • Parquet files partitioned by date                    │   │
│  │ • No transformations, audit trails                     │   │
│  │ Location: /data/bronze/{source}/{date}/               │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  🥈 SILVER LAYER (Cleansed & Validated)                       │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ • Cleaned, deduplicated data                           │   │
│  │ • Data quality checks applied                          │   │
│  │ • Standardized schemas                                 │   │
│  │ • DuckDB/PostgreSQL tables                             │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                 │
│  🥇 GOLD LAYER (Business Logic & Analytics)                   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ • Technical indicators (SMA, EMA, Bollinger Bands)     │   │
│  │ • Portfolio metrics (Sharpe Ratio, Volatility)         │   │
│  │ • Correlation matrices                                 │   │
│  │ • ML features for predictions                          │   │
│  │ • Aggregated fact tables                               │   │
│  └────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                  TRANSFORMATION LAYER (dbt)                     │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ dbt Models Structure:                                  │   │
│  │                                                        │   │
│  │ • staging/                                             │   │
│  │   ├── stg_crypto_prices.sql                           │   │
│  │   └── stg_crypto_metadata.sql                         │   │
│  │                                                        │   │
│  │ • intermediate/                                        │   │
│  │   ├── int_daily_returns.sql                           │   │
│  │   ├── int_technical_indicators.sql                    │   │
│  │   └── int_correlation_matrix.sql                      │   │
│  │                                                        │   │
│  │ • marts/                                               │   │
│  │   ├── portfolio_performance.sql                       │   │
│  │   ├── crypto_metrics_daily.sql                        │   │
│  │   └── ml_features.sql                                 │   │
│  └────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                      ML & PREDICTION LAYER                      │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ • LSTM models for price prediction                     │   │
│  │ • XGBoost for trend classification                     │   │
│  │ • Portfolio optimization algorithms                    │   │
│  │ • MLflow for experiment tracking                       │   │
│  └────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                    BI & VISUALIZATION LAYER                     │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Option 1: Plotly Dash (Lightweight, Python-native)    │   │
│  │ Option 2: Streamlit (Rapid prototyping)               │   │
│  │ Option 3: Apache Superset (Full-featured BI)          │   │
│  │ Option 4: Metabase (User-friendly, no-code)           │   │
│  └────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🐳 Docker Architecture

### Service Containers

```yaml
services:
  postgres:         # Data warehouse & Airflow metadata
  airflow-webserver # Airflow UI (port 8080)
  airflow-scheduler # Task orchestrator
  airflow-worker    # Task executor
  dbt-runner        # dbt transformation service
  redis             # Celery message broker
  visualization     # BI dashboard (port 8050)
  jupyter           # Development notebooks (port 8888)
```

### Network Architecture
```
┌──────────────────────────────────────────────────┐
│           Docker Network: crypto_net             │
│                                                  │
│  ┌──────────┐    ┌───────────┐    ┌──────────┐ │
│  │ Airflow  │◄──►│ PostgreSQL│◄──►│   dbt    │ │
│  └────┬─────┘    └─────▲─────┘    └────▲─────┘ │
│       │                │               │        │
│       └────────────────┼───────────────┘        │
│                        │                        │
│                  ┌─────┴──────┐                 │
│                  │ Dash/Superset│                │
│                  └────────────┘                 │
└──────────────────────────────────────────────────┘
```

---

## 📊 Data Flow Pipeline

### 1. **Bronze Layer: Ingestion** (Airflow DAG)
```python
# DAG: crypto_data_ingestion
Tasks:
├── fetch_yahoo_finance_data     # BTC, ETH, LTC, XRP, etc.
├── fetch_coingecko_metadata     # Market cap, volume, rank
├── validate_api_responses       # Check data quality
└── write_to_bronze_layer        # Save as Parquet (partitioned)
```

**Schedule:** Every 15 minutes
**Output:** `/data/bronze/yahoo/{ticker}/{date}/data.parquet`

---

### 2. **Silver Layer: Cleansing** (dbt + Airflow)
```python
# DAG: crypto_data_transformation
Tasks:
├── run_dbt_staging_models       # Clean & deduplicate
├── run_data_quality_tests       # dbt tests
└── load_to_silver_tables        # Write to PostgreSQL/DuckDB
```

**dbt Model Example:**
```sql
-- models/staging/stg_crypto_prices.sql
WITH source AS (
    SELECT * FROM {{ source('bronze', 'raw_prices') }}
),

cleaned AS (
    SELECT
        ticker,
        timestamp,
        CAST(open AS DECIMAL(18,8)) AS open_price,
        CAST(high AS DECIMAL(18,8)) AS high_price,
        CAST(low AS DECIMAL(18,8)) AS low_price,
        CAST(close AS DECIMAL(18,8)) AS close_price,
        CAST(volume AS BIGINT) AS volume,
        loaded_at
    FROM source
    WHERE close IS NOT NULL
      AND volume > 0
)

SELECT * FROM cleaned
```

**Schedule:** Every 30 minutes
**Tests:** Not null, unique, accepted values

---

### 3. **Gold Layer: Analytics** (dbt)
```python
# DAG: crypto_analytics
Tasks:
├── calculate_technical_indicators  # SMA, EMA, Bollinger Bands
├── compute_portfolio_metrics       # Sharpe, Volatility, Returns
├── generate_correlation_matrix     # Cross-asset correlations
└── create_ml_features             # For prediction models
```

**dbt Model Example:**
```sql
-- models/marts/crypto_metrics_daily.sql
WITH prices AS (
    SELECT * FROM {{ ref('stg_crypto_prices') }}
),

daily_metrics AS (
    SELECT
        ticker,
        DATE(timestamp) AS date,
        LAST_VALUE(close_price) AS close_price,

        -- Returns
        (close_price / LAG(close_price) OVER w - 1) * 100 AS daily_return,

        -- Moving Averages
        AVG(close_price) OVER (
            PARTITION BY ticker ORDER BY timestamp
            ROWS BETWEEN 19 PRECEDING AND CURRENT ROW
        ) AS sma_20,

        -- Volatility (20-day rolling std)
        STDDEV(daily_return) OVER (
            PARTITION BY ticker ORDER BY timestamp
            ROWS BETWEEN 19 PRECEDING AND CURRENT ROW
        ) AS volatility_20d

    FROM prices
    WINDOW w AS (PARTITION BY ticker ORDER BY timestamp)
)

SELECT * FROM daily_metrics
```

**Schedule:** Daily at 2 AM UTC

---

### 4. **ML Prediction Pipeline** (Airflow + MLflow)
```python
# DAG: price_prediction_ml
Tasks:
├── load_training_data           # From gold layer
├── train_lstm_model             # 7-day price prediction
├── evaluate_model_performance   # RMSE, MAE metrics
├── log_to_mlflow               # Experiment tracking
├── deploy_best_model           # If performance threshold met
└── generate_predictions         # Next 7 days forecast
```

**Schedule:** Daily at 3 AM UTC
**Output:** Predictions table in gold layer

---

## 🎨 BI Layer Options Comparison

| Feature | **Plotly Dash** | **Streamlit** | **Apache Superset** | **Metabase** |
|---------|----------------|---------------|---------------------|--------------|
| **Setup Complexity** | Medium | Low | High | Low |
| **Customization** | High | Medium | Medium | Low |
| **Python Native** | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| **Real-time Updates** | ✅ Yes | ✅ Yes | ⚠️ Limited | ⚠️ Limited |
| **SQL Required** | ❌ No | ❌ No | ✅ Yes | ✅ Yes |
| **User Management** | Manual | Manual | ✅ Built-in | ✅ Built-in |
| **Best For** | Interactive apps | Quick prototypes | Enterprise BI | Business users |
| **Docker Image Size** | ~1GB | ~800MB | ~2GB | ~500MB |

### 💡 **Recommendation: Hybrid Approach**

```
┌─────────────────────────────────────────┐
│        Development & Analysis           │
│        → Plotly + Jupyter               │
│        (For data scientists)            │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│     User-Facing Dashboards              │
│     → Streamlit or Apache Superset      │
│     (For stakeholders/traders)          │
└─────────────────────────────────────────┘
```

**Why?**
- **Plotly** retains your current notebook visualization code
- **Streamlit** adds quick interactive dashboards (minimal code)
- **Superset** provides enterprise features as you scale

---

## 📁 Proposed Directory Structure

```
Financial-Data/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI/CD
│
├── airflow/
│   ├── dags/
│   │   ├── crypto_data_ingestion.py
│   │   ├── crypto_transformation.py
│   │   ├── crypto_analytics.py
│   │   └── price_prediction_ml.py
│   ├── plugins/
│   │   └── operators/
│   │       └── crypto_operators.py
│   └── config/
│       └── airflow.cfg
│
├── dbt/
│   ├── dbt_project.yml
│   ├── profiles.yml
│   ├── models/
│   │   ├── staging/
│   │   │   ├── stg_crypto_prices.sql
│   │   │   └── schema.yml
│   │   ├── intermediate/
│   │   │   ├── int_daily_returns.sql
│   │   │   ├── int_technical_indicators.sql
│   │   │   └── int_correlation_matrix.sql
│   │   └── marts/
│   │       ├── portfolio_performance.sql
│   │       ├── crypto_metrics_daily.sql
│   │       └── ml_features.sql
│   ├── macros/
│   │   └── calculate_sharpe_ratio.sql
│   └── tests/
│       └── assert_positive_volume.sql
│
├── docker/
│   ├── airflow/
│   │   └── Dockerfile
│   ├── dbt/
│   │   └── Dockerfile
│   ├── jupyter/
│   │   └── Dockerfile
│   └── streamlit/
│       └── Dockerfile
│
├── src/
│   ├── ingestion/
│   │   ├── __init__.py
│   │   ├── yahoo_finance_client.py
│   │   └── coingecko_client.py
│   ├── transformations/
│   │   ├── __init__.py
│   │   ├── technical_indicators.py
│   │   └── portfolio_metrics.py
│   ├── ml/
│   │   ├── __init__.py
│   │   ├── lstm_model.py
│   │   └── train.py
│   └── utils/
│       ├── __init__.py
│       └── data_quality.py
│
├── dashboards/
│   ├── streamlit_app.py
│   └── components/
│       ├── crypto_overview.py
│       ├── portfolio_optimizer.py
│       └── price_predictions.py
│
├── notebooks/
│   ├── exploration/
│   │   ├── Bitcoin_Analysis00.ipynb
│   │   ├── CryptoCorrelation.ipynb
│   │   └── crypto_sharpe_ratio.ipynb
│   └── ml_experiments/
│       └── price_prediction_prototype.ipynb
│
├── data/
│   ├── bronze/          # Raw data (git ignored)
│   ├── silver/          # Cleaned data (git ignored)
│   └── gold/            # Analytics-ready (git ignored)
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
│
├── config/
│   ├── crypto_symbols.yaml
│   └── data_sources.yaml
│
├── docker-compose.yml
├── requirements.txt
├── pyproject.toml
├── README.md
├── ARCHITECTURE.md
└── .env.example
```

---

## 🔧 Technology Stack

### **Core Infrastructure**
- **Containerization:** Docker, Docker Compose
- **Orchestration:** Apache Airflow 2.8+
- **Transformation:** dbt-core 1.7+
- **Data Warehouse:** PostgreSQL 15 or DuckDB

### **Data Engineering**
- **Storage:** Parquet files (Bronze), PostgreSQL/DuckDB (Silver/Gold)
- **Processing:** pandas, polars (for large datasets)
- **Quality:** Great Expectations (optional)

### **ML & Analytics**
- **Libraries:** scikit-learn, TensorFlow/PyTorch, scipy
- **Experiment Tracking:** MLflow
- **Feature Store:** Feast (optional for advanced use)

### **Visualization**
- **Development:** Plotly, matplotlib, seaborn
- **Dashboards:** Streamlit or Apache Superset
- **Notebooks:** JupyterLab

### **Development**
- **Testing:** pytest, pytest-cov
- **Linting:** ruff, black
- **CI/CD:** GitHub Actions

---

## 🚀 Implementation Phases

### **Phase 1: Foundation** (Week 1-2)
- [ ] Set up Docker Compose infrastructure
- [ ] Configure Airflow with basic DAG
- [ ] Create Bronze layer ingestion pipeline
- [ ] Set up PostgreSQL/DuckDB warehouse

### **Phase 2: Transformation** (Week 3-4)
- [ ] Initialize dbt project
- [ ] Build staging models (Silver layer)
- [ ] Implement technical indicator calculations (Gold layer)
- [ ] Add data quality tests

### **Phase 3: Analytics** (Week 5-6)
- [ ] Migrate notebook logic to dbt marts
- [ ] Build portfolio optimization pipeline
- [ ] Create correlation analysis models
- [ ] Implement Sharpe ratio calculations

### **Phase 4: ML & Prediction** (Week 7-8)
- [ ] Build feature engineering pipeline
- [ ] Train LSTM price prediction model
- [ ] Set up MLflow tracking
- [ ] Create prediction serving API

### **Phase 5: Visualization** (Week 9-10)
- [ ] Build Streamlit dashboard
- [ ] Integrate real-time data updates
- [ ] Add portfolio optimizer UI
- [ ] Deploy to production

---

## 🎯 Key Success Metrics

1. **Data Freshness:** < 15 min latency for price updates
2. **Pipeline Reliability:** > 99% success rate for DAG runs
3. **Prediction Accuracy:** RMSE < 5% for 7-day forecasts
4. **Dashboard Performance:** < 2s load time
5. **Test Coverage:** > 80% code coverage

---

## 🔒 Security & Best Practices

- **API Keys:** Store in `.env` file (never commit)
- **Secrets Management:** Use Airflow Connections/Variables
- **Data Privacy:** No PII stored (public crypto data only)
- **Backup:** Daily PostgreSQL backups to S3/local
- **Monitoring:** Prometheus + Grafana for observability

---

## 📚 Learning Resources

- [Medallion Architecture](https://www.databricks.com/glossary/medallion-architecture)
- [dbt Best Practices](https://docs.getdbt.com/guides/best-practices)
- [Airflow Documentation](https://airflow.apache.org/docs/)
- [Streamlit Gallery](https://streamlit.io/gallery)

---

**Questions or Feedback?** Open an issue or discussion on GitHub!
