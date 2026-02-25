# Berry Phase

*Discrete overlap product with unwrapped accumulation*

**ID:** `famous-berry-phase`  
**Tier:** famous  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\theta_R[\gamma]=\sum_k \mathrm{unwrap}\!\big(\Arg\langle\psi_{k+1}|\psi_k\rangle;\;\theta_{\rm ref},\pi_a\big)
$$

## Description

Berry's geometric phase computed as a discrete sum of unwrapped overlap arguments along a closed parameter path. Phase-Lift eliminates the multivalued Arg ambiguity at each step.

## Assumptions

- Adjacent-state overlaps are non-zero along the entire path.
- Sampling density is fine enough to prevent spurious 2π_a jumps.
- The adiabatic approximation holds throughout.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
