# 🚧 End-to-End Data Engineering Pipeline - Premier League Analytics

> **⚠️ PROJECT IN PROGRESS** - This project is currently under active development

[![Status](https://img.shields.io/badge/Status-In%20Development-yellow)](https://github.com)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED.svg)](https://www.docker.com/)

## 📋 Project Overview

An automated data platform designed for comprehensive Premier League performance analytics, integrating both historical and real-time data through a modern Lakehouse architecture.

### 🎯 Objectives

- Build an end-to-end data pipeline from web scraping to interactive dashboards
- Implement a scalable Medallion Architecture (Bronze/Silver/Gold layers)
- Automate ETL processes with daily data refreshes
- Provide real-time insights through Power BI and custom web interfaces

## 🏗️ Architecture

```
┌─────────────────┐
│  Data Sources   │
│  - CSV Files    │
│  - Custom API   │
└────────┬────────┘
         │
    ┌────▼─────────────────┐
    │   Bronze Layer       │
    │   (Raw Data)         │
    └────┬─────────────────┘
         │
    ┌────▼─────────────────┐
    │   Silver Layer       │
    │   (Cleaned &         │
    │    Deduped)          │
    └────┬─────────────────┘
         │
    ┌────▼─────────────────┐
    │   Gold Layer         │
    │   (Star Schema)      │
    └────┬─────────────────┘
         │
    ┌────▼─────────────────┐
    │  Consumption Layer   │
    │  - Power BI          │
    │  - Web Dashboard     │
    └──────────────────────┘
```

## 🛠️ Technologies

- **Data Processing**: Databricks, PySpark, SQL
- **Scraping & API**: Python (Selenium, Requests, BeautifulSoup)
- **Containerization**: Docker
- **Infrastructure**: DigitalOcean VM
- **Visualization**: Power BI, Custom Web Interface
- **Orchestration**: Databricks Jobs
- **Version Control**: Git

## 📂 Project Structure

```
premier-league-analytics/
├── scrapers/             # Custom Python scraper for Premier League data
├── data/                 # [TODO] Raw and processed data storage
├── databricks/           # [TODO] PySpark notebooks and ETL scripts
├── docker/               # [TODO] Dockerfiles and configurations
├── api/                  # [TODO] REST API for real-time data
├── dashboards/           # [TODO] Power BI and web dashboard files
└── docs/                 # [TODO] Documentation and architecture diagrams
```

## ✅ Current Implementation Status

### ✔️ Completed
- [x] Project initialization and Git setup

### 🚧 In Progress
- [ ] Web scraping infrastructure (Python/Selenium/Requests)
- [ ] Team IDs extraction
- [ ] Squad data collection
- [ ] Player profiles scraping
- [ ] CSV data export functionality
- [ ] Docker containerization of scraping API
- [ ] DigitalOcean VM deployment
- [ ] Databricks workspace setup
- [ ] Bronze layer implementation
- [ ] Silver layer transformations (cleaning, deduplication)
- [ ] Gold layer dimensional modeling (Star Schema)
- [ ] Automated ETL jobs configuration
- [ ] Power BI dashboard development
- [ ] Web interface creation

## 📊 Data Pipeline Layers

### Bronze Layer (Raw)
- Ingestion of historical CSV files
- Real-time API data capture
- No transformations, preserving original format

### Silver Layer (Refined)
- Data cleaning and validation
- Deduplication logic
- Schema standardization
- PySpark transformations

### Gold Layer (Analytics-Ready)
- Dimensional modeling (Star Schema)
- Aggregated metrics and KPIs
- Optimized for reporting queries
- Daily automated refreshes

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.8+
Docker
Git
Databricks Account
Power BI Desktop
```

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd premier-league-analytics

# Install Python dependencies (once available)
pip install -r requirements.txt
```

## 📈 Roadmap

### Phase 1: Data Collection 📅
- [ ] Build web scrapers
- [ ] Extract team and player data
- [ ] Deploy API to DigitalOcean

### Phase 2: Data Processing 📅
- [ ] Set up Databricks environment
- [ ] Implement Bronze layer ingestion
- [ ] Build Silver layer transformations
- [ ] Design Gold layer schema

### Phase 3: Automation 📅
- [ ] Configure Databricks Jobs
- [ ] Schedule daily data refreshes
- [ ] Set up monitoring and alerts

### Phase 4: Visualization 📅
- [ ] Create Power BI reports
- [ ] Build interactive web dashboard
- [ ] Deploy user interface

## 🎯 Key Features (Planned)

- **Automated Scraping API**: Containerized Python application deployed on DigitalOcean VM simulating real-time data source
- **Hybrid Ingestion**: Combined ingestion of historical CSV files and live API streams
- **Lakehouse Architecture**: Three-layer medallion architecture for optimal data processing
- **Dimensional Modeling**: Star schema implementation for efficient analytics
- **Daily Automation**: Databricks Jobs ensuring daily data refresh and pipeline reliability
- **Dual Visualization**: Power BI dashboards and custom web interface for data consumption

## 🤝 Contributing

This is a personal project currently under development. Feel free to open issues or suggest improvements!

## 📝 Notes

- Data will be sourced from publicly available Premier League information
- The pipeline is designed to handle both batch (historical) and streaming (real-time) data
- Focus on scalability, maintainability, and best practices

## 📧 Contact

For questions or collaboration opportunities, please reach out via GitHub.

---

**Last Updated**: February 2026  
**Status**: Active Development 🚧
