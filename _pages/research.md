---
layout: default
title: "Research"
classes: research-page
permalink: /research/
description: "Research on large-scale structure, cosmic reionization, and the intergalactic medium."
---

<main id="main" class="research-main" tabindex="-1">
  <header class="research-intro">
    <h1>{{ page.title | escape }}</h1>
    <p>I study how large-scale structure forms, how cosmic hydrogen was reionized, and what the intergalactic medium (IGM) can tell us about the high-redshift Universe.</p>
    <p>I use the Lyman-α forest, Lyman-α emitters, and quasar absorption spectra as probes. My interests also include N-body and hydrodynamical simulations and machine-learning methods for cosmological analysis.</p>
  </header>

  <section class="research-work" aria-labelledby="research-work-heading">
    <h2 id="research-work-heading">Recent work</h2>
    <nav class="research-jumps" aria-label="Jump to a research topic">
      <a href="#research-forest-heading">Lyman-α forest</a>
      <a href="#research-reionization-heading">Reionization and the IGM</a>
    </nav>

    <section class="research-topic" aria-labelledby="research-forest-heading">
      <h3 id="research-forest-heading" tabindex="-1">Lyman-α forest and large-scale structure</h3>
      <ul role="list">
        <li>In recent work on <a href="https://arxiv.org/abs/2611.27151">Lyman-α forest mocks</a>, my collaborators and I used a 3D U-Net trained on IllustrisTNG and FLAMINGO simulations to generate large-volume mock spectra.</li>
        <li><a href="https://doi.org/10.1093/mnras/stag851">DeepCHART</a> uses deep learning to map the three-dimensional dark matter density field from Lyman-α forest surveys.</li>
      </ul>
    </section>

    <section class="research-topic" aria-labelledby="research-reionization-heading">
      <h3 id="research-reionization-heading" tabindex="-1">Reionization and the intergalactic medium</h3>
      <ul role="list">
        <li><a href="https://arxiv.org/abs/2601.16263">TORRCH</a> reconstructs the reionization of cosmic hydrogen in three dimensions using Lyman-α emitters and galaxies selected without relying on Lyman-α emission.</li>
        <li>My collaborators and I have used the <a href="https://arxiv.org/abs/2607.15341">21-cm forest power spectrum</a> to constrain the thermal state of the neutral IGM at a redshift of about 5.6. In related work, we inferred neutral-IGM properties from <a href="https://doi.org/10.1093/mnras/stag236">noisy 21-cm forest spectra</a> using machine learning.</li>
        <li>In earlier reionization work, we studied the <a href="https://doi.org/10.1093/mnras/staf1262">Lyman-α emitter bispectrum</a> as a probe of reionization morphology.</li>
      </ul>
    </section>
  </section>

  <aside class="research-profile" aria-label="Author and contact">
    <p>I am a postdoctoral researcher in the Department of Theoretical Physics at the Tata Institute of Fundamental Research (TIFR), Mumbai.</p>
    {% assign author_name = site.author.name | strip | default: site.title | strip | default: 'Home' %}
    {% assign author_email = site.author.email | strip %}
    <ul role="list">
      <li><a href="{{ '/' | relative_url }}">{{ author_name | escape }}</a></li>
      {% for link in site.author.links %}
        {% assign link_label = link.label | strip %}
        {% assign link_url = link.url | strip %}
        {% if link_label != empty and link_url != empty %}
          <li><a href="{{ link_url | escape }}">{{ link_label | escape }}</a></li>
        {% endif %}
      {% endfor %}
      {% if author_email != empty %}
        <li><a href="mailto:{{ author_email | escape }}">Email</a></li>
      {% endif %}
    </ul>
  </aside>
</main>
