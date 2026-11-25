---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

*Currently under construction.*

I am a Research Fellow in the [School of Engineering](https://warwick.ac.uk/fac/sci/eng/) at the University of Warwick, supervised by [Dr. Michael Faulkner](https://michaelfaulkner.github.io/). I specialise in statistical mechanics within the canonical ensemble with a particular focus on sampling algorithms. My current research is focused on the development and analysis of Monte Carlo sampling algorithms.

My current research entails:

1. **Simulated tempering**  
   Simulated tempering allows a single system to wander up and down a ladder of temperatures, escaping energy barriers at high temperature before returning to sample the low-temperature states. The catch is that it needs a set of weights for each temperature, which one does not know beforehand. I am looking at how well these weights can be learned on the fly in the nonreversible version of the algorithm, using the 2D Ising model as a test case.

2. **Event chain Monte Carlo**  
   Event chain Monte Carlo is a rejection-free, nonreversible algorithm. I am currently bringing myself up to speed on how it works.

And I continue to dabble in the following:

1. **Sampling for alloy thermodynamics**  
   As the applied side of my sampling work, I have worked extensively with fixed lattice alloy models, and have written my own fixed lattice Monte Carlo code for simple cubic, fcc and bcc lattices. The beauty of applying sampling to such a problem is that there is often no ground-truth answer one can compare their results to, meaning that the results must be carefully considered.

<figure class="align-center">
  <img src="{{ site.url }}{{ site.baseurl }}/images/alloys.png" alt="Illustration of a low-temperature ordered high-entropy alloy (left), and of specific heat as well as atomic short-range order parameters for a high-entropy alloy (right).">
  <figcaption>Illustration of a low-temperature ordered high-entropy alloy (left), and of specific heat as well as atomic short-range order parameters for a high-entropy alloy (right).</figcaption>
</figure> 

2. **Machine learning for statistical physics**  
   The committor, the probability that a configuration goes on to the new phase before returning to the old one, is the ideal measure of progress through a transition. This makes it useful for understanding nucleation, for example which polymorph of a drug crystallises. It is, however, expensive to calculate, so I'm looking into developing surrogate models to predict it within the 2D Ising model. I have also looked at a fidelity ladder of reaction coordinates, to see how accurate a committor one actually needs and what that accuracy gives you.
