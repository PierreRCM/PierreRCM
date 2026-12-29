# Pierre Martin

**Computational physicist and scientific software developer** · C++ / CUDA / Python · Aachen, Germany

I turn physical models into simulation code, then check the results against theory and experiments.
I completed my PhD work at TU Berlin (2022–2026), simulating how bacteria swim in fluids and near surfaces.

**I am looking for engineering or software roles** in simulation, scientific computing or data, around Aachen or in Belgium.

## PhD project: simulating a swimming *E. coli*

*C++, CUDA, HDF5, Python*

The model couples a bacterium, with its cell body and flexible rotating flagella, to a surrounding fluid simulated on the GPU with multi-particle collision dynamics (MPCD).

**Scale:** up to about 70 million fluid particles per simulation, on a single GPU.

I built on my research group's existing GPU fluid solver. My main contributions:

- **Bacterium model:** elastic flagella based on Kirchhoff rod theory, with shape changes, attached to a moving cell body
- **Run-and-tumble motion:** motor reversal and randomly distributed run and tumble times
- **Fluid coupling and boundaries:** interaction between the bacterium and the fluid, shear flow, and sinusoidal walls
- **Analysis:** automated data processing and 3D visualization in Python


**Where is the code?** It belongs to a shared, private repository on TU Berlin's GitLab, so my recent work does not appear in my GitHub activity. I am happy to discuss its design and my part in it.

## Publications

- **P. Martin**, G. C. Antunes, H. Stark, *E. coli bacterium near corrugated surfaces: near-surface swimming, escape, and hydrodynamic trapping*, Soft Matter 22, 5924–5938 (2026). [Article](https://doi.org/10.1039/d6sm00565a) · [Free preprint](https://arxiv.org/abs/2606.20070)
- **P. Martin**, T. C. Adhyapak, H. Stark, *E. coli bacterium tumbling in bulk and close to surfaces: a simulation study*, Soft Matter 21, 5921–5934 (2025). [Article](https://doi.org/10.1039/d5sm00371g) · [Free preprint](https://arxiv.org/abs/2504.20893)

## Skills

- **Languages:** Python, C++, CUDA
- **Simulation:** particle-based fluids (MPCD), Monte Carlo, molecular dynamics, finite elements
- **Tools:** Linux, Git, Slurm, HDF5, PyVista

## About the repositories here

They are mostly student projects from 2017 to 2021, before my PhD.

## Contact

[ORCID](https://orcid.org/0009-0003-5371-6838) · French (native), English (fluent), German (learning)

