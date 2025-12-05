### 📄 Page 4: Algorithm Logic
(제목: `Algorithm Logic`)

```markdown
# 🧮 Purchasing Power Index (PPI) Algorithm

We calculate the **PPI Score** based on the "Local Survival Basket" and "Exchange Rate Trend".
The baseline score is **100** (Break-even).

## 1. Input Variables
* **Daily Budget (KRW):** `Total Budget / Duration`
* **LSB (Local Survival Basket):** Minimum daily cost in local currency.
  > Formula: `(3 * BigMac) + (2 * Latte) + (Rent_Monthly / 30)`
* **R (Rate Index):** Financial discount factor based on trends.
  > Formula: `(MovingAvg - CurrentRate) / MovingAvg`
  * *If R > 0, the currency is cheaper than usual (Good).*
  * *If R < 0, the currency is expensive (Bad).*

## 2. Final Formula
We convert the local survival cost back to KRW, applying the discount factor $R$, and compare it to your budget.

> **Score = ( Daily Budget / Adjusted Survival Cost ) * 100**

Where:
> **Adjusted Survival Cost (KRW) = LSB * (1 - R) * CurrentRate**

## 3. Interpretation (Baseline: 100)
* **Score > 100:** ✅ **Rich.** Your budget exceeds the survival cost.
    * *Example: 150 = You have 1.5x the money needed for a comfortable life.*
* **Score = 100:** ⚠️ **Fair.** You have exactly enough to survive.
* **Score < 100:** ❌ **Poor.** You cannot afford the basic survival basket.
    * *Example: 80 = You are 20% short of the required budget.*