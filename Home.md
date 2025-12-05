# ✈️ Welcome to the Cost_Effective_Travel Wiki!

**Cost_Effective_Travel** is a specialized data analysis tool that calculates the **"Real Purchasing Power Index (PPI)"** of your budget. It compares 14 popular travel destinations to find where you can live the most luxurious life for the same amount of money.

## 🎯 Project Goal
* **What:** Develop a CLI tool combining **Real-time Exchange Trends** and **Local Survival Costs**.
* **Why:** To identify destinations where the currency is undervalued (on sale) and the cost of living is low.
* **How:**
    1. **Input:** Total Budget & Duration.
    2. **Process:** Calculate 'Local Survival Basket' and 'Exchange Rate Index'.
    3. **Output:** A ranked list of **pre-selected popular countries**, sorted by their PPI score.

## 👨‍💻 Team & Roles
* **API Lead:** (Junsoo Hong) - `feature/currency-api`
* **Data Lead:** (Sinwoo Kim) - `feature/data-loader`
* **Logic Lead:** (Junseop Kim) - `feature/calc-logic`
* **CLI/PM:** (Byungchan Kim) - `feature/cli-app`

## ✍️ Commit Message and PR Rules
All team contributors must strictly adhere to the following commit message and PR structure for clear traceability and clean history management.
* Commit Message Format: [type]: simple introduction (Fixes #issue number)
* example: chore: Create Data folder (Fixes #12) 

## 📚 Documentation Index
* [[System Architecture]] - Folder structure and data flow.
* [[Data Spec]] - **(Must Read)** Interface agreements and data structures.
* [[Algorithm Logic]] - The formulas for Survival Basket and Rate Index.