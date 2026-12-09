# PySpark Learning Journey

A structured repository of hands-on examples, notebooks, and mini-projects designed to master distributed data processing with Apache Spark and Python (PySpark).

## 📋 Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Repository Structure](#repository-structure)
- [Learning Roadmap](#learning-roadmap)
- [Usage](#usage)
- [Resources](#resources)

## 🔍 Overview
This repository tracks my progress learning **PySpark** for big data engineering and analytics. It covers core Spark architecture, Resilient Distributed Datasets (RDDs), DataFrames, Spark SQL, performance optimization, and Structured Streaming.

## ⚙️ Prerequisites
Before running the scripts or notebooks, ensure you have the following installed:
- **Python** (3.8 or higher)
- **Java Development Kit (JDK)** (Java 8, 11, or 17 — required by Spark's JVM engine)
- **Jupyter Notebook** or **VS Code** (for running `.ipynb` files)

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd pyspark-learning
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # On macOS/Linux:
   source .venv/bin/activate
   # On Windows:
   .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install pyspark pandas jupyter
   ```

4. **Verify your installation:**
   Run a quick command to confirm Spark starts without Java/environment errors:
   ```bash
   python -c "from pyspark.sql import SparkSession; spark = SparkSession.builder.appName('test').getOrCreate(); print(spark.version); spark.stop()"
   ```

## 📁 Repository Structure
```text
pyspark-learning/
├── 01_basics/               # SparkSession setup, RDD fundamentals
├── 02_dataframes/           # Reading CSV/JSON/Parquet, schema enforcement, filtering
├── 03_transformations/      # Joins, GroupBy, Aggregations, Window functions, UDFs
├── 04_spark_sql/            # Temp views, running SQL queries on DataFrames
├── 05_optimization/         # Partitioning, caching, broadcast joins, Catalyst optimizer
├── 06_streaming/            # Structured Streaming basics
├── data/                    # Sample datasets (CSV, JSON, Parquet)
├── projects/                # End-to-end ETL pipeline mini-projects
└── README.md
```

## 🗺️ Learning Roadmap
- [x] **Environment Setup & Architecture:** Understanding Driver, Executors, and Cluster Managers.
- [x] **DataFrame Basics:** Creating DataFrames, inferring vs. defining `StructType` schemas.
- [ ] **Data Manipulation:** Handling nulls, string/date operations, and complex types (Arrays, Maps).
- [ ] **Advanced Analytics:** Window functions (`row_number`, `rank`, `lead`/`lag`) and User-Defined Functions (UDFs).
- [ ] **Performance Tuning:** Understanding `repartition()` vs. `coalesce()`, broadcast variables, and avoiding shuffles.
- [ ] **Structured Streaming:** Processing real-time data streams and watermarking.

## 💻 Usage
To run a standalone Python script:
```bash
python 01_basics/hello_spark.py
```

To explore interactive notebooks:
```bash
jupyter notebook
```

## 📚 Resources
- [Apache Spark Official Documentation](https://apache.org)
- [PySpark SQL Module Reference](https://apache.org)
- *Learning Spark, 2nd Edition* by Jules S. Damji et al.
