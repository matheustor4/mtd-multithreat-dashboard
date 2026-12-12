# Time-Based MTD Multi-Threat Risk Assessment Dashboard

Interactive open-science companion dashboard and numerical evaluation datasets for evaluating fixed time-based Moving Target Defense (MTD) schedules under simultaneous **persistent** (five-stage Cyber Kill Chain across four diverse variants) and **non-persistent** (four-phase Erlang IFR) threats over a 720-hour (one-month) operational horizon.

**Live Dashboard:** https://matheustor4.github.io/mtd-multithreat-dashboard/
- Direct link — **Coupled Model Validation Audit (`k = 1`)**: https://matheustor4.github.io/mtd-multithreat-dashboard/#coupled-validation
- Direct link — **Analytical Baseline Appendix**: https://matheustor4.github.io/mtd-multithreat-dashboard/#baseline-appendix

## Interactive Modules

1. **Transient Evolution Explorer (Numerical CTMC):** Interactive curves for `PAS-NP`, `PAS-P`, `PAS_sys` (global system compromise), and `Elusiveness` across fixed MTD intervals (`15m`, `30m`, `45m`, `60m`) versus the undefended baseline, with optional overlay of closed-form analytical baseline expressions.
2. **Unified Sizing & Downtime Return (`PE_H^AUC` & `Eff_sys`):** Real-time sliders for persistent threat priority weight (`w_P`), mission horizon (`H` from 24 h to 720 h), and minimum protection target (`tau`), applying the two-step schedule selection rule alongside SPN-integrated downtime (`DT_sys`), effective safe operating time (`Eff_sys`), and horizon-truncated marginal returns, with CSV export.
3. **Latent Foothold Explorer:** Stacked state-space partition (`Clean`, `Latent Foothold`, `Compromised`) and transient latent foothold wave `P_FH(t)` with conditional foothold risk `P(FH | S)` at any hour `t` in `[1, 720]`.
4. **Parameter & Structural Sensitivity Analysis (`30m`, `t = 720 h`):** Interactive one-at-a-time (`±50%`) tornado charts ranked by the Sensitivity Index (`SI`) across security and downtime metrics, paired with Erlang-`k` (`k = 1, 5, 10, 20, 40`) phase-convergence curves.
5. **Coupled vs. Disjoint Model Validation Audit (`#coupled-validation`):** Full 721-point verification comparing the integrated three-submodel SPN (`CombinedModel-SA-k-1.txt`) against the disjoint models (`P-SA-k-1.txt`, `NP-SA-k-1.txt`) under worst-case exponential clock variance (`k = 1`, `30m`), confirming Eqs. (4) and (7) within `0.0109 pp` and `0.027%` (`0.75 s/month`).
6. **Analytical Baseline Appendix (`#baseline-appendix`):** Complete closed-form phase-type expressions (Erlang-4, exponential survival, five-stage hypoexponential Laplace transform and partial-fraction inversion, and system union) verified point-by-point against Mercury uniformization (`max |diff.| <= 3.49e-6`).
7. **Raw Mercury Datasets Hub (`#mod5`):** Filterable repository for downloading all **37 raw Mercury CTMC uniformization outputs** individually or as a single archive (`data/mtd_mercury_raw_datasets.zip`).

## Raw Dataset Schema

All 37 `.txt` files inside `data/` were generated via numerical CTMC transient uniformization in the **Mercury** dependability environment (`t = 0` to `720 h`, step `1 h`, 721 points per trajectory):

- **Main Schedules (10 files):** `P-{Baseline,60min,45min,30min,15min}.txt` and `NP-{Baseline,60min,45min,30min,15min}.txt`.
- **OAT Parameter Sensitivity at 30m (16 files):** `±50%` perturbations of `Recon_V`, `Exploit_V`, `Exfil_V`, `Infect_V`, `Search_V`, `MTD_Downtime`, `Atk_Prog`, and `Downtime_MTD_NP`.
- **Erlang-k Structural Convergence at 30m (10 files):** `P-SA-k-{1,5,10,20,40}.txt` and `NP-SA-k-{1,5,10,20,40}.txt`.
- **Coupled Three-Submodel Validation at 30m (1 file):** `CombinedModel-SA-k-1.txt` (fully integrated P + NP + Erlang-1 clock verifying Eqs. (4) and (7)).

## Running Locally

Because all pre-processed series are bundled in `data/dashboard_data.js`, simply clone or download this repository and open `index.html` in any modern browser (no local web server required).

## License

This artifact is released under the [MIT License](LICENSE).
