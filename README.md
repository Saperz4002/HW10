# HW10 · Scattering from a Graded Debye Dielectric

This project extends the [HW9 one-dimensional Yee FDTD solver](https://github.com/Saperz4002/HW_9) from a uniform slab to a dielectric whose permittivity and conductivity vary smoothly in space.

The notebook calculates the reflection, transmission, and absorption coefficients ($R$, $T$, and $A$) at normal incidence from **1 MHz to 2 GHz**, in 1 MHz increments, for Gaussian profiles with $\gamma = 0.1$ and $0.2\,\mathrm{m}^2$.

## Run the notebook

Install the dependencies, open [HW10_FDTD.ipynb](HW10_FDTD.ipynb), and run all cells.

```sh
python -m pip install numpy scipy matplotlib notebook
python -m notebook
