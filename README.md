# HTX xData Technical Test 

## Set up data
The data is stored in the repo for your convenience.

But in case you'd like to reproduce with a fresh copy of the code, the expected `data/` layout is: 
```text
data/
├── 1_raw/                      # Official HDB resale price CSVs (1990–2020)
│   ├── placeholder.md
│   ├── resale-flat-prices-based-on-approval-date-1990-1999.csv
│   ├── resale-flat-prices-based-on-approval-date-2000-feb-2012.csv
│   ├── resale-flat-prices-based-on-registration-date-from-mar-2012-to-dec-2014.csv
│   ├── resale-flat-prices-based-on-registration-date-from-jan-2015-to-dec-2016.csv
│   └── resale-flat-prices-based-on-registration-date-from-jan-2017-onwards.csv
├── 2_cleaned/                  # Optional local cache directory for cleaned data
│   └── placeholder.md
├── 3_graph/                    # Optional local cache directory for graph artifacts
│   └── placeholder.md
└── 3_modeling/                 # Optional local cache directory for train/val/test splits
    └── placeholder.md
```

(if extracting from `HDB_Prices.zip`, place the 5 `.csv` files directly inside `data/1_raw/`):


## Set up dependencies
(Python 3.12+, CPU-only)

**uv:**
[Install uv](https://docs.astral.sh/uv/getting-started/installation/)

From repo root, run:
```powershell
uv venv --python 3.12 .venv
uv pip install -r requirements.txt
uv run jupyter lab
```
Tested on Windows.

## Repository Structure

```text
.
├── 1_model_prediction.ipynb    # Model Prediction Tasks I & II
├── 2_link_analysis.ipynb       # Link Analysis Tasks I, II & III (Bonus GNN)
├── HTX xData Technical Test Presentation - Jeremy Tan.pptx
├── README.md
├── requirements.txt            # Pinned CPU-only Python dependencies
└── data/                       # Data directory (see expected layout below)
```


### Expected CPU Runtimes

- `1_model_prediction.ipynb`: ~1–2 minutes
- `2_link_analysis.ipynb`: ~2–3 minutes (includes 130 epochs of CPU training for both GraphSAGE models)
