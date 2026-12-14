# GEVIP Modules

Jupyter notebooks and data for the training modules of the **Galaxy Evolution Vertically Integrated Program (GEVIP)**
at UT Austin. See the [GEVIP website](https://astrosteven.github.io/gevip/) for more about the program.

Work through the modules in this order:

1. **Python Bootcamp:** complete this *before the first day of class*
2. **Spectroscopy**
3. **Photometry**

## Getting started

You need [git](https://git-scm.com/downloads) and Python 3 (we recommend
[Anaconda](https://www.anaconda.com/download) or [Miniforge](https://github.com/conda-forge/miniforge)).
Then, in a terminal:

```bash
git clone https://github.com/anshrg/VIP_MODULE.git
cd VIP_MODULE/Module_Python_Bootcamp
jupyter lab
```

and open `00_Start_Here.ipynb`, which walks through all of this in more detail.

**Getting updates:** we'll update these materials during the semester. To get the latest versions, run `git pull`
from inside the `VIP_MODULE` folder. To keep your own work safe, do your work in your own *copies* of the notebooks
(e.g. `01_Python_Basics_yourname.ipynb`). `git pull` never touches files it doesn't know about.

**Packages:** the bootcamp needs `numpy scipy matplotlib astropy`. The later modules also use
`pandas seaborn photutils emcee corner`. To install everything at once:

```bash
pip install jupyterlab numpy scipy matplotlib astropy pandas seaborn photutils emcee corner
```

## Modules

### 1. Python Bootcamp (`Module_Python_Bootcamp/`)
A self-paced introduction to Python for students with little or no coding experience. Work through
`00_Start_Here.ipynb` to `05_Plotting.ipynb` in order:

| Notebook | Topics |
|---|---|
| `00_Start_Here` | Setup, using Jupyter, reading error messages, getting help |
| `01_Python_Basics` | Variables, arithmetic, strings, types, True/False logic |
| `02_Lists_Loops_and_Logic` | Lists, dictionaries, loops, `if`/`elif`/`else`, filtering data |
| `03_Functions` | Writing and documenting functions, importing packages |
| `04_NumPy` | Arrays, boolean masks, loading data files, 2D arrays |
| `05_Plotting` | Scientific figures with matplotlib, displaying galaxy images |

If you get stuck, skip ahead and bring your questions to office hours. **Please write the bootcamp code yourself,
without AI tools.** Use AI only to help get Python installed. See
[`Module_Python_Bootcamp/README.md`](Module_Python_Bootcamp/README.md) for details.

### 2. Spectroscopy (`Module_Spectroscopy/`)
An introduction to analyzing galaxy spectra, including JWST/NIRSpec data. Work through the three parts in order:

1. `Module3_Spectral_Analysis_Part1`: what spectra tell us, measuring redshifts, continuum fitting, and fitting
   emission lines with `curve_fit`
2. `Module3_Spectra_Analysis_Part2_Intro_to_MCMC`: Bayesian fitting and MCMC with `emcee`
3. `Module3_Spectra_Analysis_Part3_Gaussian_Fitting`: fitting emission lines in a real spectrum with `emcee`

(`Module3_Spectral_Analysis_old` is an earlier version of Part 1, kept for reference.)

### 3. Photometry (`Module_Photometry/`)
Detecting sources in JWST images, measuring their photometry, and working with photometric catalogs
(`1_Source_Detection`, then `2_Photometric_Catalogs`). `Module2_Application` is an applied exercise: cross-matching
catalogs, converting fluxes to magnitudes, and computing colors.

⚠️ Some of the data these notebooks need (the `Photometry_module_data/` folder) is too large for GitHub and isn't
in this repository yet, so the notebooks won't fully run as-is. Ask an instructor for the data.

## Credits

Forked from [astroscar09/VIP_MODULE](https://github.com/astroscar09/VIP_MODULE), where the original modules were
developed.
