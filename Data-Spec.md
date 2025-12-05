# 🤝 Data Input/Output Specification

This document defines the **Strict Interface** between modules.
**Developers must strictly follow these variable names and structures.**

---

## 1. Exchange Rate API (`src/api/currency_api.py`)
The API module **MUST** return a dictionary mapping **ISO Country Codes** to **Exchange Data**.

* **Return Type:** `Dict[str, Dict[str, float]]`
* **Key:** Country Code (ISO 3-letter, Uppercase, e.g., "USD")
* **Unit:** **KRW per 1 Unit** (⚠️ JPY/VND must be divided by 100 before returning)

```python
{
    "USD": {
        "current_rate": 1430.50,   # Today's Rate
        "moving_avg_rate": 1350.00 # 1-Year Moving Average
    },
    "JPY": {
        "current_rate": 9.05,      # NOT 905.0 (Normalized to 1 Yen)
        "moving_avg_rate": 9.20
    },
    "VND": {
        "current_rate": 0.055,     # NOT 5.5 (Normalized to 1 Dong)
        "moving_avg_rate": 0.054
    }
}