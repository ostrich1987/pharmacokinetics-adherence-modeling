# Pharmacokinetics & Adherence Modeling
(Still stress-testing project and working on adherence trials currently) 


Modular Python/Colab notebooks studying how elimination half-life and missed-dose catch-up rules affect Time-in-Range (TIR), spike risk, and peak exposure.

## Model
Discrete-hour one-compartment exponential decay:

- Concentration update: `C_t = C_{t-1} * e^(-k) + dose_t`
- Decay rate: `k = ln(2) / t_half`


## Structure
- `notebook/01_pharmacokinetics_and_dosing.ipynb` — 7-day deterministic baseline across `6h`, `12h`, and `24h` half-lives.
- `notebook/02_adherence_trials.ipynb` — 30-day Monte Carlo adherence runs (400 trials/mode at 65%, 85%, and 95%), side-by-side boxplots, and `12h` vs. `24h` spike-risk checks *(coming soon)*.

## Key Findings
- **12h half-life:** `skip only` stayed at `0.0%` spike risk (max peak `1.33`), while `double catch-up` jumped to `80.8%` spike risk at 95% adherence and `100.0%` at 65% (max peak `2.13`).
- **24h half-life:** Accumulation drove `100.0%` spike risk across both modes, with `double catch-up` lowering average TIR and pushing average high-exposure time to `208.4h–233.9h` (max peak `2.67`).
- **Takeaway:** Higher average TIR from doubling up can mask tail-risk toxicity.

## Scope & Limitations
Educational applied-math simulation; not clinical advice or patient-specific dosing guidance.

