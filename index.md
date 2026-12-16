---
layout: default
title: Home
# To add a headshot: put the image in assets/img/ and set the path below,
# e.g.  photo: /assets/img/headshot.jpg
photo: ""
---

<div class="intro">
  {% if page.photo != "" %}
  <div class="intro-photo"><img src="{{ page.photo | relative_url }}" alt="Photo of Joshua DeLand"></div>
  {% endif %}
  <div class="intro-text">
    <h1>Joshua DeLand</h1>
    <p class="lede">MA student in Mathematics at Arizona State University</p>
    <p>
      I study how numerical methods and machine learning can forecast chaotic, nonlinear
      systems, especially real atmospheric flows. With Dr. Wenbo Tang, I'm combining Dynamic Mode
      Decomposition with physics-informed neural networks to predict turbulent winds from
      LiDAR measurements at Hong Kong International Airport.
    </p>
    <div class="button-row">
      {% if site.email != "" %}<a class="button" href="mailto:{{ site.email }}">Email me</a>{% endif %}
      {% if site.cv_file != "" %}<a class="button" href="{{ site.cv_file | relative_url }}">Download CV</a>{% endif %}
      {% if site.github != "" %}<a class="button" href="https://github.com/{{ site.github }}">GitHub</a>{% endif %}
    </div>
  </div>
</div>

## About me

I earned a BS in Mathematics and a BA in Religious Studies from ASU in May 2026, graduating
summa cum laude and a member of Phi Beta Kappa and Theta Alpha Kappa. I stayed at ASU for my
master's, where my interests are **numerical analysis, machine learning, nonlinear dynamical
systems, and atmospheric flows**.

Outside of research, I've been a lead tutor for ASU's Academic Support Network, I'm a member of
the ASU SIAM student chapter, and I mentor undergraduates through the VECTOR Math-Science
Scholars Program.

## About this site

This is where I keep track of what I'm working on and thinking about.

<div class="tiles">
  <a class="tile" href="{{ '/research/' | relative_url }}"><strong>Research →</strong><span>Neural networks and operators for forecasting chaotic flows.</span></a>
  <a class="tile" href="{{ '/bio/' | relative_url }}"><strong>Bio →</strong><span>A bit about my life outside the math department.</span></a>
  <a class="tile" href="{{ '/reading/' | relative_url }}"><strong>Reading →</strong><span>Books and papers I'm reading now, academic and otherwise.</span></a>
</div>

## Recent news

<!-- Add new items at the TOP of this list. -->
- **Nov 2026:** Presented work on Fourier Neural Operators for fluid flows at GSSWAM, University of New Mexico.
- **Aug 2026:** Started my MA in Mathematics at Arizona State University.
- **May 2026:** Graduated summa cum laude with a BS in Mathematics and a BA in Religious Studies.
- **Apr 2026:** Presented RNN forecasts of localized chaotic flows at SUMRC, Northern Arizona University.
