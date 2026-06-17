# 🇭🇷 Croatia Power System Modelling using PyPSA

## Techno-Economic Assessment of Solar PV Integration in Croatia

This project evaluates the impact of increasing solar photovoltaic (PV) penetration on the Croatian electricity system using the **Python for Power System Analysis (PyPSA)** framework.

A simplified national-scale power system model is developed using Croatian electricity demand data and solar generation profiles for Split and Zagreb. Multiple renewable integration scenarios are simulated to assess their impact on generation dispatch, renewable curtailment, and system cost.

The project demonstrates key techniques used in:

* Energy System Modelling
* Renewable Energy Integration Studies
* Electricity Market Analysis
* Optimization-Based Energy Planning
* Energy Transition Assessment

---

# 📌 Project Workflow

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
Cost & Curtailment Analysis
```

---

# 🛠 Technologies Used

* Python
* PyPSA
* Pandas
* NumPy
* Matplotlib
* HiGHS Solver
* Jupyter Notebook

---

# ⚡ Scenario Definition

Three solar deployment scenarios were evaluated.

| Scenario   | Target Solar Contribution |
| ---------- | ------------------------- |
| Solar20pct | 20%                       |
| Solar40pct | 40%                       |
| Solar60pct | 60%                       |

Solar capacity was scaled using resource profiles from Split and Zagreb to progressively increase renewable penetration within the system.

---

# 📊 Scenario Results

| Scenario   | Solar Share (%) | Solar Energy (MWh) | Curtailment (MWh) | Total Cost (M€) | Avg Cost (€/MWh) |
| ---------- | --------------: | -----------------: | ----------------: | --------------: | ---------------: |
| Solar20pct |           19.84 |          1,146,993 |             9,533 |          370.85 |            64.13 |
| Solar40pct |           30.51 |          1,764,219 |           548,831 |          321.47 |            55.59 |
| Solar60pct |           34.61 |          2,001,091 |         1,468,485 |          302.52 |            52.32 |

---

# 📉 System Cost vs Solar Penetration

![Cost vs Solar Share](results/figures/cost_vs_solar_share.png)

Increasing solar penetration reduced overall system costs by displacing higher-cost gas generation with low-marginal-cost renewable energy.

---

# ☀️ Generation Mix – 20% Solar Scenario

![Solar20 Generation Mix](results/figures/solar20_generation_mix.png)

At moderate solar penetration levels, solar generation contributes significantly during daylight hours while gas generation provides system adequacy during low-solar periods.

---

# ☀️☀️ Generation Mix – 40% Solar Scenario

![Solar40 Generation Mix](results/figures/solar40_generation_mix.png)

Increasing solar deployment further reduces reliance on gas-fired generation while beginning to introduce noticeable renewable curtailment.

---

# ☀️☀️☀️ Generation Mix – 60% Solar Scenario

![Solar60 Generation Mix](results/figures/solar60_generation_mix.png)

At high solar penetration levels, solar generation supplies a substantial portion of electricity demand. However, renewable curtailment increases significantly, highlighting the need for flexibility resources.

---

# 🔍 Key Findings

### Renewable Integration

Increasing solar deployment substantially increased renewable electricity generation and reduced dependence on thermal generation.

### Cost Reduction

Average generation cost decreased from:

* **64.13 €/MWh** (Solar20pct)
* **55.59 €/MWh** (Solar40pct)
* **52.32 €/MWh** (Solar60pct)

demonstrating the economic advantage of low-marginal-cost solar generation.

### Curtailment Challenges

Renewable curtailment increased rapidly with solar deployment.

| Scenario   | Curtailment (GWh) |
| ---------- | ----------------: |
| Solar20pct |               9.5 |
| Solar40pct |             548.8 |
| Solar60pct |            1468.5 |

This indicates a growing need for flexibility measures such as:

* Battery Energy Storage Systems (BESS)
* Demand Response
* Grid Reinforcement
* Cross-Border Electricity Trading
* Sector Coupling

---

# 📁 Repository Structure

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
├── docs/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🚀 Reproducing the Analysis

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

# ⚠️ Model Assumptions and Limitations

This project provides a simplified representation of the Croatian electricity system.

Key simplifications include:

* Single-node national network representation
* No transmission constraints
* No cross-border electricity trading
* No battery storage
* No wind generation
* Simplified gas generator operation
* No unit commitment constraints

The model is therefore intended as an educational and portfolio demonstration rather than a production-grade power system planning model.

Future extensions could include:

* Battery storage integration
* Wind power generation
* Cross-border interconnections
* Demand response
* Carbon pricing
* Multi-node transmission modelling

---

# 👨‍💻 Author

**Kelvin Nosakhare Eguavoen**

Energy Researcher | Energy Systems Analyst | Renewable Energy Modelling

* PhD Energy Research, Indian Institute of Science (IISc), Bangalore
* MTech Energy Studies, IIT Delhi
* BSc Physics (First Class Honours), University of Benin

### Areas of Interest

* Energy System Modelling
* Renewable Energy Integration
* Electricity Market Analysis
* Energy Analytics
* Sustainability
* Energy Transition
