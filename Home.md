# Welcome to the Switch-Colombia wiki!

**Switch-Colombia** is an open-source power-system planning model tailored to Colombia. It adapts the Switch 2.0 framework to the country's grid topology, demand, generation fleet, and renewable resource profiles, so you can explore capacity-expansion and dispatch under multiple scenarios using transparent, reproducible inputs.

## What you can do here

- **Reproduce 2023 dispatch** and validate model behavior against observed data.  
- **Explore UPME-aligned scenarios (to 2035)** to compare technology mixes, emissions, and capacity additions.  
- **Prototype new policies or portfolios** (e.g., hydro expansion, wind/solar build-outs, transmission limits) and visualize outcomes with built-in notebooks.

## Quick start

1) **Install & run notebooks**  
Follow **Setting up** to install Python ≥3.9, Jupyter/VS Code, and the `swcol` helper package; then launch the plotting notebooks. → [Setting up](./Setting-up)

2) **Run the model**  
After installing, try a baseline solve from `./model`:
```bash
switch solve
