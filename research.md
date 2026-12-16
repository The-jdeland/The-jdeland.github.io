---
layout: default
title: Research
subtitle: Numerical analysis, machine learning, nonlinear dynamical systems, and atmospheric flows
permalink: /research/
---

Many physical systems, from the atmosphere to fluid flowing past an obstacle, are chaotic:
small differences in the starting state grow quickly, and the governing equations are often
unknown or too expensive to solve at the scale we need. My work asks how far data-driven
models can go in forecasting these systems, and what we gain by building physics into
those models.

## Current project

<div class="project" markdown="1">

### Forecasting chaotic flows with DMD and physics-informed neural networks
<p class="meta">Advisor: Dr. Wenbo Tang · Arizona State University · May 2025 – present</p>

Neural networks can learn the behavior of a nonlinear dynamical system without knowing the
equations behind it. I'm pairing **Dynamic Mode Decomposition (DMD)** with a
**physics-informed neural network (PINN)** to forecast chaotic flows accurately from local
data. The current application is in-situ **LiDAR wind data from Hong Kong International
Airport**, provided by the Hong Kong Observatory, where short-range forecasts of turbulent
airflow matter for aviation safety.

</div>

## Presentations

<div class="project" markdown="1">

### Fourier Neural Operators for fluid flows: strengths and weaknesses
<p class="meta">Graduate Students SouthWest Applied Mathematics Conference · University of New Mexico · November 2026</p>

Compared FNO approximations of a periodic Stokes flow and of HKIA LiDAR data against a
DeepONet and a ConvLSTM network.

</div>

<div class="project" markdown="1">

### Recurrent neural network predictions for localized chaotic flows
<p class="meta">Southern Undergraduate Mathematics Research Conference · Northern Arizona University · April 2026</p>

Tested RNNs on localized regions of the Lorenz attractor, then on periodic and chaotic flow
past a cylinder, and finally on HKIA LiDAR data to predict turbulent airflow.

</div>

## Selected projects

<div class="project" markdown="1">

### Fourier Neural Operators for PDEs
<p class="meta">APM 524 with Dr. Rodrigo Platte · December 2026</p>

Theory of solution operators, neural operators, and Fourier transforms, with FNO forecasts for
the Korteweg–de Vries equation, periodic incompressible Stokes flow, and a highly nonlinear
forced-vortex flow.

</div>

<div class="project" markdown="1">

### Parallel simulations and chaotic dynamics with SPEEDY
<p class="meta">APM 525 with Dr. Eric Kostelich · December 2026</p>

Used SPEEDY, an intermediate-complexity atmospheric general circulation model written in
Fortran, to run aquaplanet simulations in parallel with MPI. I benchmarked timing and efficiency
across node configurations and showed how small temperature perturbations grow chaotically
through the levels of the troposphere.

</div>

<div class="project" markdown="1">

### Elliptic functions and nonlinear differential equations
<p class="meta">MAT 542 with Dr. Florian Sprung · April 2026</p>

Weierstrass $\wp$ and Jacobi elliptic functions (sn, cn, dn), and how they solve the nonlinear
pendulum and the Korteweg–de Vries equation.

</div>

<div class="project" markdown="1">

### Feedforward neural network predictions of the Lorenz attractor
<p class="meta">MAT 452 with Dr. Wenbo Tang · December 2025</p>

Trained a feedforward network on Lorenz attractor data, first globally across the whole
attractor and then only inside a small sphere, and found low trajectory error in both cases.

</div>

<!--
  TEMPLATE: copy this block to add a new project, talk, or paper.

<div class="project" markdown="1">

### Title of the project
<p class="meta">Venue or advisor · Month Year</p>

One or two sentences about it. [Link to slides or paper](https://example.com)

</div>
-->
