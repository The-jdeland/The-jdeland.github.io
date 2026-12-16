---
layout: default
title: Home
# To add a headshot: put the image in assets/img/ and set the path below,
# e.g.  photo: /assets/img/headshot.jpg
photo: "/assets/self_portrait.jpeg"
---

<div class="intro">
  {% if page.photo != "" %}
  <div class="intro-photo"><img src="{{ page.photo | relative_url }}" alt="Photo of Joshua DeLand"></div>
  {% endif %}
  <div class="intro-text">
    <h1>Joshua DeLand</h1>
    <p>
      Hey there! Welcome to my website, I appreciate you stopping by :)
    </p>
    <p>
      My name is Josh; I am a master's student at Arizona State getting my MA in mathematics. I research how numerical methods and machine learning can forecast chaotic, nonlinear
      systems, especially atmospheric flows. For my master's thesis, I am working with Dr. Wenbo Tang to combine Dynamic Mode
      Decomposition (DMD) with physics-informed neural networks (PINNs) to predict turbulent winds via in-situ 
      LiDAR measurements from Hong Kong International Airport.
    </p>
    <div class="button-row">
      {% if site.email != "" %}<a class="button" href="mailto:{{ site.email }}">Email me</a>{% endif %}
      {% if site.cv_file != "" %}<a class="button" href="{{ site.cv_file | relative_url }}">Download CV</a>{% endif %}
      {% if site.github != "" %}<a class="button" href="https://github.com/{{ site.github }}">GitHub</a>{% endif %}
    </div>
  </div>
</div>

## About me

I graduated summa cum laude with my BS in Mathematics and a BA in Religious Studies from ASU in May 2026. After graduating I decided to stick around at ASU to do an accelerated master's degree (expected May 2027). My mathematical interests are **numerical analysis, machine learning, nonlinear dynamical
systems, and atmospheric flows**.

Outside of research, I'm a member of
the ASU SIAM student chapter and I mentor undergraduates through the VECTOR Math-Science
Scholars Program.

## About this site

Here you can find some of my previous work as well as what's keeping me busy.

<div class="tiles">
  <a class="tile" href="{{ '/research/' | relative_url }}"><strong>Research →</strong><span>Here is where you can find my current and past research. From my current work on DMD and PINN's to my past work on RNN's and FNO's.</span></a>
  <a class="tile" href="{{ '/bio/' | relative_url }}"><strong>Bio →</strong><span>A bit about my personal life and interests outside of academics. </span></a>
  <a class="tile" href="{{ '/Bookshelf/' | relative_url }}"><strong>Bookshelf →</strong><span>Books and papers I'm currently reading, both academic and not academic. </span></a>
</div>

## Recent news

<!-- Add new items at the TOP of this list. -->
- **Nov 2026:** I presented work with fellow graduate student Brandon Wang on Fourier Neural Operators for fluid flows at GSSWAM, University of New Mexico.
- **Aug 2026:** Started my MA in Mathematics at Arizona State University.
- **May 2026:** Graduated summa cum laude with a BS in Mathematics and a BA in Religious Studies.
- **Apr 2026:** Presented RNN forecasts of localized chaotic flows at SUnMaRC, Northern Arizona University.
