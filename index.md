---
title: "Soumak Maitra"
layout: default
classes: "academic-site home-page"
permalink: /
description: "Soumak Maitra uses machine learning, statistical inference, and simulations to study large-scale structure, reionization, and the intergalactic medium."
header:
  og_image: /assets/images/profile.jpg
---

<main id="main" class="site-main" tabindex="-1">
  <header class="profile-intro">
    <div class="profile-heading">
      <h1>Soumak Maitra</h1>
      <p class="profile-role">Postdoctoral researcher in cosmology · TIFR, Mumbai</p>
    </div>
    <div class="profile-visual">
      <img src="{{ '/assets/images/profile-small.webp' | relative_url }}" width="640" height="659" alt="Portrait of Soumak Maitra">
    </div>
    <div class="profile-copy">
      <p class="profile-lead">I use machine learning, statistical inference, and numerical simulations to study large-scale structure, cosmic reionization, and the gas between galaxies.</p>
      <p>I build neural networks that turn sparse, noisy measurements into three-dimensional maps of dark matter or neutral hydrogen. I also use simulated spectra to estimate physical parameters and use higher-order correlations to study patterns in the intergalactic medium.</p>
      <p>I work in the Department of Theoretical Physics at the <a href="https://www.tifr.res.in/">Tata Institute of Fundamental Research (TIFR)</a>, Mumbai. I previously held a postdoctoral position at <a href="https://www.oats.inaf.it/index.php/en/">INAF–Osservatorio Astronomico di Trieste</a> and completed my PhD in astrophysics at the <a href="https://www.iucaa.in/en/">Inter-University Centre for Astronomy and Astrophysics (IUCAA)</a>, Pune.</p>
      <ul class="profile-links" role="list" aria-label="Scholarly profiles">
        {% for link in site.author.links %}
          <li><a href="{{ link.url | escape }}">{{ link.label | escape }}</a></li>
        {% endfor %}
      </ul>
    </div>
  </header>

  <section class="home-research" aria-labelledby="home-research-heading">
    <h2 id="home-research-heading">Research</h2>
    <ul role="list">
      <li><a href="{{ '/research/#cosmic-web' | relative_url }}">Mapping the cosmic web</a><p>Reconstructing dark matter and generating synthetic Lyman-α forest spectra for large surveys.</p></li>
      <li><a href="{{ '/research/#reionization' | relative_url }}">Tracing cosmic reionization</a><p>Mapping neutral hydrogen from galaxy positions and probing its temperature with radio spectra.</p></li>
      <li><a href="{{ '/research/#inference' | relative_url }}">Inferring the physics of intergalactic gas</a><p>Using quasar spectra to probe gas properties and look for signatures of warm dark matter.</p></li>
    </ul>
  </section>

  <section class="home-recent" aria-labelledby="recent-heading">
    <h2 id="recent-heading">Recent updates</h2>
    <ul role="list">
      <li><time datetime="2026-12">Dec 2026</time><span><a href="https://arxiv.org/abs/2612.31493">Warm dark matter in quasar proximity zones</a>, a preprint on how gas heating affects the signatures of warm dark matter around quasars at redshift 6.</span></li>
      <li><time datetime="2026-12">Dec 2026</time><span><a href="https://arxiv.org/abs/2612.28877">TORRCH cross-simulation study</a>, a preprint testing reionization reconstruction on the independent THESAN simulation.</span></li>
      <li><time datetime="2026-11">Nov 2026</time><span><a href="https://arxiv.org/abs/2611.27151">Fast and accurate large-volume Lyman-α forest mocks</a>, a preprint on generating mock spectra with a 3D U-Net.</span></li>
      <li><time datetime="2026-09">Sep 2026</time><span>Invited lecture and hands-on sessions on <a href="https://github.com/soumak-maitra/CC2-ML_for_Cosmological_Fields">ML for Cosmological Fields</a> at Cosmic Connections II, IMSc, Chennai.</span></li>
      <li><time datetime="2026-09">Sep 2026</time><span><a href="https://indico.ict.inaf.it/event/3460/contributions/27434/">Remote talk on TORRCH and reionization reconstruction</a> at ML4ASTRO3.</span></li>
      <li><time datetime="2026-07">Jul 2026</time><span><a href="https://arxiv.org/abs/2607.15341">Forest without Trees is still Fruitful</a>, a preprint on using the 21-cm forest to study the thermal state of neutral intergalactic gas.</span></li>
    </ul>
  </section>
</main>
