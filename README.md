# Physics-Based Simulation LaTeX Template

LaTeX book template for studying and translating [*Physics-Based Simulation*](https://phys-sim-book.github.io/) (Version 1.0.3) into Chinese using XeLaTeX (`ctexbook`) and Biber (`biblatex`).

[PDF](physics-based-simulation.pdf)

## Directory Structure

```text
.
├── main.tex                  # Master book file (full 9-part, 37-chapter outline)
├── phys-sim-book.sty         # Minimalist academic layout, amsthm, notes, listings, algorithms
├── macros.tex                # Physics-based simulation math notation macros
├── references.bib            # BibLaTeX bibliography (seeded with li2026physics)
├── .latexmkrc                # XeLaTeX + Biber config (outputs to build/)
├── Makefile                  # Convenience build targets
├── physics-based-simulation.pdf
├── figures/                  # Chapter figures (referenced without the figures/ prefix)
└── chapters/
    ├── 00-preface.tex
    ├── part01-optimization/
    │   ├── ch01-discrete-space-and-time.tex
    │   ├── ch02-optimization-framework.tex
    │   ├── ch03-projected-newton.tex
    │   └── ch04-case-study-2d-mass-spring.tex
    ├── part02-boundary/
    │   ├── ch05-dirichlet-boundary-conditions.tex
    │   ├── ch06-slip-dirichlet-boundary-conditions.tex
    │   ├── ch07-distance-barrier.tex
    │   ├── ch08-filter-line-search.tex
    │   ├── ch09-frictional-contact.tex
    │   ├── ch10-case-study-square-on-slope.tex
    │   └── ch11-moving-boundary-conditions.tex
    ├── part03-hyperelasticity/
    │   ├── ch12-kinematics-theory.tex
    │   ├── ch13-strain-energy.tex
    │   ├── ch14-stress-and-derivatives.tex
    │   └── ch15-case-study-inversion-free-elasticity.tex
    ├── part04-governing-equations/
    │   ├── ch16-strong-and-weak-forms.tex
    │   ├── ch17-discretization-of-weak-forms.tex
    │   └── ch18-boundary-conditions-and-frictional-contact.tex
    ├── part05-fem/
    │   ├── ch19-linear-finite-elements.tex
    │   ├── ch20-piecewise-linear-boundaries.tex
    │   ├── ch21-case-study-2d-self-contact.tex
    │   ├── ch22-2d-frictional-self-contact.tex
    │   ├── ch23-3d-elastodynamics.tex
    │   └── ch24-3d-frictional-self-contact.tex
    ├── part06-spatial-reductions/
    │   ├── ch25-rigid-body-simulation.tex
    │   └── ch26-modal-reductions.tex
    ├── part07-mpm/
    │   ├── ch27-spatial-and-temporal-discretization.tex
    │   ├── ch28-plasticity-and-viscosity.tex
    │   ├── ch29-boundary-treatments.tex
    │   ├── ch30-case-study-colliding-elastic-blocks.tex
    │   └── ch31-case-study-plastic-material-models.tex
    ├── part08-pbd/
    │   ├── ch32-position-based-dynamics.tex
    │   ├── ch33-case-study-cloth-simulation.tex
    │   ├── ch34-case-study-mesh-simulation.tex
    │   ├── ch35-case-study-position-based-fluids.tex
    │   └── ch36-other-common-constraints.tex
    └── part09-special-topics/
        └── ch37-linear-system.tex
```

## Build

Requires a TeX distribution with XeLaTeX, `ctex`, `tcolorbox`, `algorithm2e`, `listings`, `biblatex`, and `biber` (TeX Live 2023+ or MacTeX recommended).

```bash
# Build PDF to build/main.pdf and copy to physics-based-simulation.pdf
make

# Watch for changes and recompile automatically
make watch

# Remove auxiliary files (keep build/main.pdf)
make clean

# Remove the entire build/ directory
make distclean
```

You can also invoke `latexmk main.tex` directly, or upload this directory to Overleaf with compiler set to **XeLaTeX**.

## Workflow Tips

- **Incremental chapters**: `main.tex` lists all 9 parts and 37 chapters from the original book. Uncomment `\include{...}` as you create each chapter file.
- **Fast single-chapter compilation**: Uncomment `\includeonly{...}` in `main.tex` to compile only the chapter you are currently translating while keeping cross-references intact.
- **Environments**:
  - Math: `definition`, `theorem`, `lemma`, `proposition`, `corollary`, `method`, `example`, `remark`
  - Notes & summaries: `studynote`, `transnote`, `warningbox`, `summarybox`
  - Helpers: `\term{中文}{English}`, `\eng{English}`, `\todo{...}`
- **Print layout**: Change `oneside,openany` to `twoside,openright` in `\documentclass[...]{ctexbook}` inside `main.tex`.

## License

This translation and study notes are licensed under [CC BY-NC-SA 4.0](LICENSE) (Attribution-NonCommercial-ShareAlike 4.0 International), matching the license of the original book [*Physics-Based Simulation*](https://phys-sim-book.github.io/).
