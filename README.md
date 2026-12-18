# Croatia Power System Modelling using PyPSA

## Techno-Economic Assessment of Solar PV Integration in Croatia

This project evaluates the impact of increasing solar photovoltaic (PV) penetration on the Croatian electricity system using the **Python for Power System Analysis (PyPSA)** framework.

A simplified national-scale power system model is developed using Croatian electricity demand data and solar generation profiles for Split and Zagreb. Multiple renewable integration scenarios are simulated to assess their impact on generation dispatch, renewable curtailment, and gas fuel cost.

**Data period:** the Croatian hourly demand data available from Open Power System Data covers only 1 January to 30 April 2019 (2,880 hours). All results describe this four-month winter and spring period, not a full year.

The project demonstrates key techniques used in:

* Energy System Modelling
* Renewable Energy Integration Studies
* Optimization-Based Energy Planning
* Energy Transition Assessment

---

# Project Workflow

```text
OPSD Demand Data
        +
Renewables.ninja Solar Profiles
        ↓
Data Cleaning & Processing
        ↓
PyPSA Network Construction
        ↓
Solar Penetration Scenarios
        ↓
Optimization (HiGHS Solver)
        ↓
Dispatch Simulation
        ↓
Gas Fuel Cost & Curtailment Analysis
```

---

# Technologies Used

* Python
* PyPSA
* Pandas
* NumPy
* Matplotlib
* HiGHS Solver
* Jupyter Notebook

---

# Scenario Definition

Three solar deployment scenarios were evaluated. In each, solar capacity is sized so that the solar potential equals a target share of demand over the modelled period (January to April 2019), split equally between Split and Zagreb.

| Scenario   | Sizing Target (share of demand) | Installed Solar Capacity (MW) |
| ---------- | ------------------------------: | ----------------------------: |
| Solar20pct | 20%                             | 2,776                         |
| Solar40pct | 40%                             | 5,552                         |
| Solar60pct | 60%                             | 8,328                         |

The scenario names are sizing targets. The share that solar actually delivers is lower in the larger scenarios, because surplus solar is curtailed (the model has no storage and no exports).

---

# Scenario Results

Modelled period: 1 January to 30 April 2019. Total demand over the period is 5.97 TWh.

| Scenario   | Target (%) | Delivered Solar Share (%) | Solar Energy (MWh) | Curtailment (MWh) | Gas Fuel Cost (M€) | Avg Gas Fuel Cost (€/MWh) |
| ---------- | ---------: | ------------------------: | -----------------: | ----------------: | -----------------: | ------------------------: |
| Solar20pct |         20 |                     19.90 |          1,187,735 |             6,307 |             382.43 |                     64.08 |
| Solar40pct |         40 |                     31.16 |          1,859,944 |           528,140 |             328.66 |                     55.07 |
| Solar60pct |         60 |                     35.50 |          2,118,844 |         1,463,282 |             307.94 |                     51.60 |

The only cost in the model is the fuel cost of the gas generator (80 €/MWh). Solar investment and operating costs are not included, so these figures show how much gas fuel is avoided, not the total cost of the system.

---

# Gas Fuel Cost vs Solar Penetration

![Gas Fuel Cost vs Solar Share](results/figures/cost_vs_solar_share.png)

Gas fuel cost falls as solar share rises, because solar displaces gas at zero marginal cost. This is expected in a model where gas fuel is the only cost, and it says nothing about the investment needed to build the solar capacity.

---

# Generation Mix – 20% Solar Scenario

![Solar20 Generation Mix](results/figures/solar20_generation_mix.png)

At the lowest solar level, solar generation contributes during daylight hours while gas generation covers the rest of the demand. The plot shows the first 72 hours of the period (early January 2019).

---

# Generation Mix – 40% Solar Scenario

![Solar40 Generation Mix](results/figures/solar40_generation_mix.png)

Doubling the capacity reduces reliance on gas further, but a large amount of solar is now curtailed during the middle of the day.

---

# Generation Mix – 60% Solar Scenario

![Solar60 Generation Mix](results/figures/solar60_generation_mix.png)

With the largest capacity, solar supplies the whole demand at midday, and curtailment grows sharply, highlighting the need for flexibility resources.

---

# Key Findings

### Solar Share and Curtailment

Tripling the installed solar capacity (2,776 MW to 8,328 MW) raised the delivered solar share only from 19.9% to 35.5%. Most of the extra solar energy was curtailed, because there is no storage or export to absorb it at midday.

### Gas Fuel Cost

Average gas fuel cost per MWh of demand fell from:

* **64.08 €/MWh** (Solar20pct)
* **55.07 €/MWh** (Solar40pct)
* **51.60 €/MWh** (Solar60pct)

The saving per extra MW of solar shrinks as capacity grows, because more of the output is curtailed. These figures include gas fuel only, not the cost of building solar capacity.

### Curtailment Challenges

| Scenario   | Curtailment (GWh) |
| ---------- | ----------------: |
| Solar20pct |               6.3 |
| Solar40pct |             528.1 |
| Solar60pct |           1,463.3 |

This indicates a growing need for flexibility measures such as:

* Battery Energy Storage Systems (BESS)
* Demand Response
* Grid Reinforcement
* Cross-Border Electricity Trading
* Sector Coupling

---

# Repository Structure

```text
croatia-power-system-modelling-pypsa/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── modelling-pypsa.ipynb
│
├── results/
│   ├── exports/
│   └── figures/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Reproducing the Analysis

Clone the repository:

```bash
git clone https://github.com/Kendivoen/croatia-power-system-modelling-pypsa.git
cd croatia-power-system-modelling-pypsa
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

```bash
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```text
notebooks/modelling-pypsa.ipynb
```

to reproduce all results, figures, and exported outputs.

---

# Model Assumptions and Limitations

This project provides a simplified representation of the Croatian electricity system.

Key simplifications include:

* Single-node national network representation
* No transmission constraints
* No cross-border electricity trading
* No battery storage
* No wind generation
* Simplified gas generator operation
* No unit commitment constraints

* Four months of demand data only (1 January to 30 April 2019), the full extent of the Open Power System Data series for Croatia. Winter and early spring are the weakest solar months, so full-year results would differ.
* The only cost is gas fuel (80 €/MWh). Solar capital and operating costs are not modelled, so cost results show avoided gas fuel, not total system cost.
* Scenario names are sizing targets. The share delivered is lower because surplus solar is curtailed.

The model is therefore intended as an educational and portfolio demonstration rather than a production-grade power system planning model.

Future extensions could include:

* Battery storage integration
* Wind power generation
* Cross-border interconnections
* Demand response
* Carbon pricing
* Multi-node transmission modelling

---

# Author

**Kelvin Nosakhare Eguavoen**

Energy Researcher | Energy Systems Analyst | Renewable Energy Modelling

* PhD Energy Research, Indian Institute of Science (IISc), Bangalore
* MTech Energy Studies, IIT Delhi
* BSc Industrial Physics (First Class Honours), University of Benin

### Areas of Interest

* Energy System Modelling
* Renewable Energy Integration
* Energy Analytics
* Sustainability
* Energy Transition
