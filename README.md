# Madison Municipal Rooftop Solar Optimization

**Mixed-Integer Programming for Sustainable Municipal Energy Investment**

A Python-based optimization project exploring how the City of Madison, Wisconsin, can prioritize rooftop solar investments across municipal buildings while balancing financial, operational, and neighborhood equity considerations.

Developed using **Python, Pyomo, and the CBC optimization solver**, this project formulates a mixed-integer linear programming (MILP) model to determine which buildings should receive solar installations, how much capacity to install, and whether projects should be scheduled for 2027 or 2028.

## Project Overview

The City of Madison aims to achieve 100% renewable energy for city operations by 2030. However, installing solar across municipal facilities requires substantial capital investment and installation resources.

This project examines a two-year solar investment strategy across 20 simulated municipal buildings.

**Research question:** How can a limited municipal solar budget be allocated across buildings and installation years to maximize annual electricity bill savings?

## Project Objectives

- Maximize annual electricity bill savings across selected municipal buildings.
- Allocate a $1.85 million capital budget across two installation years.
- Account for annual installation capacity of 500 kW per year.
- Incorporate a modeled 30% tax-credit assumption for qualifying 2027 installations.
- Require at least three installations in designated priority neighborhoods.
- Evaluate the effects of alternative budgets, incentive assumptions, and installation capacity.

## Methodology

### 1. Data Generation

Created a dataset of 20 simulated municipal buildings across five facility types:

- Libraries (5)
- Fire stations (5)
- Community centers (4)
- City offices (3)
- Maintenance garages (3)

Building floor areas and usable roof sizes were randomly generated within predefined ranges using a fixed random seed of 42.

Annual electricity consumption was estimated using building-type electricity intensity benchmarks from the U.S. Energy Information Administration's 2018 Commercial Buildings Energy Consumption Survey (CBECS).

**Data limitation:** Building-level electricity consumption, roof measurements, and priority-neighborhood classifications are simulated rather than actual City of Madison records.

### 2. Optimization Model

Formulated a mixed-integer linear programming model using Pyomo and the CBC solver.

**Decision variables**

- Binary variable (`build`): Determines whether a building receives a solar installation in a given year.
- Continuous variable (`size_kw`): Determines the solar installation capacity in kilowatts.

**Objective function**

Maximize total annual electricity bill savings:

\[
\max \sum_{i,t} Value_i \times Size_{i,t}
\]

Annual savings per kW are calculated using estimated solar generation of 1,200 kWh per kW per year and the applicable building electricity rate.

**Key constraints**

| Constraint | Requirement |
|---|---|
| Capital budget | Total project spending cannot exceed the available budget. |
| Installation capacity | Maximum 500 kW installed annually. |
| Neighborhood equity | At least 3 priority-neighborhood installations. |
| Building eligibility | Each building can receive solar only once. |
| Maximum system size | Capacity cannot exceed usable roof potential or estimated electricity demand. |
| Minimum project size | Each selected installation must be at least 15 kW. |

### 3. Scenario Analysis

Evaluated alternative investment conditions by varying:

- Capital budgets.
- Availability of the modeled 2027 tax credit.
- Annual installation capacity.
- Neighborhood equity requirements.

Compared the optimization results with a simple greedy ranking benchmark based on estimated savings relative to installation costs.

## Key Results

Under the baseline simulated scenario:

| Metric | Result |
|---|---:|
| Capital budget | $1.85 million |
| Selected buildings | 7 |
| Total solar capacity | 953 kW |
| Annual electricity bill savings | $108,899 |
| Estimated simple payback | 17 years |

**Additional findings:**

- The optimized model generated approximately $330 more in annual savings than the simple ranking benchmark.
- Removing the modeled tax credit reduced annual savings to approximately $92,600.
- Increasing annual installation capacity to 750 kW increased annual savings to approximately $117,300.
- Budget sensitivity analysis showed diminishing returns once the two-year installation capacity became the limiting resource.

All results are based on simulated building-level data and the project's financial and operational assumptions.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data generation and model implementation |
| Pyomo | Mathematical optimization |
| CBC | Mixed-integer optimization solver |
| Pandas | Data manipulation and analysis |
| Matplotlib | Scenario visualization |
| Jupyter Notebook | Model development and documentation |

## Repository Structure

```text
madison-solar-optimization/
│
├── README.md
│
├── notebook/
│   └── madison_solar_mip.ipynb
│
└── presentation/
    └── Madison_Solar_Final_Project.pptx
```

### Project Files

- **Notebook:** Contains simulated data generation, optimization formulation, model execution, baseline results, and budget sensitivity analysis.
- **Presentation:** Explains the planning problem, mathematical formulation, assumptions, optimization results, scenario comparisons, and recommendations.

## Running the Project

**Requirements:**
- Python 3
- Jupyter Notebook
- Pyomo
- Pandas
- Matplotlib
- CBC optimization solver

Install the Python dependencies:

```bash
pip install pyomo pandas matplotlib jupyter
```

Install the CBC solver separately. For Google Colab, the notebook includes the following setup commands:

```python
!pip install -q pyomo
!apt-get install -y -qq coinor-cbc
```

Open and run `notebook/madison_solar_mip.ipynb` to generate the simulated building dataset, solve the optimization model, and evaluate alternative investment scenarios.

## Limitations and Future Improvements

The current model is a planning prototype and relies on simulated building-level information and estimated project costs.

Potential improvements include:

- Replacing simulated building data with actual municipal utility bills and roof measurements.
- Incorporating site-specific solar generation estimates using NREL PVWatts.
- Validating installation costs against contractor bids.
- Accounting for roof age, structural conditions, and existing solar installations.
- Incorporating maintenance, panel degradation, and battery storage costs.
- Modeling demand charges and detailed utility tariffs.
- Evaluating lifetime project economics using discounted cash flows.

## References

- U.S. Energy Information Administration (EIA) – 2018 Commercial Buildings Energy Consumption Survey.
- Madison Gas and Electric (MGE) – Electricity rate schedules used in the model.
- Solar Energy Industries Association (SEIA) – Federal solar incentive background.
- City of Madison – Municipal sustainability and renewable energy goals.

## Author

**Sasha Patil**  
University of Wisconsin–Madison  
GB 730 – Optimization Project
