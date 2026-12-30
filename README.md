# Predicting Late Delivery Risk in E-Commerce

**DA3211 – Agile Business Analysis | Group 05 | University of Moratuwa**

This project investigates whether information available around order approval can help rank e-commerce orders by their risk of arriving after the promised calendar day. The analysis uses the **Olist Brazilian E-Commerce Public Dataset (2016–2018)**.

## Project contents

```text
olist-late-delivery-risk/
├── notebooks/
│   └── DA3211_Group5_Olist_Analysis.ipynb
├── src/
│   └── analysis.py
├── data/
│   └── raw/                 # Add the nine source CSV files here (not committed)
├── figures/                 # Generated charts (not committed)
├── results/                 # Generated tables and model outputs (not committed)
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset setup

The raw dataset files are not included in this repository. Obtain the Olist Brazilian E-Commerce Public Dataset from its original distribution source and place these nine CSV files in `data/raw/`:

- `olist_orders_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_geolocation_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `product_category_name_translation.csv`

The notebook and script expect the filenames above.

## Environment

Python 3 is required. The package versions used for the analysis are listed in `requirements.txt`.

Create an environment and install the dependencies:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\\Scripts\\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install packages:

```bash
pip install -r requirements.txt
```

## Run the analysis

From the repository root, run the Python script:

```bash
python src/analysis.py
```

Or open `notebooks/DA3211_Group5_Olist_Analysis.ipynb` in Jupyter and run the cells in order. Keep the notebook's working directory in the repository root or its `notebooks/` folder.

The analysis creates output folders and writes figures, result tables, and prepared data locally. These generated files are excluded from Git by `.gitignore`.

## Method summary

- **Unit of analysis:** one delivered order with valid chronology.
- **Cohort:** 96,395 valid delivered orders from 99,441 raw orders.
- **Target:** `LateDelivery` — `1` means delivered after the promised calendar day; `0` means delivered on or before it.
- **Predictors:** 26 order-time features across order structure, price/freight, product characteristics, payment, timing, and geography.
- **Evaluation:** chronological training, validation, and test partitions, with boundary orders removed to allow outcome labels to mature.
- **Model selection:** five classifiers compared with a dummy baseline; Random Forest selected using validation average precision (0.160). The classification threshold (0.46) was selected using validation F1.

## Reported results

On the held-out test set, the selected Random Forest achieved:

| Metric | Result |
|---|---:|
| Precision at threshold 0.46 | 6.6% |
| Recall at threshold 0.46 | 41.2% |
| Average precision | 0.068 |
| ROC-AUC | 0.694 |

A separate **top-10% review-queue analysis** selected 1,939 of 19,381 test orders and captured 138 of 673 late orders. This corresponds to 20.5% recall within that capacity-limited queue, 7.1% queue precision, and approximately **2.05× precision lift versus random selection**. This queue policy is distinct from the fixed 0.46 classification threshold.

## Limitations and responsible interpretation

Late deliveries are a minority class, and important operational variables such as carrier performance and disruption information are unavailable. Geographic distance is missing for most eligible orders. The results demonstrate retrospective risk ranking; they do **not** prove that interventions prevent delays or save money. The project therefore recommends a monitored shadow pilot and a controlled operational trial before any deployment decision.

## Tools

Python, Jupyter Notebook, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, and joblib.
