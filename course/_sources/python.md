# Setting up Python

```{image} ./_static/python_logo.png
:width: 120px
:align: center
:alt: Python logo
```

If this is the first time you use Python, the following steps will get you started. We suggest installing
**Anaconda** (or its lightweight version, **Miniconda**), which makes it easy to manage Python packages.
See the [installation guide](https://docs.anaconda.com/anaconda/install/) and the
[download page](https://www.anaconda.com/download/success) for Windows, macOS and Linux.

## 1. Create the course environment

Download the environment file
[`CSS.yml`](https://github.com/lorenzodallamico/CSS/blob/main/CSS.yml), open a terminal in the folder where
you saved it and run

```bash
conda env create -f CSS.yml
```

This creates an environment named `CSS` containing all the packages used in the notebooks
(`numpy`, `scipy`, `pandas`, `matplotlib`, `networkx`, `scikit-learn`, `scikit-network`, `EoN`, `geopandas`,
`opencv`, `fastparquet` and `jupyter`).

## 2. Activate it

```bash
conda activate CSS
```

and launch Jupyter with

```bash
jupyter lab
```

```{note}
The Bayesian community-detection examples in the {doc}`07_CD/CD` notebook use
[`graph-tool`](https://graph-tool.skewed.de/), which is not part of the environment. Follow the official
installation instructions if you want to run those cells (on Linux and macOS:
`conda install -c conda-forge graph-tool` in a separate environment).
```

## 3. Get the data and the source code

The [course repository](https://github.com/lorenzodallamico/CSS/tree/main) contains the data sets (`Data/`) and the
helper functions (`src/`) used in the notebooks. Every notebook on this site can be downloaded with the
{fas}`download` button at the top of the page. Place the notebooks in sub-folders of the repository folder
(e.g. `CSS/01_intro/net1.ipynb`), so that the relative paths `../Data/` and `../src/` work out of the box.

If something does not work, please [open an issue](https://github.com/lorenzodallamico/CSS/issues).
