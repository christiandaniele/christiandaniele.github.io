---
permalink: /
title: "Christian Daniele"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am Christian Daniele, Chris for everyone. On this website you will find different resources about me and my work.
I am a second-year PhD student in Computer Science and Mathematics, in joint supervision between the **University of Genoa** and **Université Côte d'Azur**, since March 2025. I am supervised by [Luca Calatroni](https://sites.google.com/view/lucacalatroni/home), [Samuel Vaiter](https://samuelvaiter.com) and [Silvia Villa](https://dima.unige.it/silvia.villa%40unige.it).

My PhD is funded by the ERC Starting Grant **MALIN**: *Model-Aware Learning for imaging INverse problems in fluorescence microscopy*.

Research
======
My research focuses on **first-order optimisation methods** and **inverse problems**. In particular, I work on hybrid approaches that combine neural networks with classical optimisation algorithms, such as deep equilibrium models and mirror descent schemes. The goal is to make reconstructions more accurate and computation more efficient, with a special focus on **Poisson inverse problems in fluorescence microscopy**. I also meet regularly with researchers at the [Italian Institute of Technology (IIT)](https://www.iit.it) to work on microscopy image reconstruction.

<div class="highlight-grid">
  <a class="highlight-card" href="/publications/">
    <i class="fas fa-file-lines" aria-hidden="true"></i>
    <strong>Publications</strong>
    <span>Papers and preprints</span>
  </a>
  <a class="highlight-card" href="/talks/">
    <i class="fas fa-map-location-dot" aria-hidden="true"></i>
    <strong>Talks</strong>
    <span>Conferences, posters and a map</span>
  </a>
  <a class="highlight-card" href="/teaching/">
    <i class="fas fa-chalkboard-user" aria-hidden="true"></i>
    <strong>Teaching</strong>
    <span>Courses and schools</span>
  </a>
  <a class="highlight-card" href="/cv/">
    <i class="fas fa-id-card" aria-hidden="true"></i>
    <strong>CV</strong>
    <span>Education and experience</span>
  </a>
</div>

Background
======
Before starting my PhD, I studied at the **University of Genoa**, where I completed a Bachelor's degree in **Mathematics** and a Master's degree in **Applied Mathematics**. In 2024 I was an intern at the **CNRS I3S Laboratory** in Sophia Antipolis, France, funded by an Erasmus+ Traineeship grant and supervised by [Luca Calatroni](https://sites.google.com/view/lucacalatroni/home) and [Samuel Vaiter](https://samuelvaiter.com). There I worked on deep equilibrium models for imaging inverse problems.

In June 2025 I received the **Best Paper Award** at the Bologna PhD International Summer School on *Mathematics and Machine Learning for Image Analysis*.

SIAM Student Chapter of Genoa
======
I am one of the founders of the [SIAM Student Chapter of Genoa](https://sscg.unige.it), and I serve as its Secretary. The chapter brings together students and young researchers in applied and computational mathematics at the University of Genoa. We organise seminars, events and opportunities to meet other researchers. If you are a student in Genoa, come and join us!

What else?
======
I love sports! In particular, beach volleyball, volleyball, tennis, and football. If you happen to meet me at a conference, don't hesitate to invite me to play. Whatever the sport, count me in!

I also like to pretend I play competitive **Pokémon Champions**: just for fun, testing Pokémon that are less common in the meta. You can find my current team [here](/pokemon/).

News
======
<div class="news-list">
{% for post in site.posts limit:5 %}
  <div class="news-item">
    <span class="news-item__date">{{ post.date | date: "%b %Y" }}</span>
    <a href="{{ post.url }}">{{ post.title }}</a>
  </div>
{% endfor %}
</div>
