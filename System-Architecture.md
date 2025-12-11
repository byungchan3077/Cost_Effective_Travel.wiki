# System Architecture

Our project is built on a **Modular Architecture** to ensure clear separation of concerns.

## Folder Structure & Responsibilities
* **`src/api`**: Fetches dynamic financial data (Current Rate & Moving Average).
* **`src/data`**: Loads static cost-of-living data (Big Mac, Latte, Rent) and combine with api datas.
* **`src/logic`**: Contains the core mathematical formulas (`calculator.py`).


## File Structure & functions - api 
* **`src/api/api_loader.py`**: load_api_key(), print_data_format()

* **`src/api/country_loader.py`**: get_target_currencies()
* **`src/api/moveAvgDay.py`**: get_50day_ma_data(api_key), fetch_optimized_data(...)

## File Structure & functions - data
* **`src/data/export_json.py`**: export_data()

## File Structure & functions - logic
* **`src/logic/basket.py`**: calculate_lsb(...)
* **`src/logic/calculator.py`**: calculate_trend_factor(...), calculate_tei(...)

## File Structure & functions - service
* **`src/service/travel_service.py`**  



## Data Flow Pipeline
1. **User Input:** CLI arguments (`--budget 2000000 --days 10`)
2. **Data Ingestion:**
   * `api` fetches Exchange Rates (Current & Historic).
   * `data` loads Prices (Big Mac, Americano, hotel).
3. **Merging:** `service/travel_service` creates a unified dictionary keying by **Country Code**.
4. **Calculation:** `logic/calculator.py and basket.py` computes the **PPI (Purchasing Power Index)**.
5. **Output:** The result is sorted by score and printed to the terminal.