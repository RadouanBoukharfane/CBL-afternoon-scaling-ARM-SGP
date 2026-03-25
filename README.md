# CBL-afternoon-scaling-ARM-SGP

Code and data to reproduce the figures in:

> **Observations validate LES-derived scaling of vertical-velocity variance during the afternoon transition of the CBL**  
> Omar El Guernaoui, Dan Li, and Radouan Boukharfane  
> *Geophysical Research Letters* — manuscript under review

---

## Overview

This repository contains the Jupyter notebooks and processed data needed to reproduce Figures 1–4 of the paper. The study evaluates a recently proposed scaling framework for the vertical-velocity variance $\sigma_w^2$ during the late-afternoon transition of the convective boundary layer (CBL), using 264 days of observations from the ARM Southern Great Plains (SGP) site (2015–2019).

The key result is that, when averaged over many days, field observations confirm the scaling $\sigma_w^2 \propto \tilde{r}^{-1/2} w_*^2$ for $\tilde{r} < 1$, in agreement with idealized large-eddy simulations (Elguernaoui et al., 2023, 2025).

---

## Repository structure

```
├── figure1.ipynb          # July 24th 2019 — example day (Figure 1)
├── figure2.ipynb          # August 17th 2016 — example day (Figure 2)
├── figure3.ipynb          # Multi-day scatter plots by stability regime (Figure 3)
├── figure4.ipynb          # Full 264-day dataset + LES comparison (Figure 4)
├── data_paper/
│   ├── figure1/           # ARM NetCDF files + pre-processed .npz and .txt for Figure 1
│   ├── figure2/           # Same as figure1/ but for August 17th 2016
│   ├── figure3/           # Pre-processed .npz files for Figure 3
│   └── figure4/           # Pre-processed .npz files + LES results for Figure 4
├── LICENSE
└── README.md
```

---

## Data description

### Observational data (ARM SGP site)

The raw observational data used in this study are publicly available at the [ARM Data Archive](https://www.arm.gov):

| ARM product | DOI | Variables used |
|-------------|-----|----------------|
| `dlprofwstats4news` | https://doi.org/10.5439/1178583 | $\sigma_w^2$, $H$, $u_*$, $T$ |
| `pblhtdl` | https://doi.org/10.5439/1726254 | $z_i$ (BLH from Doppler lidar) |

The files in `data_paper/figure1/` and `data_paper/figure2/` are the ARM NetCDF files for the two example days, together with pre-processed `.npz` files (stacked profiles and averaged data).

### Processed data (Figures 3 & 4)

The `.npz` files in `data_paper/figure3/` and `data_paper/figure4/` contain pre-processed arrays (`r_all`, `varw_all`) derived from the full 264-day dataset, split by stability regime:

| File | Days | Stability condition |
|------|------|---------------------|
| `r_varw_c11_paper_excluding_zeta_smaller_than_10.npz` | 187 | $-z_i/L > 10$ |
| `r_varw_c11_paper_only_zeta_between_than_10_and_5.npz` | 187 | $10 \geq -z_i/L > 5$ (late afternoon) |
| `r_varw_c12_paper_excluding_zeta_smaller_than_5.npz` | 77 | $-z_i/L > 5$ |
| `r_varw_c11c12_paper_excluding_zeta_smaller_than_5.npz` | 264 | all days combined |

### LES data

`data_paper/figure4/LES_results.npz` contains the idealized free-convection LES results from Elguernaoui et al. (2023, 2025), stored as 16 run pairs (`r1`–`r16`, `varw1`–`varw16`).

### Literature reference profiles

The digitised profiles from previous studies used in panel (c) of Figures 1 and 2 are stored as semicolon-delimited `.txt` files:

| File | Reference |
|------|-----------|
| `Hildebrand1984_Metromex_urban.txt` | Hildebrand & Ackerman (1984) |
| `Berg2017_SGP_ARM_2015.txt` | Berg et al. (2017) |
| `Deardorff_and_Willis_1985.txt` | Deardorff & Willis (1985) |
| `variances.dat` | Sullivan & Patton (2011) |

---

## How to reproduce the figures

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/CBL-afternoon-scaling-ARM-SGP.git
cd CBL-afternoon-scaling-ARM-SGP
```

### 2. Install dependencies

```bash
pip install numpy pandas xarray matplotlib
```

> Tested with Python 3.12, numpy 1.26, matplotlib 3.8, xarray 2024.2.

### 3. Run the notebooks

Each notebook is self-contained. Open and run them in order:

```bash
jupyter notebook figure1.ipynb   # Figure 1  (July 24th 2019)
jupyter notebook figure2.ipynb   # Figure 2  (August 17th 2016)
jupyter notebook figure3.ipynb   # Figure 3  (multi-day scatter)
jupyter notebook figure4.ipynb   # Figure 4  (264 days + LES)
```

The **first code cell** of each notebook contains a `DATA_DIR` variable pointing to the relevant subdirectory in `data_paper/`. If you move the data elsewhere, update that variable before running.

By default, each notebook saves the figure as a PDF in the working directory (e.g. `figure1.pdf`). Set `OUTPUT_FIG = None` to skip saving.

---

## Citation

If you use this code or data, please cite the paper:

```
El Guernaoui, O., Li, D., & Boukharfane, R. (under review).
Observations validate LES-derived scaling of vertical-velocity variance
during the afternoon transition of the CBL.
Geophysical Research Letters.
```

> This entry will be updated with the journal DOI upon acceptance.

If you use the LES data, please also cite:

```
El Guernaoui, O., Li, D., & Reuder, J. (2025).
Scaling the vertical-velocity variance during the very late afternoon
transition of the convective boundary layer.
Boundary-Layer Meteorology, 191, 12.
https://doi.org/10.1007/s10546-024-00888-2

El Guernaoui, O., Reuder, J., Li, D., Maronga, B., Bakhoday Paskyabi, M.,
Wolf, T., & Esau, I. (2023).
The departure from mixed-layer similarity during the afternoon decay of
turbulence in the free-convective boundary layer.
Boundary-Layer Meteorology, 188, 259–284.
https://doi.org/10.1007/s10546-023-00786-1
```

---

## License

The code (notebooks) is released under the **MIT License** — see [`LICENSE`](LICENSE).  
The data files are made available under **CC BY 4.0** — reuse is permitted provided the paper above is cited.

---

## Contact

Omar El Guernaoui — omar.elguernaoui-ext@um6p.ma  
Radouan Boukharfane — radouan.boukharfane@um6p.ma  
College of Computing, Mohammed VI Polytechnic University (UM6P), Ben Guerir, Morocco
