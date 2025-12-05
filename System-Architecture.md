# 🏗️ System Architecture

Our project follows a **Modular Architecture** to ensure scalability and maintainability.

## 📂 Folder Structure & Responsibilities
* **`src/api`**: Handles external communication (Korea Eximbank API).
* **`src/data`**: Manages static data ingestion (CSV loading).
* **`src/logic`**: Core algorithms (Calculator, Merger).
* **`src/services`**: Orchestrates the flow between API, Data, and Logic.
* **`src/report`**: Handles output generation (Terminal display, File export).
* **`src/config`**: Manages environment variables and settings.
* **`src/resources`**: Stores static assets like `country_metadata.json`.

## 🔄 Data Flow Pipeline
1. **User Input:** User runs the CLI with arguments (e.g., `--budget 2000000 --days 5`).
2. **Ingestion:**
   * `api` module fetches real-time rates.
   * `data` module loads static price indices.
3. **Merging:** `logic/merger.py` combines datasets using **ISO Country Codes** (e.g., USD, JPY).
4. **Calculation:** `logic/calculator.py` computes the Purchasing Power Score.
5. **Output:** `report` module displays the Top 5 destinations and saves `result.txt`.