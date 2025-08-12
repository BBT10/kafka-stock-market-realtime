# Real-Time Stock Market Data Analysis with Kafka (KRaft Mode) & AWS

This project showcases how **real-time stock market data** can be simulated, streamed, stored, and analyzed using **Kafka in KRaft mode** with AWS services.  

---

## 📌 Overview

The system simulates a **stock market API** by reading records from a CSV file containing sample stock market data.  

1. **Producer** sends records to a Kafka topic over an **SSH tunnel** to a Kafka broker running on an EC2 instance (in KRaft mode).  
2. **Consumer** reads records from Kafka and writes them to an **Amazon S3 bucket**, with each record stored as a separate JSON file.  
3. **AWS Glue Crawler** scans the S3 bucket and creates a corresponding **database table** in the AWS Glue Data Catalog.  
4. **Amazon Athena** queries the table, enabling real-time analytics on the streamed stock market data.  

---

## ⚙️ Architecture

**Data Flow:**
```
CSV File (Sample Stock Market Data)
           ↓
Kafka Producer (SSH tunnel to EC2 Kafka broker in KRaft mode)
           ↓
Kafka Topic (EC2 Instance)
           ↓
Kafka Consumer
           ↓
Amazon S3 (One JSON file per record)
           ↓
AWS Glue Crawler
           ↓
Glue Data Catalog Table
           ↓
Amazon Athena Queries
```

---

## 🛠 Components

- **Kafka in KRaft Mode** – Single-node Kafka broker running without Zookeeper, hosted on an EC2 instance.  
- **SSH Tunnel** – Secure channel from local machine to remote Kafka broker.  
- **Producer** – Simulates a real-time stock feed from CSV data.  
- **Consumer** – Writes received records to S3 as individual JSON files.  
- **Amazon S3** – Storage for raw JSON event files.  
- **AWS Glue** – Automatically catalogs S3 data into a queryable schema.  
- **Amazon Athena** – Runs SQL queries directly on S3 data.  

---

## 📊 Use Case

This setup demonstrates:  
- Streaming stock market data in **real time**.  
- Building an **event-driven pipeline** for financial analytics.  
- Leveraging **AWS serverless services** for query and analysis without managing databases.  
- Enabling **low-latency insights** for potential use cases like:  
  - Price change alerts  
  - Trend detection  
  - Backtesting trading strategies  

---

## 🔐 Security

- All Kafka communication between local and EC2 is done via **SSH tunneling** to prevent exposure of Kafka ports to the internet.  
- AWS credentials for S3 access are managed securely using **IAM roles** or `aws configure`.  

---

## 📈 Future Enhancements

- Add **real API data feed** instead of static CSV.  
- Integrate **real-time dashboards** using Amazon QuickSight or Grafana.  
- Implement **data partitioning** in S3 for better Athena query performance.  
- Add **Lambda functions** to trigger alerts or transformations when new data arrives.  

---

## 📜 License

MIT License  
