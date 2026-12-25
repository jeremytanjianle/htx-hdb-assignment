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


## Set up depedencies
(Python 3.12+, CPU-only)

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> **Note:** `requirements.txt` pulls the CPU-only PyTorch wheel via `--extra-index-url https://download.pytorch.org/whl/cpu`. If installing on macOS Apple Silicon (where `+cpu` tags are omitted on PyPI), change `torch==2.8.0+cpu` to `torch==2.8.0` in `requirements.txt` before installing.

## Running the Notebooks

Both notebooks are fully self-contained, read directly from `data/1_raw/*.csv`, and can be executed in any order.

From the repository root, run:

```bash
jupyter lab
# or
jupyter notebook
```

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
