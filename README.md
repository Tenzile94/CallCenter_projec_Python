# 911 Call Center Analysis

Exploratory data analysis of 911 emergency call records using Python, Pandas, Matplotlib, and Seaborn.

## Project structure

```text
911-call-center-analysis/
├── data/
│   └── 911.csv
├── 911_call_center_analysis.ipynb
├── requirements.txt
└── README.md
```

## Dataset setup

The notebook expects a file named `911.csv` in the `data/` directory:

```text
data/911.csv
```

The dataset is intentionally not committed here. Obtain it from the original course/source or the dataset provider, check its license and terms, then place it in `data/`.

## Run locally with VS Code

1. Install Python 3.10 or newer.
2. Open this project folder in VS Code.
3. Create and activate a virtual environment:

   **Windows (PowerShell):**
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
5. Put `911.csv` in `data/`.
6. Open `notebooks/911_call_center_analysis.ipynb` and select the `.venv` Python kernel.
7. Run the notebook cells from top to bottom.

The notebook also supports being launched from either the project root or the `notebooks/` directory.

## Analysis included

- Initial dataset inspection
- Top ZIP codes and townships by call volume
- Emergency reason extraction and counts
- Calls by month and reason
- Calls by day of week and hour
- Heatmaps for day/hour and day/month patterns

## Important note

This is exploratory analysis of recorded call counts. Call volume alone does not measure the underlying risk or emergency rate of an area; population and other contextual data would be needed for that.

## License

No license has been assigned. Add a license only after deciding how you want others to use this work.
#
