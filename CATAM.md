# Computational projects (CATAM)

The CATAM manuals are public, and each project is a self-contained research exercise you can write up as a short report. Part II students submit projects worth 30 units in total. Do the same: pick projects adding up to about 30 units and write them up in LaTeX, with your code on GitHub. This builds a public portfolio.

**Part IB** ([manual](https://www.maths.cam.ac.uk/undergrad/catam/IB)): core projects 1.1 Matrices over Finite Fields and 1.2 Ordinary Differential Equations; additional projects 2.1 Diffusion Equation, 2.2 Schrödinger's Equation, 2.3 Public Key Cryptography, 2.4 Simulating Random Samples.

**Part II, 2025-26 manual** ([full list](https://www.maths.cam.ac.uk/undergrad/catam/II)). Projects marked ★ are closest to your PhD work.

| No. | Project | Units | Links to course |
| --- | --- | --- | --- |
| 1.3 ★ | Parabolic PDEs | 7 | Numerical Analysis |
| 1.8 ★ | Hyperbolic PDEs | 8 | Numerical Analysis, Waves |
| 2.7 | Soliton Solutions of the KdV Equation | 7 | Integrable Systems |
| 2.10 | Phase and Group Velocity | 8 | Waves |
| 3.1 ★ | Boundary-Layer Flow | 6 | Fluid Dynamics |
| 3.8 | Wind-forced Ocean Currents | 10 | Fluid Dynamics |
| 4.3 | The Rotating Top | 6 | Classical Dynamics |
| 5.1 / 5.2 | Band Structure; Electron Scattering | 8 / 7 | Applications of QM |
| 7.5 ★ | Padé Approximants | 8 | Asymptotic Methods |
| 7.6 ★ | Insulation | 10 | Applied PDEs |
| 9.3 ★ | Protein Comparison in Bioinformatics | 8 | Mathematical Biology |
| 9.5 | The Google PageRank Algorithm | 5 | Linear Algebra, Markov Chains |
| 10.3 ★ | Bootstrap Estimation of Standard Error | 5 | Principles of Statistics |
| 10.16 | The Tennis Modelling Challenge | 8 | Statistical Modelling |
| 11.2 | Monte Carlo Simulation of the Ising Model | 10 | Statistical Physics |
| 12.8 / 12.9 ★ | Nonlinear Map (Hydrogen Atoms); Nonlinear Oscillators | 7 / 10 | Dynamical Systems |
| 13.1 | Minimising Finite-State Automata | 10 | Automata |
| 14.1 / 14.7 | Orbits near a Black Hole; Gravitational Radiation | 8 / 8 | General Relativity |
| 15.3 / 15.6 | Binary Quadratic Forms; Roots Modulo p | 9 / 7 | Number Theory |
| 16.8 / 16.9 | Character Tables; Resultants and Resolvents | 9 / 8 | Representation and Galois Theory |
| 17.5 / 17.7 | Matchings; Graph Planarity | 6 / 10 | Graph Theory |
| 19.2 | Information Content of Natural Language | 4 | Coding and Cryptography |
| 20.1 / 20.2 ★ | Percolation; Importance Sampling | 7 / 5 | Applied Probability |
| 23.1 / 23.4 | Self-Gravitating System; Stellar Structure | 8 / 8 | Astrophysics |

Suggested 30-unit bundle for you: 1.3 + 1.8 + 3.1 + 12.9 = 31 units. All four are PDE and ODE projects, and you can extend each one with a neural-network surrogate.

Robert Hunt's [CATAM handouts](https://www.damtp.cam.ac.uk/user/reh10/lectures/) cover numerical methods and complexity calculations.

## How to do a CATAM project well

1. Read the project brief and the "Introduction" chapter of the CATAM manual (numerical methods, report rules).
2. Write clean, commented Python in `projects/<number>-<name>/`, with a `README.md` that says how to run it.
3. Answer every question in the brief, with figures and tables, in a LaTeX report of about 8 to 12 pages ([template](templates/catam_report.tex)).
4. Discuss accuracy, stability and computational cost, not just results.
5. Extend it: add one experiment the brief does not ask for (for example a neural-network surrogate of the same problem).
