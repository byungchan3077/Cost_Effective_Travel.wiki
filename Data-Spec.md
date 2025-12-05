# 🤝 Data Input/Output Specification

To ensure smooth integration between modules, please adhere to the following data formats.

## 1. Exchange Rate API (`src/api/currency_api.py`)
Returns a **Dictionary** mapping Country Codes to Exchange Rates (KRW).

```python
{
    "USD": 1430.50,
    "JPY": 9.05,   # Normalized: Price per 1 JPY (not 100)
    "VND": 0.055,  # Normalized: Price per 1 VND
    "EUR": 1520.00
}

{
    "USD": 5.69,   # Price of a Big Mac in USD
    "JPY": 450.0,  # Price in JPY
    "VND": 74000.0 # Price in VND
}

---

### 📄 Page 4: Algorithm Logic
**Title:** `Algorithm Logic`

```markdown
# 🧮 Travel Efficiency Score Formula

Our algorithm identifies destinations where your budget yields the highest purchasing power.

## 1. Daily Budget Calculation
First, we determine how much you can spend per day.
> `Daily Budget (KRW) = Total Budget / Travel Duration`

## 2. Purchasing Power Score
We calculate how many "Reference Units" (e.g., Big Macs) you can afford per day in the local economy.
> `Score = (Daily Budget / Exchange Rate) / Local Price`

* **Example:**
    * Budget: 100,000 KRW/day
    * **USA:** (100,000 / 1430) / 5.69 ≈ **12.2 units**
    * **Vietnam:** (100,000 / 0.055) / 74,000 ≈ **24.5 units**
    * **Conclusion:** Vietnam has 2x higher purchasing power.

