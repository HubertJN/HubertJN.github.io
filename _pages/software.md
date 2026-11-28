---
permalink: /software/
title: "Software"
excerpt: "Software"
author_profile: true
redirect_from: 
  - /codes/
---

I develop scientific software in Python, Fortran, and Bash for statistical sampling, simulation, analysis, and machine learning, including MPI-parallel workflows on Slurm-based HPC clusters and PyTorch and scikit-learn modelling. If you are interested in working with me on a software project, please [email me](mailto:hubert.j.naguszewski@warwick.ac.uk)!

Professional / Research software
-----

### Codes developed
* **[lattice-dynamics](https://github.com/HubertJN/lattice-dynamics)**  
  A Monte Carlo simulation framework for alloy and benchmark lattice models.
  * Built an extensible Python/Numba simulation framework for lattice models of alloys, with interchangeable lattices (cubic, bcc, fcc), Hamiltonians and Monte Carlo moves
  * Implemented reversible and nonreversible simulated tempering to sample across phase transitions, with tempering weights estimated by either thermodynamic integration or a Wang-Landau-like update scheme
  * Validated the samplers with statistical tests against exact enumeration and known analytical results

* **[committor-predictor](https://github.com/HubertJN/committor-predictor)**  
  A neural-network surrogate for rare-event kinetics.
  * Trained PyTorch CNNs on ~10<sup>5</sup> brute-force committor labels from GPU simulations of the 2D Ising model, replacing repeated stochastic committor estimation with a single forward pass per configuration, and interpreted the CNN with saliency maps
  * Built Markov state models for transition-rate estimation on the learned committor and four physical coordinates across 21 thermodynamic conditions; the learned committor and three cluster-based coordinates reproduced brute-force nucleation rates to within 25%
  * Showed that higher committor accuracy reduces the simulation time needed to reach the correct transition rate (r = 0.82)
  * Built the pipeline from simulation output to HDF5 datasets, model training, rate estimation and figures, run on HPC clusters with Slurm

* **[dune-path-classifier](https://github.com/HubertJN/dune-path-classifier)**  
  Particle classification in neutrino detectors (MPhys project, rebuilt 2026).
  * Engineered physics-motivated features from detector hits (energy deposition along the path, hit spacing, angular spread) to separate track-like from shower-like particles, and electrons from photons
  * Rebuilt the original DUNE analysis as a scikit-learn pipeline on public MicroBooNE data, comparing likelihood classifiers with gradient-boosted trees under event-grouped cross-validation to prevent data leakage
  * Gradient-boosted trees reached 73.8% electron/photon efficiency against 66.0% for the likelihood

### Code contributions
* **[BraWl](https://github.com/ChrisWoodgate/BraWl)**  
  An open-source alloy thermodynamics package.
  * Implemented and MPI-parallelised Wang-Landau sampling in BraWl, cutting production runs from ~24 h to under 30 min while reproducing the thermodynamic results
  * Compared parallelisation strategies for flat-histogram sampling, benchmarked strong scaling to 96 CPU cores, and developed a dynamic load-balancing scheme across energy windows
  * Contributed to the open-source v1.0 release, including automated testing, continuous integration and documentation

* **[GASP](https://github.com/dquigley533/GASP)**  
  I contributed to the GPU-accelerated scientific computing package GASP.
  * Implemented HDF5 data storage for 2D Ising simulation datasets used in ML training
  * Developed Python CLI tools for automated CUDA-accelerated data generation, curation, and ML dataset creation
  * Built multi-GPU Slurm workflows on CentOS HPC clusters

Hobby software
-----

### Code contributions
* **[S.T.A.L.K.E.R. GAMMA Modpack](https://github.com/Grokitach/Stalker_GAMMA)**  
  I delivered Lua scripting fixes and gameplay tweaks for a video game modpack.
  * Triaged bugs and maintained backlog items
  * Partnered with a tester team to validate patches across builds
  * Shipped fixes with attention to regressions and player-facing quality
