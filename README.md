# Assignment: Python Programming with Pandas
## Worth: 40 Points

## Overview

`pandas` is the foundational Python library for working with tabular data. If you have ever worked with a QGIS attribute table, an Excel spreadsheet, or a CSV file, the pandas `DataFrame` will feel immediately familiar — it is the same concept in Python, with powerful tools for filtering, grouping, sorting, plotting, and joining data. Because `geopandas` (used in the next assignment) is built directly on top of pandas, mastering pandas first makes everything that follows significantly easier.

## Prerequisites

### Install Anaconda
Download and install **Anaconda** (Python 3.x, 64-bit) from [anaconda.com/download](https://www.anaconda.com/download). This bundles Python, the `conda` package manager, Spyder IDE, and Jupyter Notebook all in one installer.

> **Why Anaconda instead of plain Python + pip?** Geospatial libraries like `geopandas` and `rasterio` have complex compiled C/C++ dependencies that `pip` often fails to install correctly. `conda` resolves these dependencies reliably and is the standard approach for scientific Python.

### Create a Geospatial Conda Environment
Open **Anaconda Navigator** → **Environments** → **Create**. Name it `geo37` and select the latest available Python 3.x. Once created, search for and install `pandas` and `matplotlib` in that environment. You will add `geopandas` and `rasterio` in the assignments that follow.

> Environments keep package versions isolated so one project cannot break another. You will reuse `geo37` throughout Module 3.

### Launch Spyder
In Anaconda Navigator, select the `geo37` environment from the dropdown, then go to **Home** and click **Launch** under Spyder. Spyder's three-panel layout — code editor (left), variable explorer (top right), interactive Python console (bottom right) — lets you build programs line by line and inspect your DataFrames visually as you write code.

## Deliverables

Submit a Pull Request from a branch named `pandas` → `master`. Your branch must contain:

| File | Points |
|------|--------|
| `lesson1.png` | 8 pts |
| `lesson2.png` | 8 pts |
| `lesson3.png` | 8 pts |
| `lesson4.png` | 8 pts |
| `lesson5.png` | 8 pts |

Each screenshot should show your full Spyder workspace (code + variable explorer + console output) at the final step of the lesson.

---

## Lessons

All five lessons use a historical U.S. baby name dataset and build your pandas skills progressively. Work through each one in Spyder.

> **Critical note:** The lessons were written for Jupyter Notebooks and include the line `%matplotlib inline`. **Do not include this line in Spyder** — it will cause a syntax error. Plots open in a separate window in Spyder automatically. Skip that line whenever you see it.

### Lesson 1 — Loading Data and Basic Exploration
**[Lesson 01 Tutorial](https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/01%20-%20Lesson.ipynb)**

Skills: `pd.read_csv()`, `.head()`, `.tail()`, `.sort_values()`, basic `.plot()`

**Screenshot `lesson1.png`:** Spyder desktop at the final step showing the bar graph of the most popular name.

### Lesson 2 — Filtering and Sorting
**[Lesson 02 Tutorial](https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/02%20-%20Lesson.ipynb)**

Skills: boolean indexing (`df[df['year'] == 2000]`), chaining conditions, sorting filtered results.

**Screenshot `lesson2.png`:** Spyder desktop showing the sorted table of names by births and the associated graph.

### Lesson 3 — Grouping and Aggregation
**[Lesson 03 Tutorial](https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/03%20-%20Lesson.ipynb)**

Skills: `.groupby()`, `.sum()`, `.mean()`, plotting multiple groups on one figure with subplots.

**Screenshot `lesson3.png`:** Spyder desktop showing the figure with all four state lines plotted.

### Lesson 4 — Multi-Index and Advanced Selection
**[Lesson 04 Tutorial](https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/04%20-%20Lesson.ipynb)**

Skills: `.set_index()` for multi-level indexes, `.loc[]` for label-based selection, hierarchical data.

**Screenshot `lesson4.png`:** Spyder desktop showing the last 5 records of the DataFrame (`df.tail()`).

### Lesson 5 — Merging DataFrames
**[Lesson 05 Tutorial](https://nbviewer.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/05%20-%20Lesson.ipynb)**

Skills: `.merge()` to join two DataFrames on a shared key — the pandas equivalent of a table join in SQL or QGIS. Resetting indexes, cleaning output.

**Screenshot `lesson5.png`:** Spyder desktop showing the `letterone` DataFrame printed without the row index.

---

## Submission

1. Save all five screenshots into the `pandas` branch of your local repository
2. Commit: `Add all five pandas lesson screenshots`
3. Push and open a Pull Request from `pandas` → `master`
4. Do NOT merge — leave the PR open for instructor review

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: No module named 'pandas'` | Launch Spyder from the `geo37` environment in Anaconda Navigator, not the base environment |
| Tutorial page will not load | Search GitHub for "hrojas learn-pandas" — the lessons are mirrored in multiple places |
| Plot window opens and closes immediately | Add `import matplotlib.pyplot as plt` at the top and `plt.show()` at the end of your script |
