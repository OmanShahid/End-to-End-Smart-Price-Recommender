# Price Comparison & Scraping Project

This repository contains a simple pipeline to scrape prices from multiple online grocery stores, preprocess product text (extract weights), train a price prediction model, and expose a small Streamlit dashboard to explore data and do quick price predictions.

---

**Project Layout**
- **`scrapers/`**: site-specific scrapers (alfatah, green_valley, nahee, metro, jalal_sons). Each scraper collects product name, price, and category and writes CSV output.
- **`preprocessing/`**: data cleaning helpers. `seperate_weights.py` extracts weight tokens from product names and writes cleaned CSV files with `_cleaned.csv` suffix.
- **`model/`**: training script `train_model.py`, and produced artifacts: `price_model.pkl`, `name_encoder.pkl`.
- **`dashboard/`**: Streamlit app `app.py` and helpers in `utils.py` to load cleaned CSVs and compute best deals.
- **`warehouse/`**: CSV input/output store for scraped and cleaned data.
- **`airflow_home/`**: example local Airflow configuration and a DAG `run_scripts_in_order.py` that shows the intended orchestration order.
- **`runtime/trigger_scrape.py`**: small helper to trigger the Airflow DAG via REST API.

---

**Quick Requirements**
- Python 3.10 (recommended)
- Chrome/Chromium for Selenium
- A virtual environment (venv/conda)
- See `requirements.txt` for Python packages.

---

How to install

1. Create and activate a virtual environment (example using venv):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
pip install --upgrade pip
pip install -r requirements.txt
```

2. If you plan to run Airflow, follow Apache Airflow official install docs and use the matching constraints file for reproducible installs (requirements already references Airflow constraints).

---

Configuration notes
- Many scripts in this repo currently use absolute, developer-specific paths such as `/Users/dev/Desktop/my/ds_project/...` or `CSV_PATH` constants. Before running, update these paths to the project-local `warehouse/` folder or change them to relative paths. Recommended changes:
  - In each scraper (e.g. `scrapers/alfatah_scraper.py`) set `CSV_PATH` to `warehouse/alfatah_products.csv` (or similar relative path).
  - In `preprocessing/seperate_weights.py`, change the glob in `main()` to use the project `warehouse` folder: `glob.glob(os.path.join(os.path.dirname(__file__), '..', 'warehouse', '*.csv'))` or run `process_file()` directly.
  - In `airflow_home/dags/run_scripts_in_order.py` replace hard-coded `python /Users/dev/...` bash commands with relative project paths or use virtualenv executables.

---

Typical workflow

1. Run scrapers (one-by-one or via Airflow DAG):

```powershell
python scrapers/alfatah_scraper.py
python scrapers/green_valley_scraper.py
python scrapers/naheed_scraper.py
python scrapers/metro_scraper.py
python scrapers/jalal_sons_scraper.py
```

Note: Each scraper writes/updates a CSV in `warehouse/` (update `CSV_PATH` in scrapers if required).

2. Preprocess extracted CSVs to separate weight tokens and write cleaned CSVs (the model training expects `_cleaned.csv` files):

```powershell
python preprocessing/seperate_weights.py
```

If you keep the default `main()` in `seperate_weights.py`, update the hard-coded glob path inside `main()` to the project `warehouse` directory.

3. Train the price model:

```powershell
python model/train_model.py
```

This script reads all `_cleaned.csv` files from `warehouse/`, trains a RandomForestRegressor on encoded product names and weight, and writes `model/price_model.pkl` and `model/name_encoder.pkl`.

4. Run the Streamlit dashboard for exploration and quick predictions:

```powershell
streamlit run dashboard/app.py
```

The dashboard uses the cleaned CSVs in `warehouse/` to show product listings and compute best deals. The prediction panel loads the model artifacts from `model/`.

5. (Optional) Orchestration with Airflow

- The repository includes an example DAG `airflow_home/dags/run_scripts_in_order.py` that demonstrates the intended run order: scrapers → preprocessing. Edit the commands to match your local paths or conda/venv executables. To trigger the DAG programmatically, run:

```powershell
python runtime/trigger_scrape.py
```

Be aware `runtime/trigger_scrape.py` posts to `http://localhost:8080/api/v1/dags/run_scripts_in_order/dagRuns` and expects Airflow credentials `airflow`/`airflow`.

---

Outputs and artifacts
- Cleaned CSV files: `warehouse/*_cleaned.csv`
- Trained model: `model/price_model.pkl`
- Encoder: `model/name_encoder.pkl`

---

Troubleshooting & tips
- Selenium: if ChromeDriver cannot be found, ensure `webdriver-manager` is installed and Chrome is present; the scrapers use `webdriver_manager.chrome` to fetch a compatible driver.
- Encoding: some CSVs may contain non-UTF8 characters; open with `encoding='utf-8'` or adjust as needed.
- Model errors: the Streamlit app warns if the model or encoder aren't present — run training first.
- Paths: convert developer absolute paths to relative project ones before running scripts in a different environment.

---

If you want, I can:
- update the hard-coded paths to use relative `warehouse/` paths across scrapers, the DAG, and `seperate_weights.py`.
- add a small wrapper script to run the end-to-end pipeline locally.

---

Copyright & license

Add your preferred license at the project root if you plan to publish this repository.
