# Purchasing Power Index (PPI) Algorithm

We calculate the **PPI Score** based on the "Local Survival Basket" and "Exchange Rate Trend".
The baseline score is **100** (Break-even).

## 1. Input Variables
* **Daily Budget (KRW):** `Total Budget / Duration`
* **LSB (Local Survival Basket):** Minimum daily cost in local currency.
  > Formula: `(3 * BigMac) + (2 * Americano) + (avg_hotel_krw)`
* **R (Rate Index):** Financial discount factor based on trends.
  > Formula: `(CurrentRate - MovingAvg) / MovingAvg`
  * *If R < 0, the currency is cheaper than usual (Good).*
  * *If R > 0, the currency is expensive (Bad).*

## 2. Final Formula
We convert the local survival cost back to KRW, applying the discount factor $R$, and compare it to your budget.

> **Score = ( Daily Budget / Adjusted Survival Cost )**

Where:
> **Adjusted Survival Cost (KRW) = LSB * (1 - R) * CurrentRate**

## 3. Interpretation (Baseline: 100)
* **Score > 1:** ✅ **Enough.** Your budget exceeds the survival cost.
    * *Example: 1.5 = You have 1.5 the money needed for a comfortable life.*
* **Score = 1:** ⚠️ **Fair.** You have exactly enough to survive.
* **Score < 1:** ❌ **Poor.** You cannot afford the basic survival basket.
    * *Example: 0.8 = You are 20% short of the required budget.*