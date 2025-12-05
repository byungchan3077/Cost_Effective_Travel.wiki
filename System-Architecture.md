# 🏗️ System Architecture

Our project is built on a **Modular Architecture** to ensure clear separation of concerns.

## 📂 Folder Structure & Responsibilities
* **`src/api`**: Fetches dynamic financial data (Current Rate & Moving Average).
* **`src/data`**: Loads static cost-of-living data (Big Mac, Latte, Rent).
* **`src/logic`**: Contains the core mathematical formulas (`calculator.py`) and data merging logic (`merger.py`).
* **`src/services`**: Orchestrates the flow: `Input -> Fetch -> Merge -> Calc -> Output`.
* **`src/report`**: Handles formatting and file export (`result.txt`).
* **`src/resources`**: Stores mapping data like Country Names and Flags.

## 🔄 Data Flow Pipeline
1. **User Input:** CLI arguments (`--budget 2000000 --days 10`)
2. **Data Ingestion:**
   * `api` fetches Exchange Rates (Current & Historic).
   * `data` loads Prices (Big Mac, Americano, avg_hotel_krw).
3. **Merging:** `logic/merger.py` creates a unified dictionary keying by **Country Code**.
4. **Calculation:** `logic/calculator.py` computes the **PPI (Purchasing Power Index)**.
5. **Output:** The result is sorted by score and printed to the terminal.