Note on raw cells in the notebook :

The notebook in this repository contains some cells saved in raw format instead of code format. This is deliberate.

Why some cells are raw :

Several steps of the analysis take a long time to run, such as fitting the forecasting models across all genres and rolling origins, training the LSTM with several random seeds and running the simulation-based tests. Each of these steps was run once in full and its results were saved to pickle files. The cells that produced the results were then converted to raw cells so that they are not executed again when the notebook is re-run. Later cells load the saved results from the pickle files instead of recomputing them.
This keeps the full code visible, while allowing the rest of the notebook to run in minutes rather than hours.

Viewing the notebook on GitHub :

GitHub's built-in notebook viewer does not display raw cells, so these cells are skipped when the notebook is viewed on GitHub and the code for the long-running steps will appear to be missing. The code is present in the `.ipynb` file. To see it, download the repository and open the notebook in JupyterLab, Jupyter Notebook or VS Code, which display raw cells.
