# OBS Parameter Analysis — Clustering & Dimensionality Reduction Extension

## Project Extension (UFRO, 2026)

This repository is a fork and technical extension of the original thesis *"OBS Parameter Analysis"* (paranal-sw/collaborations-2025-ufro-thesis). Developed within the framework of the course Diseño de Proyecto en Ingeniería Matemática at Universidad de La Frontera (June – July 2026), this work focuses on improving the scientific data analysis pipeline of the [Parlogs-observations](https://huggingface.co/datasets/Paranal/parlogs-observations) dataset through:

- *Dimensionality Reduction:* Implementation and tuning of *UMAP* (Uniform Manifold Approximation and Projection) to preserve local and global topological structures in high-dimensional observation logs.
- *Density-Based Clustering:* Optimization of *HDBSCAN* clustering algorithms for robust pattern identification and noise handling.

*Extension Authors:*
- Matías Montecinos Maldonado (Universidad de La Frontera)
- Pablo Ibarra Reyes (Universidad de La Frontera)

---

## Original Thesis Description

The base repository contains the development of the thesis "OBS Parameter Analysis" for the Mathematical Engineering degree at Universidad de La Frontera (Chile), focused on analyzing OBS parameters from the ESO Paranal Observatory logs.

- *Original Thesis Author:* Valentina Osses
- *Advisor:* Andrés Ávila (UFRO)
- *Co-Advisor:* Juan Pablo Gil (ESO)

## Repository Structure

1. *reports/*: Notebooks with partial results, UMAP/HDBSCAN evaluations, and visual analysis meant to be discussed with advisors.
2. *sandbox/*: Experiments, parameter sweeps, and tests performed during development.

## Installation

It is advisable to create a virtual environment before installing dependencies:

```bash
git clone [https://github.com/PIbarraR/collaborations-2025-ufro-thesis.git](https://github.com/PIbarraR/collaborations-2025-ufro-thesis.git)
cd collaborations-2025-ufro-thesis

# Create and activate the virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use venv\Scripts\activate

# Install dependencies
python -m pip install -r requirements.txt
