---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<a class="btn btn--primary" href="{{ base_path }}/files/CV_DanieleC.pdf"><i class="fas fa-download" aria-hidden="true"></i> Download CV (PDF)</a>

Education
======
<div class="cv-entry">
  <div class="cv-entry__when">Mar 2025 – present</div>
  <div class="cv-entry__what">
    <strong>PhD in Computer Science and Mathematics</strong><br>
    University of Genoa (Italy) and Université Côte d'Azur (France)<br>
    <span class="cv-entry__note">Optimisation-driven learning methods for Poisson inverse problems in fluorescence microscopy. Funded by the ERC Starting Grant MALIN.</span>
  </div>
</div>
<div class="cv-entry">
  <div class="cv-entry__when">Sep 2022 – Dec 2024</div>
  <div class="cv-entry__what">
    <strong>MSc in Applied Mathematics</strong><br>
    University of Genoa<br>
    <span class="cv-entry__note">Thesis: <em>Deep image regularisation for Poisson inverse problems via Mirror Descent</em></span>
  </div>
</div>
<div class="cv-entry">
  <div class="cv-entry__when">Sep 2019 – Nov 2022</div>
  <div class="cv-entry__what">
    <strong>BSc in Mathematics</strong><br>
    University of Genoa<br>
    <span class="cv-entry__note">Thesis: <em>Crop growth models: description and numerical simulations</em></span>
  </div>
</div>

Research experience and training
======
<div class="cv-entry">
  <div class="cv-entry__when">Jun 2025</div>
  <div class="cv-entry__what">
    <strong>Bologna PhD International Summer School</strong><br>
    Mathematics and Machine Learning for Image Analysis, Bologna, Italy
  </div>
</div>
<div class="cv-entry">
  <div class="cv-entry__when">Jan 2025 – present</div>
  <div class="cv-entry__what">
    <strong>Scientific collaboration with IIT</strong><br>
    Italian Institute of Technology, Genoa, Italy<br>
    <span class="cv-entry__note">Regular meetings on microscopy image reconstruction.</span>
  </div>
</div>
<div class="cv-entry">
  <div class="cv-entry__when">Jun 2024 – Oct 2024</div>
  <div class="cv-entry__what">
    <strong>Research intern</strong><br>
    CNRS I3S Laboratory, Sophia Antipolis, France<br>
    <span class="cv-entry__note">Deep equilibrium models for imaging inverse problems. Funded by an Erasmus+ Traineeship grant.</span>
  </div>
</div>

Teaching
======
<div class="cv-entry">
  <div class="cv-entry__when">Jul 2026</div>
  <div class="cv-entry__what">
    <strong>Instructor</strong>, PhD school <a href="{{ base_path }}/teaching/2026-CIL_school_Uruguay/"><em>Computational Imaging &amp; Learning: From Physics to Data-Driven Methods</em></a><br>
    Universidad de la República (UdelaR), Montevideo, Uruguay<br>
    <span class="cv-entry__note">Lectures and Python/PyTorch labs, co-taught with Luca Calatroni and Simone Sanna.</span>
  </div>
</div>

Awards
======
<div class="cv-entry">
  <div class="cv-entry__when">Jun 2025</div>
  <div class="cv-entry__what">
    <strong>Best Paper Award</strong><br>
    Bologna PhD International Summer School
  </div>
</div>

Service
======
<div class="cv-entry">
  <div class="cv-entry__when">present</div>
  <div class="cv-entry__what">
    <strong>Founder and Secretary</strong>, <a href="https://sscg.unige.it">SIAM Student Chapter of Genoa</a><br>
    University of Genoa
  </div>
</div>

Publications
======
<ul>{% assign pubs = site.publications | sort: "date" | reverse %}{% for post in pubs %}
  <li>{{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}">[link]</a>{% endif %}</li>
{% endfor %}</ul>

Talks and posters
======
<ul>{% assign talks_sorted = site.talks | sort: "date" | reverse %}{% for post in talks_sorted %}
  <li>{% if post.talk_title %}<em>{{ post.talk_title }}</em>, {% endif %}<strong>{{ post.venue }}</strong>{% if post.type == "Poster" %} (poster){% endif %}, {{ post.location }}, {% if post.event_dates %}{{ post.event_dates }}{% else %}{{ post.date | date: "%B %Y" }}{% endif %}</li>
{% endfor %}</ul>

Skills
======
* **Languages:** Italian (native), English (intermediate), French (basic)
* **Programming:** Python (PyTorch), MATLAB, C++
