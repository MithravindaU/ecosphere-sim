# 🌿 Ecosphere Sim

**An educational agent-based ecosystem simulation built with Python, NumPy and Matplotlib.**

Ecosphere Sim explores how simple local rules can produce changing population and resource patterns in a shared grid environment.

## Current version

The recommended entry point is **[Ecosphere Sim 2.0](ecosphere_sim_2.0.ipynb)**.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MithravindaU/ecosphere-sim/blob/main/ecosphere_sim_2.0.ipynb)

Version 2.0 models:
- A 2D grid containing regenerating plant resources.
- Herbivores that move between neighbouring cells.
- Feeding and energy changes.
- Simplified reproduction and survival rules.
- Population and resource tracking over time.
- A repeated-run experiment comparing plant-regeneration settings.

## Research question

**How does the plant-regeneration rate influence herbivore population dynamics in this simplified model?**

The notebook varies the regeneration probability, repeats runs with multiple random seeds, and compares mean final herbivore populations. Results should be interpreted from the generated plots and printed values, not assumed in advance.

## Run it

1. Open the notebook in Google Colab using the badge above, or open it in Jupyter.
2. Run the cells from top to bottom.
3. Change the values in the `CONFIG` dictionary to explore different scenarios.
4. Run the experiment section to compare regeneration settings.

## Model overview

| Component | Version 2.0 behaviour |
|---|---|
| Environment | Fixed 2D grid |
| Plants | Probabilistic regeneration up to a cell capacity |
| Herbivores | Random local movement |
| Feeding | Herbivores consume plant units when present |
| Energy | Feeding adds energy; each step has an energy cost |
| Reproduction | Simplified energy threshold and probability |
| Survival | Individuals with no energy or at the age limit are removed |
| Analysis | Population and plant-resource trends; repeated parameter comparison |

## Important limitations

This is a **small educational model**, not a validated ecological predictor. It includes one plant type and one herbivore type, random movement, simplified reproduction and illustrative parameters. It does not model predators, disease, climate, seasons, terrain, or real-world ecological calibration. The experiment is exploratory and does not establish causal claims about real ecosystems.

## Repository contents

- `ecosphere_sim_2.0.ipynb`: current reproducible simulation and parameter experiment.
- `ecosphere_sim.ipynb` and `ecosphere_sim version 1.ipynb`: earlier notebook versions retained as project history.
- PNG files: visual outputs from earlier exploration.

## Technologies

Python · NumPy · Matplotlib · Jupyter / Google Colab

## Author

Mithravinda U
