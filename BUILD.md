# Report and reproducibility

**Network-Induced Bottlenecks in Distributed AI Safety Oversight** — Sidhant Mohanty, December 2026.

- `report.pdf`: compiled 12-page mathematical report in the DRGS article style, with 12 references and the three approved native TikZ illustrations.
- `main.tex`, `tikz/`, `references.bib`: editable source, native TikZ and bibliographic metadata. The bibliography is written directly in `main.tex`, so BibTeX is not required.
- `make_tikz_figures.py`: deterministic generation of the new TikZ figures from the same graph-construction rules and seeds as the notebook. Layouts are illustrative; edges, node sizes, numerical labels and colours are computed from the graphs.
- `oversight_networks.ipynb`: executed Colab-compatible notebook with original experiments and sensitivity checks.
- `figures/` and `results/`: original vector plots and CSV exports, unchanged in this revision.
- `requirements.txt`: versions used for the report calculations; a different NetworkX version may give different seeded graphs.

## Build the report

Upload this archive's contents to Overleaf, select `main.tex` and compile with pdfLaTeX. Locally, with TeX Live and the required packages installed, run:

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

The TikZ sources are already generated. To regenerate them, install the requirements and run `python make_tikz_figures.py` before compiling the report.

## Reproduce the numerical results

Open `oversight_networks.ipynb` in Colab or Jupyter and run all cells. No external data or GPU is needed. For exact seed-level reproduction use the versions in `requirements.txt`. The baseline seed is 42, the eight additional finite-horizon runs use seeds 43–50, and graph sensitivity uses seeds 0–99 for each random ensemble. The notebook regenerates the original computational plots and CSVs. The new native diagrams use the same graph-construction rules and a fixed layout seed.

## Scope of this revision

Added the author's name, replaced the three older schematic figures with the approved same-degree comparison, topology atlas, and capacity-allocation comparison, and expanded the introduction and discussion with a targeted literature review. The review connects the model to existing work on network congestion, capacity assignment, frontier AI evaluation and the original random graph models. The classical square-root rule is discussed as an established alternative objective, not a fourth simulated policy. The three original propositions, simulation code and numerical results remain unchanged. The report makes no claim of empirical validation of real institutions or novelty of the general queueing theory.
