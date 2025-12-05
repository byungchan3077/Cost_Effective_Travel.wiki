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
```
---

# 2. Cost of Living Data (src/data/data_loader.py)
The Data module MUST return a dictionary with specific cost items loaded from CSV.
* **Return Type:** Dict[str, Dict[str, float]]
* **Unit:** Local Currency (Raw value from CSV)
```python
{
    "USD": {
        "big_mac": 5.69,        # Price of 1 Big Mac
        "latte": 5.50,          # Price of 1 Starbucks Latte
        "rent_monthly": 2000.0  # Monthly Rent (1 Bedroom, Outside Center)
    },
    "JPY": {
        "big_mac": 450.0,
        "latte": 490.0,
        "rent_monthly": 70000.0
    },
    "VND": {
        "big_mac": 74000.0,
        "latte": 50000.0,
        "rent_monthly": 8000000.0
    }
}
```
---

# 3. Merged Data Structure (src/logic/merger.py)
This is the internal structure used by the Calculator. It combines API and Data modules.

```python
{
    "USD": {
        # From API
        "current_rate": 1430.50,
        "moving_avg_rate": 1350.00,
        # From CSV
        "big_mac": 5.69,
        "latte": 5.50,
        "rent_monthly": 2000.0
    },
    # ... other countries
}
```
---

# 4. Metadata Reference (src/resources/country_metadata.json)
Used only for UI Display (formatting the final report).

```python
{
    "USD": {
        "name_kr": "미국",
        "name_eng": "United States",
        "emoji": "🇺🇸"
    },
    "JPY": {
        "name_kr": "일본",
        "name_eng": "Japan",
        "emoji": "🇯🇵"
    }
}
```

