# Humanitarian Food Aid Optimization Under Demand Uncertainty

Noah Ben Moussa | NYU Tandon School of Engineering | December 2026

Course project for Applied Research in Discrete Optimization (IE-GY 9113).

This project investigates how uncertainty in demand affects food procurement and distribution in humanitarian supply chains. Using a Syrian food assistance case, it compares single-cut and multi-cut Benders decomposition with the extensive form of a two-stage stochastic optimization model and examines the value of planning for uncertain demand.

## Code and results

The Jupyter notebook contains the models, computational experiments and sensitivity analysis. The datasets, numerical results and figures are included in the repository.

To reproduce the experiments, install the dependencies in `requirements.txt`, keep the input datasets alongside the notebook (or upload them to Colab), and run the cells in order using your own Gurobi license.

## References

- Peters et al. (2021). [The Nutritious Supply Chain: Optimizing Humanitarian Food Assistance](https://doi.org/10.1287/ijoo.2019.0047).
- de Moor et al. (2024). [A Robust Approach to Food Aid Supply Chains](https://doi.org/10.1016/j.ejor.2024.04.034).
- daniquedemoor (2023). [WFP Syrian case dataset](https://doi.org/10.5281/zenodo.8091487). The workbook has been cleaned and adapted for this project.
- Machefer et al. (2025). [Harmonized Food Insecurity Dataset (HFID)](https://doi.org/10.5281/zenodo.15017473). The CSV is a Syrian subset adapted from the original data ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

This is an independent academic project, not an official WFP model.
