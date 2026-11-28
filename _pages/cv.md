---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

This page represents a web version of my comprehensive CV. I aim to keep it reasonably up-to-date. Where information is available elsewhere on this site, I have linked to that content rather than duplicate it here.

## Profile
Computational statistical physicist (PhD, Warwick 2026) specialising in Markov chain Monte Carlo. Throughout my research I have focused on building ML surrogates to replace expensive simulations and developing Monte Carlo methods for efficient sampling. This has involved proposing research direction as well as developing the tooling necessary for it, collaboration, writing research papers, and presenting at conferences. I am now seeking to extend my sampling and ML work to industrial problems.

## Education
* **PhD in Modelling of Heterogeneous Systems**, University of Warwick, UK (September 2022 - October 2026)  
  * Thesis title: <i>"Monte Carlo Studies of Ordering and Nucleation in Lattice Models"</i>  
  * Supervisor: Prof. David Quigley (Department of Physics, University of Warwick)  
  * Fully funded studentship within the UK Engineering and Physical Sciences Research Council (EPSRC) <a href="https://warwick.ac.uk/hetsys/">Centre for Doctoral Training in Modelling of Heterogeneous Systems (HetSys)</a>

* **PGDip, Modelling of Heterogeneous Systems**, University of Warwick, UK (September 2022 - October 2024)  
  * Award: Passed with merit.
  * Formal training included kinetic theory, electronic structure theory, density functional theory, Gaussian processes, scientific software, predictive modelling, uncertainty quantification, atomistic and continuum modelling, and fluid dynamics.

* **BSc MPhys (Hons), Physics**, University of Warwick, UK (September 2018 - July 2022)
  * Award: First-class honours.
  * Master's project: <i>"Classification of Neutrino-induced Particles, and Characterisation of Showers at DUNE"</i>, supervised by Dr. John Marshall.


## Software
For information on software, please see the [software page](/software/) of this site.

