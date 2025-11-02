# 📈 Crypto Analytics Platform

> A production-ready cryptocurrency analytics platform featuring automated data pipelines, predictive modeling, and interactive dashboards - built with Airflow, dbt, Docker, and modern data engineering best practices.

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Docker](https://img.shields.io/badge/docker-required-blue.svg)](https://www.docker.com/)
[![Airflow 2.8+](https://img.shields.io/badge/airflow-2.8+-red.svg)](https://airflow.apache.org/)
[![dbt 1.7+](https://img.shields.io/badge/dbt-1.7+-orange.svg)](https://www.getdbt.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🚀 What's New?

This project has been transformed from exploratory Jupyter notebooks into a **scalable, production-grade data platform**:

✨ **Medallion Architecture** - Bronze, Silver, Gold data layers for clean separation of concerns
🔄 **Automated Pipelines** - Airflow DAGs for scheduling, orchestration, and monitoring
🛠️ **Data Transformations** - dbt models for SQL-based analytics engineering
🐳 **Fully Dockerized** - One-command deployment with Docker Compose
📊 **Interactive Dashboards** - Real-time visualizations with Streamlit/Plotly
🤖 **ML Predictions** - LSTM models for cryptocurrency price forecasting
📈 **Portfolio Optimization** - Automated Sharpe ratio calculations and rebalancing

---

## 📋 Table of Contents

- [Features](#-features)
- [Architecture Overview](#-architecture-overview)
- [Quick Start](#-quick-start)
- [Technology Stack](#-technology-stack)
- [Data Pipeline](#-data-pipeline)
- [Dashboard Features](#-dashboard-features)
- [Development Guide](#-development-guide)
- [Project Structure](#-project-structure)
- [Configuration](#-configuration)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

### 📊 **Financial Analytics**
- **Technical Indicators**: SMA, EMA, Bollinger Bands, RSI, MACD
- **Portfolio Metrics**: Sharpe Ratio, Volatility, Cumulative Returns
- **Correlation Analysis**: Multi-asset correlation matrices
- **Risk Assessment**: Value at Risk (VaR), Maximum Drawdown

### 🤖 **Machine Learning**
- **Price Prediction**: LSTM models for 7-day forecasting
- **Trend Classification**: XGBoost for bull/bear market detection
- **Anomaly Detection**: Identify unusual price movements
- **Portfolio Optimization**: Monte Carlo simulations for optimal asset allocation

### 🔄 **Data Engineering**
- **Real-time Ingestion**: 15-minute refresh from Yahoo Finance & CoinGecko APIs
- **Data Quality**: Automated validation and testing with dbt
- **Scalable Storage**: Parquet files + PostgreSQL/DuckDB warehouse
- **Incremental Processing**: Efficient updates for large datasets

### 📈 **Visualization & Reporting**
- **Interactive Dashboards**: Real-time price charts and analytics
- **Portfolio Tracker**: Monitor holdings and performance
- **Prediction Viewer**: Visualize ML forecasts with confidence intervals
- **Custom Reports**: Scheduled email reports with insights

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA SOURCES                             │
│         Yahoo Finance • CoinGecko • Binance API             │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              ORCHESTRATION (Apache Airflow)                 │
│  crypto_ingestion → crypto_transformation → analytics       │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│            MEDALLION ARCHITECTURE                           │
│  🥉 Bronze → 🥈 Silver → 🥇 Gold                           │
│  (Raw)      (Cleaned)   (Analytics-Ready)                   │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           TRANSFORMATION (dbt) + ML (MLflow)                │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│          VISUALIZATION (Streamlit / Superset)               │
└─────────────────────────────────────────────────────────────┘
```

**📖 For detailed architecture documentation, see [ARCHITECTURE.md](ARCHITECTURE.md)**

---

## ⚡ Quick Start

### Prerequisites
- Docker & Docker Compose (v2.0+)
- Git
- 8GB+ RAM recommended
- (Optional) Python 3.11+ for local development

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/Financial-Data.git
cd Financial-Data
```

### 2️⃣ Configure Environment
```bash
# Copy example environment file
cp .env.example .env

# Edit with your API keys (optional for enhanced features)
nano .env
```

### 3️⃣ Launch Platform
```bash
# Start all services
docker-compose up -d

# Wait for services to be healthy (2-3 minutes)
docker-compose ps
```

### 4️⃣ Access Services

| Service | URL | Default Credentials |
|---------|-----|---------------------|
| **Airflow UI** | http://localhost:8080 | admin / admin |
| **Streamlit Dashboard** | http://localhost:8501 | - |
| **JupyterLab** | http://localhost:8888 | Token in logs |
| **PostgreSQL** | localhost:5432 | postgres / postgres |

### 5️⃣ Trigger First Pipeline
```bash
# Trigger crypto data ingestion DAG
docker-compose exec airflow-webserver airflow dags trigger crypto_data_ingestion

# Monitor in Airflow UI
# Navigate to: http://localhost:8080/dags/crypto_data_ingestion/graph
```

---

## 🛠️ Technology Stack

### **Infrastructure**
| Layer | Technology | Purpose |
|-------|-----------|---------|
| Containerization | Docker, Docker Compose | Service orchestration |
| Orchestration | Apache Airflow 2.8+ | Workflow scheduling |
| Data Warehouse | PostgreSQL 15 | Structured storage |
| File Storage | Parquet (local/S3) | Raw data lake |

### **Data Engineering**
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Ingestion | Python (yfinance, requests) | API data fetching |
| Transformation | dbt-core 1.7+ | SQL-based analytics |
| Quality | dbt tests, Great Expectations | Data validation |
| Processing | pandas, polars | DataFrame operations |

### **Machine Learning**
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Frameworks | TensorFlow, PyTorch | Deep learning models |
| Classical ML | scikit-learn, XGBoost | Traditional algorithms |
| Experiment Tracking | MLflow | Model versioning |
| Serving | FastAPI | Model API endpoints |

### **Visualization**
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Dashboards | Streamlit | Interactive web apps |
| Charts | Plotly, Altair | Dynamic visualizations |
| BI Platform | Apache Superset (optional) | Enterprise reporting |
| Notebooks | JupyterLab | Exploration & analysis |

---

## 🔄 Data Pipeline

### 🥉 **Bronze Layer** (Raw Data)
```
Frequency: Every 15 minutes
DAG: crypto_data_ingestion

Tasks:
  1. Fetch OHLCV data from Yahoo Finance
  2. Fetch metadata from CoinGecko
  3. Validate API responses
  4. Write Parquet files to /data/bronze/
```

**Supported Cryptocurrencies:**
- Bitcoin (BTC)
- Ethereum (ETH)
- Litecoin (LTC)
- Ripple (XRP)
- Binance Coin (BNB)
- Cardano (ADA)
- Dogecoin (DOGE)
- Dash (DASH)

### 🥈 **Silver Layer** (Cleaned)
```
Frequency: Every 30 minutes
DAG: crypto_transformation

Tasks:
  1. Run dbt staging models
  2. Deduplicate records
  3. Standardize schemas
  4. Run data quality tests
  5. Load to PostgreSQL
```

**dbt Models:**
- `stg_crypto_prices` - Cleaned OHLCV data
- `stg_crypto_metadata` - Market information

### 🥇 **Gold Layer** (Analytics)
```
Frequency: Daily at 2:00 AM UTC
DAG: crypto_analytics

Tasks:
  1. Calculate technical indicators
  2. Compute portfolio metrics
  3. Generate correlation matrices
  4. Create ML features
```

**dbt Marts:**
- `crypto_metrics_daily` - Daily aggregated metrics
- `portfolio_performance` - Portfolio tracking
- `ml_features` - Model input data

---

## 📊 Dashboard Features

### **Main Dashboard** (`/`)
- 📈 Real-time price charts for all tracked cryptos
- 📊 Volume analysis and market trends
- 🔥 Top gainers/losers of the day
- 📰 Latest market news integration

### **Portfolio Optimizer** (`/portfolio`)
- 🎯 Input desired risk tolerance
- 🔢 Monte Carlo simulation (10,000+ scenarios)
- 📈 Optimal asset allocation recommendations
- 📊 Efficient frontier visualization
- 💰 Expected returns vs. risk metrics

### **Technical Analysis** (`/analysis`)
- 📉 Bollinger Bands with buy/sell signals
- 📊 Moving averages (SMA, EMA)
- 📈 RSI, MACD, Stochastic indicators
- 🔍 Candlestick pattern detection

### **Price Predictions** (`/predictions`)
- 🤖 7-day LSTM forecasts
- 📊 Confidence intervals
- 📈 Model performance metrics (RMSE, MAE)
- 🔄 Historical prediction accuracy

### **Correlation Explorer** (`/correlation`)
- 🌈 Interactive correlation heatmaps
- 📊 Time-series comparison charts
- 🔗 Pair-wise scatter plots
- 📉 Rolling correlation analysis

---

## 👨‍💻 Development Guide

### Local Development (Without Docker)

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Run tests
pytest tests/ --cov=src

# Start Jupyter for notebook development
jupyter lab notebooks/
```

### Running dbt Locally

```bash
# Navigate to dbt project
cd dbt

# Install dependencies
dbt deps

# Test connection
dbt debug

# Run models
dbt run

# Run tests
dbt test

# Generate documentation
dbt docs generate
dbt docs serve
```

### Adding New Cryptocurrencies

1. Edit `config/crypto_symbols.yaml`:
```yaml
cryptocurrencies:
  - symbol: SOL-USD
    name: Solana
    exchange: yahoo_finance
    enabled: true
```

2. Trigger ingestion DAG:
```bash
airflow dags trigger crypto_data_ingestion
```

3. New data will automatically flow through the pipeline!

### Creating Custom DAGs

```python
# airflow/dags/my_custom_dag.py
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def my_task():
    # Your logic here
    pass

with DAG(
    'my_custom_dag',
    start_date=datetime(2024, 1, 1),
    schedule_interval='@daily'
) as dag:
    task = PythonOperator(
        task_id='my_task',
        python_callable=my_task
    )
```

---

## 📁 Project Structure

```
Financial-Data/
├── airflow/                    # Airflow configuration
│   ├── dags/                   # DAG definitions
│   │   ├── crypto_data_ingestion.py
│   │   ├── crypto_transformation.py
│   │   └── crypto_analytics.py
│   ├── plugins/                # Custom operators
│   └── config/
│
├── dbt/                        # dbt project
│   ├── models/
│   │   ├── staging/           # Silver layer
│   │   ├── intermediate/      # Computed metrics
│   │   └── marts/             # Gold layer
│   ├── macros/                # Reusable SQL functions
│   └── tests/                 # Data quality tests
│
├── src/                        # Python source code
│   ├── ingestion/             # Data fetching clients
│   ├── transformations/       # Business logic
│   ├── ml/                    # ML models
│   └── utils/                 # Shared utilities
│
├── dashboards/                 # Streamlit apps
│   ├── streamlit_app.py       # Main dashboard
│   └── components/            # UI components
│
├── notebooks/                  # Jupyter notebooks
│   ├── exploration/           # Original analysis
│   └── ml_experiments/        # Model prototyping
│
├── docker/                     # Dockerfiles
│   ├── airflow/
│   ├── dbt/
│   └── streamlit/
│
├── data/                       # Data storage (gitignored)
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── tests/                      # Python tests
│   ├── unit/
│   └── integration/
│
├── config/                     # Configuration files
│   ├── crypto_symbols.yaml
│   └── data_sources.yaml
│
├── docker-compose.yml         # Service orchestration
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── ARCHITECTURE.md            # Detailed architecture docs
└── .env.example              # Environment template
```

---

## ⚙️ Configuration

### Environment Variables (`.env`)

```bash
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=crypto_analytics

# Airflow
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CORE__SQL_ALCHEMY_CONN=postgresql+psycopg2://postgres:postgres@postgres/airflow
AIRFLOW_UID=50000

# API Keys (Optional - for enhanced features)
COINGECKO_API_KEY=your_api_key_here
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here

# ML Configuration
MLFLOW_TRACKING_URI=http://mlflow:5000
MODEL_REGISTRY_PATH=/data/models

# Dashboard
STREAMLIT_SERVER_PORT=8501
DASHBOARD_REFRESH_INTERVAL=300  # seconds
```

### Data Sources (`config/data_sources.yaml`)

```yaml
yahoo_finance:
  enabled: true
  rate_limit: 2000  # requests/hour
  retry_attempts: 3

coingecko:
  enabled: true
  api_url: https://api.coingecko.com/api/v3
  rate_limit: 50  # requests/minute

binance:
  enabled: false  # Requires API key
  api_url: https://api.binance.com
```

---

## 🧪 Testing

### Run All Tests
```bash
# Unit tests
pytest tests/unit -v

# Integration tests (requires Docker services)
pytest tests/integration -v

# dbt tests
cd dbt && dbt test

# Coverage report
pytest --cov=src --cov-report=html
```

### Test Data Quality
```bash
# Run dbt data quality tests
dbt test --select tag:quality

# Run specific test
dbt test --select stg_crypto_prices
```

---

## 🚀 Deployment

### Production Deployment

1. **Set Production Environment Variables**
```bash
# .env.prod
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CELERY__BROKER_URL=redis://redis:6379/0
POSTGRES_PASSWORD=strong_production_password
```

2. **Use Production Docker Compose**
```bash
docker-compose -f docker-compose.prod.yml up -d
```

3. **Set Up Monitoring**
```bash
# Add Prometheus & Grafana
docker-compose -f docker-compose.monitoring.yml up -d
```

4. **Configure Backups**
```bash
# PostgreSQL automated backups
docker-compose exec postgres pg_dump -U postgres crypto_analytics > backup_$(date +%Y%m%d).sql
```

### Cloud Deployment Options

- **AWS**: Deploy on ECS with RDS (PostgreSQL) + S3 (data lake)
- **GCP**: Cloud Composer (Airflow) + BigQuery + GCS
- **Azure**: Azure Data Factory + Synapse Analytics
- **Kubernetes**: Helm charts in `/k8s` directory

---

## 🔍 Troubleshooting

### Common Issues

**Issue**: Airflow DAGs not appearing
```bash
# Check scheduler logs
docker-compose logs airflow-scheduler

# Refresh DAGs
docker-compose exec airflow-webserver airflow dags list-import-errors
```

**Issue**: Database connection errors
```bash
# Check PostgreSQL status
docker-compose exec postgres pg_isready

# Restart database
docker-compose restart postgres
```

**Issue**: Out of memory errors
```bash
# Increase Docker memory allocation (Docker Desktop > Settings)
# Or limit Airflow worker parallelism
# In airflow.cfg: parallelism = 4
```

**Issue**: dbt models failing
```bash
# Debug specific model
dbt run --select stg_crypto_prices --debug

# Check compiled SQL
cat dbt/target/compiled/crypto_analytics/models/staging/stg_crypto_prices.sql
```

### Logs & Monitoring

```bash
# View all service logs
docker-compose logs -f

# Specific service
docker-compose logs -f airflow-scheduler

# Airflow task logs
# Available in UI: http://localhost:8080 > DAGs > [dag_name] > Logs
```

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests (`pytest`)
5. Commit with conventional commits (`git commit -m 'feat: add amazing feature'`)
6. Push to branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Data Sources**: Yahoo Finance, CoinGecko
- **Frameworks**: Apache Airflow, dbt, Streamlit
- **Community**: Thank you to all contributors!

---

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/Financial-Data/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/Financial-Data/discussions)
- **Documentation**: [Full Docs](https://docs.yourproject.com)

---

**⭐ If you find this project useful, please consider giving it a star!**

**Built with ❤️ by the Crypto Analytics Team**
