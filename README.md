# ClickChain – From Clicks to Decisions "Will a Visitor Buy?"

**Graph Theory and Applications – Master 1 APE**

**Authors:** Ruwaida Al Harrasi and Tia Habib

### Files
- `Final Report.pdf` – Project report
- `markov_project.ipynb` – Python code, graph and results
- `small_visits.csv` – Dataset containing 20,000 visits (session, clicks, bought)

### How to Run
1. Place `markov_project.ipynb` and `small_visits.csv` in the same folder.
2. Install the required packages:
   `python3 -m pip install numpy pandas networkx matplotlib notebook`
3. Open the notebook and select **Run All**.

### Data Source
YOOCHOOSE dataset – RecSys Challenge 2015.

Dataset copy: https://github.com/tomlinsonk/choice-set-opt

### Data Preparation
The original dataset was modified to create `small_visits.csv`:
- Clicks after the first purchase were removed.
- Data was aggregated into one row per visit.
- A random sample of 20,000 visits was selected.

The notebook includes the code used for data preparation.
