# Notebooks

Jupyter notebooks used for exploration and figure production.

Location
- notebooks/ — interactive notebooks (*.ipynb)
- notebooks/README.md — short instructions per notebook

How to run
1. Activate the environment:
   conda activate rc2
2. Start Jupyter:
   jupyter lab
3. Open the notebooks folder and follow the top cell instructions in each notebook.

Exports
- Scripts to export notebooks to HTML for sharing:
  jupyter nbconvert --to html notebooks/figure_notebook.ipynb