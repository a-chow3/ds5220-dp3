# Bitcoin Price Tracker
**Author:** Adam Chow

## Project Overview
This project implements a cloud-native data pipeline that tracks Bitcoin (BTC) prices in real-time. It utilizes a serverless architecture to fetch, store, and serve cryptocurrency data via a REST API, integrated with a course-wide Discord bot for monitoring.

---

## 1. Data Collection / Ingestion Pipeline
The ingestion service is responsible for the automated retrieval and storage of price data:
*   **Source:** Fetches real-time BTC/USD exchange rates from the **CoinGecko API**.
*   **Automation:** Orchestrated via **AWS Lambda** using a scheduled trigger that runs at a rate of `1 hour`.
*   **Persistence:** All retrieved data points (symbol, price, and unix timestamp) are stored in an **Amazon DynamoDB** NoSQL table named `CryptoData`.
*   **Resiliency:** The pipeline includes error-handling logic and fallback mechanisms to ensure database consistency during network or API timeouts.

## 2. Lambda / API Gateway Integration
The integration API provides a public interface for interacting with the collected data:
*   **Framework:** Built using **AWS Chalice** for serverless deployment.
*   **Base URL:** `[https://zq0v5cidx7.execute-api.us-east-1.amazonaws.com/api/](https://zq0v5cidx7.execute-api.us-east-1.amazonaws.com/api/)`
*   **Endpoints:**
    *   `/current`: Queries DynamoDB for the most recent record and returns the current price and timestamp.
    *   `/trend`: Analyzes historical data points to identify price movement patterns.
    *   `/plot`: Interface for visual data representation using historical price trends.

## 3. Discord Integration
The project is officially registered with the **#dp3** integration bot:
*   **Project ID:** `btc-tracker-adam`
*   **Owner:** `a-chow3`
*   **Status:** Fully functional and responsive to slash commands like `/project project_id: btc-tracker-adam`.

---

## Deliverables Summary
According to the DP3 rubric, this repository contains:
1.  **Data Ingestion Pipeline:** Located in `app.py` under the `@app.schedule` decorator.
2.  **Functional API:** Documented above and verified via the `crypto-tracker-dev` Lambda function.
3.  **Registration Proof:** Cloudbot confirmation is visible in the course Discord channel.
