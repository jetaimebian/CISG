# CISG: reference implementation

Source files associated with “CISG: A Continuous-Increment Structured Gaussian Model for Joint Probabilistic Forecasting of Unmanned Aerial Vehicle Angular Rates.”

This repository contains a source-only snapshot of model, baseline, preprocessing, evaluation and plotting code. It does not include the manuscript, raw logs, trained weights, per-origin predictions, or derived results tables. Some scripts expect the original project layout, external inputs and the original Windows/CUDA environment. End-to-end reproduction from this snapshot alone has not been verified.

The original NeuroBEM data are available from the University of Zurich: https://rpg.ifi.uzh.ch/NeuroBEM.html . Refer to the provider's terms for those data.

The main model and historical geometry are under src/E45_A2_0_CORRELATION_PRECONDITIONER_IMPLEMENTATION/. Baseline modules are under outputs/E45_A0_ALGORITHM_BASELINE_IMPLEMENTATION/taska/. Paths and recorded dependency versions are preserved for traceability. Third-party dependencies are not bundled and retain their upstream terms.
