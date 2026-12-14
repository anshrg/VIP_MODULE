# Python Bootcamp

A self-paced introduction to Python for astronomy research. **No prior programming experience is assumed.**
Please work through these notebooks before the first day of class.

| Notebook | Topics |
|---|---|
| `00_Start_Here.ipynb` | Using Jupyter, reading error messages, getting help, checking your setup |
| `01_Python_Basics.ipynb` | Variables, arithmetic, scientific notation, strings and f-strings, types, booleans |
| `02_Lists_Loops_and_Logic.ipynb` | Lists, indexing and slicing, dictionaries, `for`/`while` loops, `if`/`elif`/`else`, filtering, pseudocode |
| `03_Functions.ipynb` | Writing functions, `return` vs `print`, default and keyword arguments, docstrings, `import` |
| `04_NumPy.ipynb` | Arrays, vectorized math, summary statistics, **boolean masks**, NaNs, loading text files, 2D arrays, integration |
| `05_Plotting.ipynb` | Matplotlib: line, scatter, error bar, and histogram plots; multi-panel figures; displaying images; saving figures |

Each notebook mixes short explanations with 🔮 *predict-the-output* prompts and ✏️ exercises (with expandable hints
and "check yourself" answers). No later notebook depends on your exercise answers, so if you get stuck, move on and
bring your question to office hours.

**Please do not use AI tools (ChatGPT, Claude, Copilot, etc.) to write, fix, or explain the code in these notebooks.**
The only exception is getting Python and Jupyter installed. The point of the bootcamp is for *you* to learn, and that
happens in the struggle of figuring things out yourself. See `00_Start_Here.ipynb` for more on why.

## Setup

You need Python 3 with Jupyter, NumPy, SciPy, Matplotlib, and Astropy. The easiest route is to install
[Anaconda](https://www.anaconda.com/download) (or [Miniforge](https://github.com/conda-forge/miniforge)), which
includes all of these. Alternatively:

```bash
pip install jupyterlab numpy scipy matplotlib astropy
```

Then get the course materials with [git](https://git-scm.com/downloads) and start Jupyter:

```bash
git clone https://github.com/astroscar09/VIP_MODULE.git
cd VIP_MODULE/Module_Python_Bootcamp
jupyter lab
```

Open `00_Start_Here.ipynb`. It explains these steps in more detail (including how to get updates with `git pull`
without losing your work), and its last section checks that everything is installed correctly.

## Data files

| File | Used in | Description |
|---|---|---|
| `xy_data.txt` | 04, 05 | Two columns of simple (x, y) data |
| `decay_data.txt` | 04, 05 | Mass vs. time (with uncertainties) for a decaying radioactive sample |
| `m101_small.fits` | 05 | Optical image of the Pinwheel Galaxy (M101), binned and cropped |
| `Hogg_Paper.pdf` | (follow-up assignment) | Hogg (1999), *Distance measures in cosmology* |
