
# 🚀 ETL Pipeline + FastAPI Analytics API

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-API-green)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange)
![ETL](https://img.shields.io/badge/Data-ETL-purple)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A lightweight **Data Engineering demo project** that shows how raw transactional data flows through an **ETL pipeline** and is exposed via a **FastAPI analytics API**.

This project simulates a **mini data platform architecture** where retail transaction data is cleaned, structured, stored in a database, and accessed through APIs for analytics and reporting.

---

# 🏗 Architecture

```
Raw CSV Dataset
       │
       ▼
ETL Pipeline (Python + Pandas)
       │
       ▼
MySQL Database
       │
       ▼
FastAPI Analytics API
       │
       ▼
Customer & Product Insights
```

---

# ✨ Features

### 📦 ETL Data Pipeline
- Extracts transaction data from CSV
- Cleans missing values and duplicates
- Applies transformation rules
- Loads structured data into MySQL

### 🗄 Data Modeling
- Customer purchase aggregation
- Product sales summaries
- Optimized relational schema

### ⚡ FastAPI Analytics API
- REST endpoints for analytics queries
- Interactive API documentation
- Input validation and error handling

---

# 🧰 Technology Stack

| Layer | Technology |
|------|-------------|
| Language | Python |
| Data Processing | Pandas |
| Database | MySQL |
| API Framework | FastAPI |
| Server | Uvicorn |
| Development | Jupyter Notebook |

---

# 📁 Project Structure

```
project/
│
├── code/
│   ├── etl_pipeline.ipynb
│   ├── main.py
│   └── dataset.csv
│
├── docs/
│   └── architecture.md
│
├── requirements.txt
└── README.md
```

---

# ⚙ Setup Instructions

## 1️⃣ Prerequisites

Make sure you have:

- Python **3.12+**
- MySQL Server
- MySQL Workbench
- Jupyter Notebook (optional)

---

## 2️⃣ Install Dependencies

```bash
pip install pandas mysql-connector-python fastapi uvicorn
```

---

# 🗄 MySQL Setup

Create database:

```sql
CREATE DATABASE retail_analytics;
USE retail_analytics;
```

The ETL pipeline automatically creates required tables.

---

# 🔄 Running the ETL Pipeline

ETL stages:

### Extract
Reads raw CSV retail dataset.

### Transform
- Removes duplicates
- Handles missing values
- Applies validation rules

### Load
Stores cleaned records in MySQL tables.

Run the ETL notebook or script before starting the API.

---

# 🚀 Running the FastAPI Server

Start the API server:

```
uvicorn main:app --reload
```

Server runs at:

```
http://127.0.0.1:8000
```

---

# 📘 API Documentation

Swagger UI

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

# 🔎 API Endpoints

## Customer Purchase Summary

```
GET /customer_summary
```

Optional query parameter

```
customer_id
```

Example

```
GET /customer_summary?customer_id=12345
```

Response

```json
{
  "CustomerID": 12345,
  "TotalSpent": 500.75,
  "TotalOrders": 15,
  "LastPurchaseDate": "2025-01-15"
}
```

---

## Product Sales Insights

```
GET /product_sales
```

Optional query parameter

```
product_code
```

Example

```
GET /product_sales?product_code=85123A
```

Response

```json
{
  "StockCode": "85123A",
  "TotalSold": 150,
  "TotalRevenue": 1200.50,
  "LastSaleDate": "2025-02-18"
}
```

---

# 📊 Example Queries

Retrieve all customers

```
GET /customer_summary
```

Retrieve a specific customer

```
GET /customer_summary?customer_id=12345
```

Retrieve all product sales

```
GET /product_sales
```

Retrieve a specific product

```
GET /product_sales?product_code=85123A
```

---

# 🧠 Data Engineering Concepts Demonstrated

- ETL pipeline architecture
- Data cleaning and transformation
- Relational data modeling
- API-based data access
- Analytics layer over structured data

---

# 🔮 Future Improvements

- Add visualization dashboard (React / Streamlit)
- Add Redis caching layer
- Real-time streaming ingestion
- Docker containerization
- Cloud deployment

---


