# Periodically Scrap Data - High-Level Design (HLD)

## Overview
This document outlines the **high-level design** for periodically scraping data from **Jaivik Bharat (FSSAI), APEDA, and PGS-India** and storing it in **AWS DynamoDB** in a **cost-effective manner**.

## Architecture Diagram
```
+----------------------------+
| AWS EventBridge Scheduler |
+----------------------------+
            |
            v
+----------------------------+
| AWS Lambda (Scraper)      |
| - Scrapes Websites        |
| - Extracts & Cleans Data  |
+----------------------------+
            |
            v
+----------------------------+
| AWS S3 (Raw Storage)      |
+----------------------------+
            |
            v
+----------------------------+
| AWS Lambda (Data Loader)  |
+----------------------------+
            |
            v
+----------------------------+
| AWS DynamoDB (Final DB)   |
+----------------------------+
```

## Cost Optimization Strategies
### **1. Use AWS Lambda Instead of AWS Glue**
- **Glue is expensive** for small-scale data scraping. Instead, we use **AWS Lambda** for **scraping & processing**.
- AWS Lambda offers **5GB free tier & pay-per-use pricing**, making it more **cost-effective**.

### **2. Reduce AWS DynamoDB Costs**
- **Use on-demand mode** for low-frequency updates instead of provisioned capacity.
- **TTL (Time-to-Live) indexing** to auto-delete old/unnecessary records.
- **Optimize indexes** for frequent queries (brand, product, certification ID).

### **3. Store Raw Data in S3 Instead of DynamoDB**
- S3 **storage costs are lower** than DynamoDB for historical data.
- Data is **compressed & archived** to reduce storage expenses.

### **4. Scheduled Execution to Avoid Unnecessary Runs**
- **AWS EventBridge** triggers Lambda **weekly** instead of daily to reduce invocation costs.
- **Conditional Execution**: Lambda checks if new data is available before running full scraping logic.

## Components & Responsibilities
### **1. AWS EventBridge Scheduler**
- Triggers **AWS Lambda Scraper** on a weekly schedule.

### **2. AWS Lambda (Scraper)**
- Scrapes certification data from **Jaivik Bharat, APEDA, and PGS-India**.
- Extracts relevant details (brand, product, certification ID, agency, expiration date).
- Saves raw data in **AWS S3**.

### **3. AWS S3 (Raw Storage Layer)**
- Stores raw scraped data as **compressed JSON/CSV** to minimize costs.

### **4. AWS Lambda (Data Processing & Loading)**
- Picks up new data from **AWS S3**.
- Deduplicates & transforms data before inserting into **DynamoDB**.
- Cleans old data to optimize storage.

### **5. AWS DynamoDB (Final Storage for API)**
- Stores **certified brands & product details**.
- Optimized for **fast lookups by brand, category, location, or certification ID**.

## Data Flow
1. **AWS EventBridge** triggers the **AWS Lambda Scraper** weekly.
2. **AWS Lambda** scrapes, cleans, and saves data in **AWS S3**.
3. **AWS Lambda Data Loader** picks up S3 data, transforms it, and loads it into **DynamoDB**.
4. **API queries DynamoDB** for real-time certification verification.

## Error Handling & Monitoring
- **CloudWatch Logs**: Logs scraping job success/failure.
- **Duplicate Handling**: AWS Lambda prevents duplicate inserts in DynamoDB.
- **Alerts**: AWS SNS notifications for job failures.

## Next Steps
- Implement **AWS Lambda for scraping** instead of AWS Glue.
- Define **DynamoDB schema with optimized indexes**.
- Set up **API integrations** for querying stored data.

This design ensures **cost-effective scalability, automation, and reliability** for organic certification data scraping.

# Serving API request