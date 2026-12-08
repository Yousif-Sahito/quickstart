---
title: "Sampling, Aliasing & Reconstruction Visual Lab"
description: "A local interactive Signals and Systems lab for sampling, aliasing, and signal reconstruction."
summary: "Compare sampling rates and reconstruction methods with plots, error measurements, and CSV exports."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/sampling"
techStack: "Python · Streamlit · NumPy · SciPy · Plotly"
---

## Overview

This local Signals and Systems project demonstrates how sampling rate affects aliasing and reconstruction. It evaluates an analytic signal at sample instants, then reconstructs a curve from those samples; it does not model a physical analog measurement.

## Interactive lab

- Configure sine, cosine, and two-tone signals with amplitude, frequency, and phase controls.
- Compare below-Nyquist, boundary, and above-Nyquist cases.
- Reconstruct samples with zero-order hold, linear, nearest-neighbor, finite-record sinc, or SciPy PCHIP.
- Review RMSE, MAE, maximum absolute error, and central-record RMSE.
- Inspect time plots and FFT results, use presets, and export sample or dense-curve CSV files.

Streamlit provides the local interface, NumPy handles signal and FFT calculations, SciPy provides PCHIP, and Plotly enables interactive charts. The numerical modules are separate from the UI.

## Verification and limitations

The README reports 60 passing tests as of November 19, 2026, along with successful compilation, lint, formatting, and app-import checks. It also says real-browser interactions still need manual verification. No browser-rendered screenshots are included.

The project is software-only: it does not implement a real ADC, anti-alias filter, streaming capture, or hardware acquisition. Reconstruction methods have documented edge and aliasing limitations.
