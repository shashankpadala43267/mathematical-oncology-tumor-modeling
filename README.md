# Computational Modeling of Tumor Growth, Treatment Dynamics, and Drug Resistance

**Independent Computational Oncology Research Project | November 2026**

## Project Overview

This independent computational research project investigates tumor growth, treatment dynamics, and drug resistance using ordinary differential equations, numerical methods, and Python-based simulations.

The project explores how mathematical modeling can help explain tumor population dynamics, investigate theoretical treatment strategies, and generate hypotheses about cancer progression.

## Research Question

How do mathematical growth assumptions, treatment intensity, treatment duration, and drug resistance influence simulated tumor population dynamics?

## Research Objectives

- Compare exponential, logistic, and Gompertz tumor growth models.
- Investigate numerical accuracy using Euler's method.
- Compare analytical and numerical solutions.
- Analyze the effects of different drug kill rates.
- Compare continuous and intermittent treatment schedules.
- Evaluate 900 combinations of treatment intensity and duration.
- Conduct parameter sensitivity analyses.
- Model competition between drug-sensitive and drug-resistant tumor populations.
- 
- ## Key Findings

- **Tumor Growth:** Increasing the exponential growth
  rate from 0.2 to 0.4 per day reduced the modeled
  doubling time from 3.47 to 1.73 days.

- **Growth Model Comparison:** Logistic and Gompertz
  models reached maximum absolute growth rates at
  population sizes of 500 and approximately 368 units,
  respectively, with a carrying capacity of 1,000 units.

- **Treatment Intensity:** Increasing the drug kill rate
  from 0.1 to 0.5 per day reduced the day-40 modeled
  tumor population from 473.92 to 0.71 units, a
  difference of approximately 99.85%. However, the
  population recovered to 991.5 units by day 100.

- **Treatment Scheduling:** Continuous treatment
  achieved a lower minimum population than intermittent
  treatment (4.8 versus 36.8 units). However, neither
  schedule maintained substantial suppression through
  day 100.

- **Parameter Sensitivity:** A parameter sweep evaluated
  900 combinations of treatment intensity and duration
  to investigate their effects on final tumor burden.

- **Drug Resistance:** The proportion of pre-existing
  resistant cells increased from 1% to 99.93% of the
  modeled tumor population. The total population
  recovered to 988.04 units by day 100.

These results illustrate the distinction between
short-term tumor reduction and long-term tumor control
within simplified mathematical models.

All populations are expressed in arbitrary units.
The simulations use hypothetical parameters and have
not been experimentally or clinically validated.

These mathematical findings illustrate how model assumptions and numerical methods influence computational predictions.
## Selected Research Visualizations

### 1. Treatment Scheduling

![Treatment Scheduling](./treatment_scheduling.png)

Comparison of continuous and intermittent treatment
schedules and subsequent tumor regrowth.

### 2. Treatment Parameter Sensitivity

![Treatment Heatmap](./treatment_heatmap.png)

Analysis of 900 combinations of treatment intensity
and duration.

### 3. Drug Resistance Dynamics

![Drug Resistance](./drug_resistance.png)

Simulation of drug-sensitive and drug-resistant
tumor population dynamics.

## Treatment and Drug Resistance Analysis

- A computational parameter sweep evaluated 900 combinations of treatment intensity and duration.
- Continuous and intermittent treatment schedules were compared to investigate the effects of treatment timing.
- A two-population model was implemented to investigate competition between drug-sensitive and drug-resistant tumor cells.

## Mathematical and Computational Methods

- Ordinary differential equations (ODEs)
- Exponential, logistic, and Gompertz growth models
- Euler's numerical integration method
- Analytical and numerical solution comparisons
- Parameter sensitivity analysis
- Treatment scheduling simulations
- Two-population competition modeling
- Scientific data visualization

## Technologies Used

- Python
- NumPy
- SciPy
- Matplotlib
- Google Colab
- Jupyter Notebook

## Repository Contents

| File | Description |
|---|---|
| [Computational Notebook](./tumor_growth_models.ipynb) | Complete computational notebook containing models, simulations, and visualizations. |
| [Python Source Code](./tumor_growth_models.py) | Python implementation of mathematical models and simulations. |
| [Research Report](./research_report.pdf..docx) | Research methodology, results, figures, discussion, limitations, and references. |
| [Project Dependencies](./requirements.txt) | Required Python libraries. |
| [License](./LICENSE) | Project license. |
## Research Report

The complete research report documents the mathematical foundations, computational methodology, simulation results, scientific interpretation, limitations, and future research directions.

**[Download the Complete Research Report (Word Document)](./research_report.pdf..docx)**

## Reproducing the Project

### Option 1: Google Colab

1. Download `tumor_growth_models.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook.
4. Execute the cells in order.

### Option 2: Local Python Environment

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Run the Python source file:

```bash
python tumor_growth_models.py
```

## Limitations

- Model parameters are hypothetical rather than calibrated using experimental or clinical tumor data.
- The mathematical models simplify the biological complexity and heterogeneity of real tumors.
- Treatment effects are represented through simplified mathematical assumptions.
- Numerical results depend on parameter selection and numerical integration settings.
- The simulations have not been experimentally or clinically validated.

This project is intended for educational and exploratory scientific research purposes. It does not provide clinically validated predictions or medical treatment recommendations.

## Future Research Directions

- Calibrate mathematical models using publicly available experimental tumor growth data.
- Investigate parameter uncertainty and its influence on model predictions.
- Compare treatment schedules under equivalent cumulative drug exposure.
- Explore more complex models of tumor heterogeneity and drug resistance.
- Investigate adaptive treatment strategies.
- Evaluate computational predictions against independent biological datasets.

## Acknowledgments and AI Assistance Disclosure

AI assistance was used to support code development, scientific explanations, project organization, and manuscript preparation.

## Author

**Shashank Padala**

Steinbrenner High School

Independent Computational Oncology Research Project

November 2026

## License

See the [LICENSE](./LICENSE) file for licensing information. - Mit License 
