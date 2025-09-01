# Acoustics Mini‑Portfolio

This folder contains two ready‑to‑run notebooks tailored to the WS Audiology Hardware (EAD, Acoustic Simulation) internship:

1. **pinn_wave_1d.ipynb** — Physics‑Informed Neural Network for the 1D wave equation (PyTorch, CPU‑friendly).  
2. **helmholtz_tube.ipynb** — Analytic acoustics modes for a 1D tube and 2D rectangular cavity; includes an optional overlay with measured FFT peaks.

## How to Run
- **Recommended:** Python 3.10+
- Open each notebook and run the first cell. It will install missing packages.
- For `pinn_wave_1d.ipynb`, training defaults to ~2000 epochs on CPU and should finish quickly. Increase `EPOCHS` for higher accuracy.

## Files
- `pinn_wave_1d.ipynb`
- `helmholtz_tube.ipynb`
- `requirements.txt` (optional)
