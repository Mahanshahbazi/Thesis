# Robust Tracking Control of Nonlinear MIMO Systems

**B.Sc. Thesis · Mechanical Engineering · 2025**

> Design and Analysis of a Robust Tracking Control Algorithm for Nonlinear MIMO Systems

K. N. Toosi University of Technology — Faculty of Mechanical Engineering

**Authors:** Mahan Shahbazi and Mohammad Parvizi  
**Supervisor:** Dr. Mohammad Reza Homaeinezhad

## Research overview

This undergraduate thesis investigates computationally efficient trajectory tracking for nonlinear multi-input multi-output (MIMO) mechanical systems with nonlinear dependence on control inputs, actuator dynamics and saturation, parametric uncertainty, and external disturbances. The objective is to balance tracking performance, robustness, and computational feasibility using a dual-mode discrete sliding-mode control framework supported by soft-computing optimization.

## Methodology

- Nonlinear mechanical system modeling and discrete-time plant and actuator representation.
- Dual-mode sliding surfaces for position and velocity tracking.
- Lyapunov-based stability analysis under the assumptions stated in the thesis.
- Comparison of particle swarm optimization (PSO), genetic algorithms (GA), and ant colony optimization (ACO) for control input selection.
- MATLAB simulation of a three-degree-of-freedom mechanical benchmark with sinusoidal and square-wave reference trajectories.
- Evaluation of tracking performance, computational cost, and sensitivity to disturbances and parameter uncertainty.

## Simulation demonstrations

The following MATLAB simulation recordings illustrate the response of the three-degree-of-freedom benchmark under two reference scenarios.

| Scenario | Purpose | Recording |
| --- | --- | --- |
| Sinusoidal reference | Tracking of a smoothly varying reference. | [Watch simulation](simulations/Sinusoidal-Trajectory.mp4) |
| Square-wave reference | Response to abrupt changes in the reference. | [Watch simulation](simulations/Square-Wave-Trajectory.mp4) |

## Thesis documents

- [Full undergraduate thesis (PDF, Persian)](documentation/Undergraduate-Thesis.pdf)
- [Thesis presentation (PowerPoint)](documentation/Thesis-Presentation.pptx)

## Research scope and availability

The thesis compares metaheuristic search strategies and reports a favorable balance between convergence and computational cost for PSO in the investigated benchmark. This repository is a documentary portfolio of the undergraduate project, not a reproducible source-code release. The subsequent research extends the original work; refined implementations, updated quantitative results, and further validation are reserved for the associated research publication and its companion repository, subject to publication and release permissions.

## Citation and acknowledgments

M. Shahbazi and M. Parvizi, *Design and Analysis of a Robust Tracking Control Algorithm for Nonlinear MIMO Systems*, B.Sc. thesis, Faculty of Mechanical Engineering, K. N. Toosi University of Technology, 2025. Supervisor: Dr. M. R. Homaeinezhad.

This work was conducted jointly under the supervision of Dr. Mohammad Reza Homaeinezhad. Thesis materials remain subject to the applicable authorship, university, and publication rights; no open-source license is asserted for them.
