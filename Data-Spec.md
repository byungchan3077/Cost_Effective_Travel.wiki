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