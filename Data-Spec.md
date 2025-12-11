# Data Input/Output Specification

This document defines the **Strict Interface** between modules.
**Developers must strictly follow these variable names and structures.**

---

## 1. Exchange Rate API (`src/api/currency_api.py`)
The API module **MUST** return a dictionary mapping **ISO Country Codes** to **Exchange Data**.

* **Return Type:** `Dict[str, Dict[str, float]]`
* **Key:** Country Code (ISO 3-letter, Uppercase, e.g., "USD")
* **Unit:** **KRW per 1 Unit** (JPY/VND must be divided by 100 before returning)

```python
{
    "USD": {
        "Currency": 1430.50,   # Today's Rate
        "50-day_MA": 1350.00 # 1-Year Moving Average
    },
    "JPY": {
        "Currency": 9.05,      # NOT 905.0 (Normalized to 1 Yen)
        "50-day_MA": 9.20
    },
    "VND": {
        "Currency": 0.055,     # NOT 5.5 (Normalized to 1 Dong)
        "50-day_MA": 0.054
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
        "starbucks": 5.50,          # Price of 1 Starbucks Latte
        "avg_hotel_krw": 2000.0  # Monthly Rent (1 Bedroom, Outside Center)
    },
    "JPY": {
        "big_mac": 450.0,
        "starbucks": 490.0,
        "avg_hotel_krw": 70000.0
    },
    "VND": {
        "big_mac": 74000.0,
        "starbucks": 50000.0,
        "avg_hotel_krw": 8000000.0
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
        "Currency": 1430.50,
        "50-day_MA": 1350.00,
        # From CSV
        "big_mac": 5.69,
        "starbucks": 5.50,
        "avg_hotel_krw": 2000.0
    },
    # ... other countries
}
```
---



