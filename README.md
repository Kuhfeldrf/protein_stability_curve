# Protein Stability Curves

An interactive teaching tool for protein thermodynamics. Students work through a six-step guided lesson on the protein stability curve (ΔG of unfolding versus temperature), predicting each answer before revealing it, while a live model responds.

**Live page:** https://kuhfeldrf.github.io/protein_stability_curve/

## How it is organized

The page follows the class worksheet. Each question sets up the curve, labels what the question asks about and shows the math on the graph, with a quick self-check and the answer key.

1. **Read the curve:** label Tc, Ts, Tm and ΔGmax one at a time; show the tangent (slope = −ΔS) to see why the peak is at Ts, not Tm.
2. **Predict → observe → explain:** compare protein A with protein B (same Tm and ΔHm, ΔCp × 1.5) at 25 °C; watch ΔG rise then fall while cooling from Tm to Tc.
3. **Calculate the folding equilibrium:** step through ΔG, Ku and fu at 25 °C with the numbers substituted live, each step pointing to where it appears (curve height, readouts, molecules); check your own answers.
4. **Apply your understanding:** lower the curve by 8 kJ/mol and see Tm fall, Tc rise and Ku grow about 22-fold at 37 °C.
5. **Extension:** why proteins unfold at both extremes (enthalpy-driven cold denaturation, entropy-driven heat denaturation).

Keyboard: ← and → change questions; L toggles the landmark labels.

## Model

Two-state unfolding N ⇌ U with temperature-independent ΔCp:

ΔG(T) = ΔHm(1 − T/Tm) + ΔCp[(T − Tm) − T·ln(T/Tm)]

Default inputs match the worksheet and class spreadsheet: Tm = 88.5 °C, ΔHm = 435 kJ/mol, ΔCp = 7.32 kJ/(mol·K). The page converts °C to K with 273.15, as the worksheet does.

## Running it

`index.html` is a single self-contained file. Open it in a browser, or serve the repository with GitHub Pages.
