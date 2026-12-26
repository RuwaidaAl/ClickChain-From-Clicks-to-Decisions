ClickChain - Will a visitor buy?
Graph Theory and Applications - Master 1 APE
Ruwaida Al Harrasi and Tia Habib

FILES
- graph_theory.pdf        the report
- markov_project.ipynb    the Python code, graph and results
- small_visits.csv        the data: 20,000 visits (session, clicks, bought)

HOW TO RUN
1. Put markov_project.ipynb and small_visits.csv in the same folder.
2. Install the packages:
   python3 -m pip install numpy pandas networkx matplotlib notebook
3. Open markov_project.ipynb and choose Run All.

DATA
YOOCHOOSE dataset, RecSys Challenge 2015.
Copy used: https://github.com/tomlinsonk/choice-set-opt
small_visits.csv is a modified version: we removed the clicks made after the
first purchase, made one row per visit, and picked 20,000 visits at random.
The notebook shows the code we used for this.