## Research experience
* **October 2026 - Present**: Research Fellow, School of Engineering, University of Warwick, UK
  * Supervisor: [Dr. Michael Faulkner](https://michaelfaulkner.github.io/) (University of Warwick)
  * Developing event-chain Monte Carlo methods, a family of nonreversible, rejection-free samplers.
  * Comparing reversible and nonreversible simulated tempering against Wang-Landau and Metropolis sampling, using my [lattice-dynamics](https://github.com/HubertJN/lattice-dynamics) framework.

* **September 2022 - October 2026**: PhD Researcher, Department of Physics, University of Warwick, UK 
  * Supervisor: [Prof. David Quigley](https://warwick.ac.uk/fac/sci/physics/staff/academic/quigley/) (University of Warwick)  
  * Thesis Title: "<i>Monte Carlo Studies of Ordering and Nucleation in Lattice Models</i>"  
  * Summary: Trained PyTorch CNNs as committor surrogates for nucleation in the 2D Ising model and used them as the coordinate of Markov state models; across 21 thermodynamic conditions, the learned committor and three cluster-based coordinates reproduced brute-force nucleation rates to within 25%. Implemented and MPI-parallelised Wang-Landau sampling in BraWl, cutting production runs from ~24 h to under 30 min, and compared parallelisation strategies for flat-histogram sampling of high-entropy alloys.

* **October 2021 - July 2022**: Final-Year Project Student, University of Warwick, UK
  * Supervisor: [Dr. John Marshall](https://warwick.ac.uk/fac/sci/physics/staff/academic/marshall/) (University of Warwick)  
  * Project Title: "<i>Classification of neutrino-induced particles, and characterisation of showers at the Deep Underground Neutrino Experiment (DUNE)</i>"  
  * **Summary**: Analysed simulated DUNE detector events in Python to classify neutrino-induced particle signatures and characterise shower topology. Investigated class separability using receiver operating characteristic curves.

* **Summer 2021**: Research Intern, Department of Mathematics, University of Warwick, UK  
  * Supervisor: [Dr. Radu Cimpeanu](https://warwick.ac.uk/fac/sci/maths/people/staff/cimpeanu/) (University of Warwick)  
  * Project Title: "<i>Deformation of Droplets at High Speeds</i>"  
  * Summary: Modelled high-speed droplet deformation using Navier-Stokes solvers in [Basilisk](http://basilisk.fr/). Collaborated with a computational fluid dynamics group to review numerical methods and the broader modelling approach.

* **Summer 2020**: Research Intern, School of Engineering, University of Warwick, UK  
  * Supervisor: [Dr. Peter Brommer](https://warwick.ac.uk/fac/sci/eng/people/staff/brommer/) (University of Warwick)  
  * Project Title: "<i>Monte Carlo Study of the Equilibrium State of NiAl Crystal</i>"  
  * Summary: Developed a Markov chain Monte Carlo sampler in Python with [LAMMPS](https://docs.lammps.org/) as the atomistic simulation engine. Analysed simulation trajectories to probe equilibrium behaviour and identify transition bands in the sampled state space.

* **Summer 2019**: Research Intern, Department of Physics, University of Warwick, UK
  * Supervisor: [Dr. John Duffy](https://warwick.ac.uk/fac/sci/physics/staff/academic/duffy/) (University of Warwick)
  * Project Title: "<i>Phase Transitions and Dielectric Properties of Nano-confined Water</i>"
  * Summary: Operated a liquid-nitrogen-cooled cryostat and vacuum system to run LabVIEW automated temperature-controlled dielectric measurements on a nanoporous medium saturated with water.

## Industry experience
* **July 2025 - October 2026**: AI Evaluation and Technical Quality Assurance, Alignerr, Remote
  * Curated tasks for Terminal-Bench, a benchmark used to evaluate frontier AI agents on real command-line work, as a final-stage reviewer of task specifications, test suites and reference solutions in C, Bash and Python.
  * Checked tasks for correctness, solvability and robust grading, and revised entries where the specification, tests or solution were flawed.

## Skills
* **Sampling & statistics:** Markov chain Monte Carlo, Markov state models, rare-event sampling, autocorrelation and error analysis, maximum-likelihood estimation.
* **ML & data science:** PyTorch, scikit-learn, pandas, NumPy, SciPy, Matplotlib.
* **Languages & tooling:** Python, Fortran, Bash, Numba, HDF5, Parquet, Git, pytest, CI, Make, AI-assisted development.
* **HPC:** MPI, strong-scaling benchmarks, load balancing, Slurm on national and university clusters, Linux/Unix environments.

## Prizes, Awards, and Funding
* **Engineering and Physical Sciences Research Council (EPSRC) CDT Studentship**, University of Warwick, UK.
    * Four-year funded PhD studentship covering tuition fees and stipend, plus travel and consumables budget. Approximate total value: £100,000.
* **Undergraduate Research Support Scheme (URSS), University of Warwick.**
    * Funding of £1,600 per project for three summer research internships (£4,800 total).
    * Summer 2021 - <i>"Deformation of Droplets at High Speeds"</i>.
    * Summer 2020 - <i>"Monte Carlo Study of the Equilibrium State of NiAl Crystal"</i>.
    * Summer 2019 - <i>"Phase Transitions and Dielectric Properties of Nano-confined Water"</i>.

## Publications
For information on my publications, please see the [publications page](/publications/) of this site.

## Conference Presentations
For information on my conference presentations, please see the [talks page](/talks) of this site.

## Professional Memberships
* Member, Institute of Physics (IOP).
* Member, American Physical Society (APS).

## References
* **Prof. David Quigley**, University of Warwick, Department of Physics - [D.Quigley@warwick.ac.uk](mailto:D.Quigley@warwick.ac.uk)
* **Dr. Christopher D. Woodgate**, University of Bristol, School of Physics - [Christopher.Woodgate@bristol.ac.uk](mailto:Christopher.Woodgate@bristol.ac.uk)
* **Prof. Julie B. Staunton**, University of Warwick, Department of Physics - [J.B.Staunton@warwick.ac.uk](mailto:J.B.Staunton@warwick.ac.uk)
* **Dr. Peter Brommer**, University of Warwick, School of Engineering - [P.Brommer@warwick.ac.uk](mailto:P.Brommer@warwick.ac.uk)
