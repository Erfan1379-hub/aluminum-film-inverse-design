# Autonomous Inverse Design of Aluminum Thin Films via FiLM-Conditioned Spectral Networks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.xxxxxxx.svg)](https://doi.org/10.5281/zenodo.xxxxxxx)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains the official implementation for the predictive modeling and inverse design of single-layer aluminum mirrors. It replaces traditional multi-layer perceptrons (MLPs) with a **FiLM-conditioned Coordinate Spectral Network**, integrating physically motivated loss functions to account for thin-film thickness resonance and Debye-Waller scattering (surface roughness).

## Authors and Affiliation
* **Erfan Ghapanvari**
* **Supervisor:** Dr. Mostafa Salahshoor
* **Institution:** Department of Physics (Optics and Laser), Iran University of Science and Technology (IUST)

## Key Features
* **FiLM-Conditioned Neural Architecture:** Maps physical conditioning vectors (thickness, roughness) into per-block shift-and-scale modulations, enabling stable and high-capacity spectral generation across 801 wavelengths (400-1200 nm).
* **Metal-Aware Loss Function:** Incorporates a custom loss function tailored for metallic mirrors, emphasizing blue-side scattering effects via a $1/\lambda^2$ weighting, alongside smoothness (first-difference) and broadband level matching:
  $$ L = w_{mse}MSE + w_{slope}L_{slope} + w_{blue}L_{blue} + w_{level}L_{level} $$
* **Robust Physics Engine:** Utilizes the Macleod characteristic-matrix method (TMM) with robust phase clamping for opaque layers, enabling strict physics-verified surrogate optimization.
* **Publication-Grade Visualizations:** Automated generation of contour maps, polarization dependencies, and surrogate-vs-physics spectrum validations.

## Installation
Ensure you have Python 3.8+ installed. Install the dependencies using:

```bash
pip install -r requirements.txt