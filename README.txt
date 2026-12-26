# ClickChain – Will a Visitor Buy?

**Graph Theory and Applications – Master 1 APE**

**Authors:** Ruwaida Al Harrasi and Tia Habib

## Project Files

- `graph_theory.pdf` – Project report
- `markov_project.ipynb` – Python code, graph visualization and results
- `small_visits.csv` – Sample dataset containing 20,000 visits (`session`, `clicks`, `bought`)

## How to Run

1. Place `markov_project.ipynb` and `small_visits.csv` in the same folder.
2. Install the required packages:

   ```bash
   python3 -m pip install numpy pandas networkx matplotlib notebook
   ```

3. Open `markov_project.ipynb` in Jupyter Notebook or Google Colab.
4. Run all cells using **Run All**.

## Data Source

The project uses the **YOOCHOOSE dataset**, from the RecSys Challenge 2015.

Original dataset copy:  
https://github.com/tomlinsonk/choice-set-opt

## Data Preparation

The `small_visits.csv` file is a modified version of the original dataset. The following steps were applied:

- Removed clicks made after the first purchase.
- Aggregated the data into one row per visit.
- Randomly selected 20,000 visits.

The notebook includes the code used for data preparation.
