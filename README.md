# Virtual Petri Dish: Bacterial Growth & Antibiotic Simulator
INF112 – Group 5

## Purpose
This project simulates a disk diffusion antibiotic test on a virtual petri dish. It compares a control dish (no antibiotic) with a treated dish (antibiotic disk in the center) over 24 hours, so the effect of the bacterium, the antibiotic and the dose can be explored without a real lab experiment.

The user picks:
- Bacterium: E. coli, S. aureus, P. aeruginosa
- Antibiotic: Ciprofloxacin, Ampicillin, Tetracycline
- Dose: Low (25), Medium (60), High (120)

## How it works
- The dish is a 50x50 NumPy grid with a circular mask. Each cell holds a bacterial density.
- Each hour, bacteria grow, spread to neighbouring cells, and in the treated dish are killed where the antibiotic is strong enough.
- Hourly totals are stored in a pandas DataFrame and saved as `simulation_data.csv`.
- Matplotlib draws a 4-panel dashboard, saved as `simulation_results.png`.

## Mathematical model
**Logistic growth** (per cell, per hour):
ΔN = r · N · (1 − N / K)
r = growth rate, K = carrying capacity (100)

**Diffusion / spreading** (4-neighbour finite difference):
N_new = N + D · (N_north + N_south + N_west + N_east − 4N)
The same formula spreads the bacteria (D = spread_rate × 0.1) and the antibiotic (D = diffusion coefficient). Values are kept ≥ 0 and outside the dish are set to 0.

**Antibiotic killing** (only above the MIC):
C_eff = max(0, C − MIC)
k = kill_rate · C_eff / (C_eff + MIC)
deaths = k · N

**Percent killed:**
% killed = (Control − Treated) / Control × 100

**Inhibition radius:** the largest distance from the center where the antibiotic concentration is ≥ MIC.

## Data analysis (pandas)
- `Hourly_Change_Treated` = hourly difference of the treated population (`diff()`).
- Critical hours are filtered where the treated population drops by more than 150 in one hour, or at least 50% are killed.

## Output
- `simulation_data.csv`: Hour, Control_Bacteria, Treated_Bacteria, Percent_Killed, Diffusion_Radius_mm, Hourly_Change_Treated
- `simulation_results.png`:
  1. Control dish heatmap after 24 h
  2. Treated dish heatmap after 24 h (zone of inhibition)
  3. Control vs. treated growth curve
  4. "What-if" comparison of Low, Medium and High doses

## How to run
pip install -r requirements.txt
python virtual_petri_dish.py

Choose a bacterium, antibiotic and dose when asked, or press Enter for the defaults (E. coli, Ciprofloxacin, Medium).

## About the data
All data is synthetic. The growth, spread, diffusion, MIC and kill rate values are illustrative parameters in arbitrary units, not measured lab values. A fixed random seed (42) makes every run reproducible. Results show trends and should not be read as real clinical or lab results.

## Requirements
numpy, pandas, matplotlib
