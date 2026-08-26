# bhandare-fingerprint-data-and-code
# Bhandare et al. — Fingerprint Ridge Breadth Age Estimation

Data and code accompanying:

> Bhandare, N., Moran, K., Mina, M., Perry, I. & Pozniewski, O.
> "Cross-Validated Neural and Biophysical Models for Pediatric 
> Fingerprint Ridge Breadth Age Estimation with Archaeological 
> Applications." *Scientific Reports* (2026).

## Contents
- `measurements.csv` — Ridge breadth measurements, n=200 children,
  Rhodes Greece. Columns: age, sex, SameAVG, Diff1–Diff5.
- `train_mlp.py` — MLP training and LOO-CV evaluation
- `ode_model.py` — Logistic ODE model
- `pde_model.py` — Fisher-KPP PDE model  
- `mlp_weights.pt` — Trained MLP weights (PyTorch)

## License
Code: MIT License  
Data: CC BY 4.0 — cite the paper above when using this dataset.

## Ethics
Data collected under Rutgers University IRB Pro2023001527 
(Non-Human Subjects Research determination, 10 August 2023).
Only age and sex recorded; no personal identifiers retained.
