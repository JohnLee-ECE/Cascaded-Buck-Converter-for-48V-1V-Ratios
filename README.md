# Cascaded Buck Converter for 48V-to-1V Ratios

## Overview
This project investigates the optimization of a cascaded buck converter operating under extreme step-down voltage ratios (**48V–12V–1V**) by introducing a resonant unit. 

For the detailed theoretical analysis, circuit topology, design parameters, and simulation results, please refer to the full IEEE-format report: **[Final_Li.pdf](./Final_Li.pdf)**.

## Repository Contents
* `buck_cascade.slx` — Baseline Simulink model of the 48V-to-1V cascaded buck converter.
* `buck_cascade_resonant.slx` — Optimized Simulink model incorporating the resonant unit.
* `Final_Li.pdf` — Complete project report (IEEE format) covering the overview, methodology, and performance comparison.

## Requirements
* **MATLAB / Simulink:** R2025b

## Usage
1. Clone or download this repository.
2. Open MATLAB **R2025b**.
3. Open `buck_cascade.slx` or `buck_cascade_resonant.slx` in Simulink and click **Run** to view the simulation waveforms.
