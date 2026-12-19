# Multi-Mode Resonance & FRF Visualizer

A Python tool that computes the Frequency Response Function (**FRF**) of multi-mode dynamic systems and visualizes resonance behavior across damping ratios using a 3D surface plot and a 2D swept response curve.

## Features

- **Multi-Mode FRF Calculation (`compute_frf`):** Computes dynamic amplification across sweep frequencies for multiple natural frequencies ($f_n$), damping ratios ($\zeta$), and modal gains.
- **Frequency–Damping Surface (`compute_damping_surface`):** Generates a response magnitude surface across a mesh of excitation frequencies and damping ratios.
- **Dominant Mode Detection (`find_dominant_modes`):** Uses `scipy.signal.find_peaks` to locate resonance peaks above a configurable prominence threshold.
- **Dual-Panel Dashboard (`plot_resonance_dashboard`):** Renders a dark-themed figure featuring a **3D Mode & Damping Landscape** on the left and a **Swept Response** profile with annotated peak modes on the right.

## Requirements

- Python 3.9+
- `numpy`
- `matplotlib`
- `scipy`

Install the dependencies with:

```bash
pip install numpy matplotlib scipy
```

## Usage

After removing the stray text on the first line of `compute_frf`, run the script directly:

```bash
python main.py
```

### Default Simulation Parameters (`main`)

In the default run:
- **Frequency range:** `5.0 Hz` – `120.0 Hz` (`2301` points)
- **Natural frequencies (`natural_freqs_hz`):** `[24.5, 68.0, 104.0]` Hz
- **Damping ratios (`damping_ratios`):** `[0.025, 0.018, 0.015]`
- **Modal gains (`modal_gains`):** `[1.0, 0.55, 0.30]`
- **Measurement noise:** Adds Gaussian noise (`sigma = 0.012`) using `np.random.default_rng(42)`, clipped at `0.0`.

## Function Overview

| Function | Description |
| :--- | :--- |
| `compute_frf(frequencies_hz, natural_freqs_hz, damping_ratios, modal_gains)` | Computes and sums dynamic amplification across modes using $r = f / f_n$. |
| `compute_damping_surface(frequencies_hz, damping_grid, natural_freqs_hz, modal_gains)` | Evaluates a 2D response surface across frequency and damping ratio grids. |
| `find_dominant_modes(frequencies_hz, response, min_prominence_frac=0.05)` | Returns indices of dominant resonance peaks relative to the peak response. |
| `plot_resonance_dashboard(frequencies_hz, response, peaks, natural_freqs_hz, modal_gains)` | Plots the 3D surface and 2D FRF peak-annotated dashboard. |

## License

This project is licensed under the [MIT License](LICENSE).
