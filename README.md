# Computational Modeling of Tumor Growth, Treatment Dynamics, and Drug Resistance
# Computational Modeling of Tumor Growth, Treatment Dynamics, and Drug Resistance

**Independent Computational Oncology Research Project | November 2026**

## Project Overview

This independent computational research project investigates tumor growth, treatment dynamics, and drug resistance through ordinary differential equations, numerical methods, and Python-based simulations.

The project explores how mathematical models can help researchers understand tumor population dynamics, investigate theoretical treatment strategies, and generate hypotheses about cancer progression.

## Research Question

How do mathematical growth assumptions, treatment intensity, treatment duration, and drug resistance influence simulated tumor population dynamics?

## Research Objectives

- Compare exponential, logistic, and Gompertz tumor growth models.
- Investigate numerical accuracy using Euler's method.
- Compare numerical and analytical solutions.
- Analyze the effects of different drug kill rates.
- Compare continuous and intermittent treatment schedules.
- Evaluate 900 combinations of treatment intensity and duration.
- Conduct parameter sensitivity analyses.
- Model competition between drug-sensitive and drug-resistant tumor populations.

## Key Findings

### Tumor Growth Dynamics

Exponential growth predicts unrestricted population growth, whereas logistic and Gompertz models incorporate growth limitations through a carrying capacity.

### Maximum Growth Rates

The logistic model predicts maximum absolute tumor growth at 50% of carrying capacity, whereas the Gompertz model predicts maximum absolute growth at approximately 36.8% of carrying capacity.

This mathematical difference illustrates how model selection can influence predictions about tumor growth dynamics.

### Numerical Accuracy

Euler's method was used to approximate solutions to tumor growth equations and investigate how numerical accuracy depends on the selected time step.

### Treatment Parameter Sensitivity

A computational parameter sweep evaluated 900 combinations of treatment intensity and duration to investigate their effects on simulated tumor populations.

### Treatment Scheduling

Continuous and intermittent treatment schedules were compared to investigate the relationship between treatment timing and modeled tumor population dynamics.

### Drug Resistance

A two-population mathematical model was implemented to investigate competition between drug-sensitive and drug-resistant tumor cells under simulated treatment conditions.

All findings are theoretical and dependent on the selected mathematical assumptions and parameters.

## Mathematical and Computational Methods

- Ordinary differential equations (ODEs)
- Exponential growth models
- Logistic growth models
- Gompertz growth models
- Euler's numerical integration method
- Analytical and numerical solution comparisons
- Parameter sensitivity analysis
- Treatment scheduling simulations
- Two-population competition models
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
| [Computational Notebook](./Mathematical_modeling_project-final.ipynb) | Complete computational notebook containing mathematical models, simulations, and visualizations. |
| [Python Source Code](./mathematical_modeling_project-final.py) | Python implementation of tumor growth and treatment models. |
| [Research Report](./research_report.pdf) | Complete research report containing methodology, results, figures, discussion, limitations, and references. |
| [License](./LICENSE) | MIT License. |

## Research Report

The complete research report presents the mathematical foundations, computational methodology, simulation results, scientific interpretation, limitations, and potential future research directions.

**[View the Complete Research Report (PDF)](./research_report.pdf)**

## Reproducing the Project

### Option 1: Google Colab

1. Download the computational notebook from this repository.
2. Open Google Colab at https://colab.research.google.com/
3. Upload `Mathematical_modeling_project-final.ipynb`.
4. Execute the notebook cells in order.

### Option 2: Local Python Environment

Install the required Python libraries:

```bash
pip install numpy scipy matplotlib
```

Run the Python source code:

```bash
python mathematical_modeling_project-final.py
```

## Limitations

- Model parameters are hypothetical rather than calibrated using experimental or clinical tumor data.
- The mathematical models simplify the biological complexity of real tumors.
- Treatment effects are represented using simplified mathematical assumptions.
- Numerical results depend on parameter selection and numerical integration settings.
- The simulations have not been experimentally or clinically validated.

This project is intended for educational and exploratory scientific research purposes. It does not provide clinically validated predictions or medical treatment recommendations.

## Future Research Directions

- Calibrate mathematical models using publicly available experimental tumor growth data.
- Investigate parameter uncertainty and its influence on model predictions.
- Compare treatment schedules under equivalent cumulative drug exposure.
- Explore more complex models of tumor heterogeneity and drug resistance.
- Investigate adaptive treatment strategies.
- Validate computational predictions using independent biological datasets.

## Acknowledgments and AI Assistance Disclosure

AI assistance was used to support code development, scientific explanations, project organization, and manuscript preparation.

## Author

**Shashank Padala**

Steinbrenner High School

Independent Computational Oncology Research Project

November 2026

## License

This project is distributed under the MIT License. See the [LICENSE](./LICENSE) file for additional information.
