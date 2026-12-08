---
title: "Real-Time Audio Spectrum Analyzer"
description: "An offline native desktop app for microphone capture, waveform and spectrum analysis, and exports."
summary: "Explore audio waveforms, FFT results, and spectrograms with a PySide6 desktop interface."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/Real-Time-Audio-Spectrum-Analyzer"
techStack: "Python · PySide6 · PyQtGraph · NumPy · SciPy · sounddevice"
---

## Overview

SpectrumLab is an offline desktop application for audio analysis. It supports actual mono microphone capture and a separate Synthetic Demo mode; the README explicitly identifies the latter as simulated audio.

## Analysis and exports

- View waveform and FFT plots, strongest-bin, RMS, peak, resolution, and Nyquist indicators.
- Apply streaming filters and inspect a short spectrogram.
- Record mono PCM16 WAV through an explicit recording action.
- Export CSV data and labeled plot images.

The README states that capture begins only after the user starts it. The application does not implement networking, telemetry, automatic audio saving, or audio playback.

## Verification status

The repository README says runtime acceptance is not yet verified: the full test suite could not be collected because required dependencies were unavailable in that environment. Real microphone capture, GUI rendering, and packaged execution remain unverified. The README also states that no fabricated screenshot is included.
