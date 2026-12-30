---
layout: academic
title: "Research"
classes: academic-site
permalink: /research/
description: "Research on cosmological field reconstruction, cosmic reionization, and statistical inference from the Lyman-α forest."
lead: "I use quasar spectra and galaxy surveys to ask how matter is distributed and how intergalactic gas has changed over cosmic time. Simulations let me test what we can recover from measurements with limited coverage and noise."
---

<div class="section-layout">
<nav class="section-nav" aria-label="Research topics">
  <h2>Research topics</h2>
  <ul>
    <li><a href="#cosmic-web">The cosmic web</a></li>
    <li><a href="#reionization">Cosmic reionization</a></li>
    <li><a href="#inference">Intergalactic gas</a></li>
  </ul>
</nav>

<div id="research-work-heading" class="research-themes">
  <section id="research-forest-heading" class="research-theme" aria-labelledby="cosmic-web">
    <h2 id="cosmic-web">Mapping the cosmic web</h2>
    <p>The Lyman-α forest is a series of absorption lines left by intergalactic hydrogen in the spectra of distant quasars. Each spectrum samples a narrow sightline. Reconstructing the structure between sightlines is an inverse problem.</p>

    <h3>DeepCHART</h3>
    <p>My collaborators and I developed a variational autoencoder with a 3D U-Net to reconstruct the dark matter density field from sparse forest spectra. We train the network on GPUs using mock spectra drawn from hydrodynamical simulations, with noise and sightline spacing chosen to resemble real surveys. In mock surveys, adding galaxy positions improves the reconstruction. We check both the spatial maps and the clustering of the recovered matter.</p>
    <p class="project-links"><a href="{{ '/publications/#deepchart' | relative_url }}">DeepCHART paper</a><a href="https://github.com/soumak-maitra/DeepCHART">DeepCHART code</a></p>

    <h3>Large-volume Lyman-α forest mocks</h3>
    <p>Survey analyses need synthetic spectra that cover large volumes and still capture the physics of gas on small scales. We use a 3D U-Net trained on IllustrisTNG and FLAMINGO simulations to generate mock forests. These mocks provide a way to test survey analyses at scales where high-resolution hydrodynamical simulations are expensive.</p>
    <p class="project-links"><a href="{{ '/publications/#forest-mocks' | relative_url }}">Lyman-α forest mocks preprint</a></p>
  </section>

  <section id="research-reionization-heading" class="research-theme" aria-labelledby="reionization">
    <h2 id="reionization">Tracing cosmic reionization</h2>
    <p>As the first ionizing sources changed intergalactic hydrogen from neutral to ionized, the change proceeded unevenly. The sizes and locations of ionized regions contain information that a measurement of the average neutral fraction misses.</p>

    <h3>TORRCH</h3>
    <p>In the original study, we train a 3D U-Net on mock galaxy surveys from Sherwood-Relics simulations. We use two tracers: galaxies that emit Lyman-α and galaxies selected independently of that emission. Combining the two helps recover the spatial pattern of neutral hydrogen, with reconstruction quality depending on how completely the surveys sample the galaxies.</p>
    <p>In a separate study, we apply the same trained network to the independent THESAN-1 radiation-hydrodynamical simulation without retraining or recalibration. Reconstructions that combine Lyman-α emitters and ultraviolet-selected galaxies recover the large-scale pattern of neutral hydrogen about as well in THESAN-1 as in Sherwood-Relics, despite differences in how the simulations model gas, galaxies, and ionizing sources.</p>
    <p class="project-links"><a href="{{ '/publications/#torrch' | relative_url }}">Original Sherwood-Relics preprint</a><a href="{{ '/publications/#torrch-thesan' | relative_url }}">THESAN-1 generalisation preprint</a></p>

    <h3>Galaxy clustering and the 21-cm forest</h3>
    <p>We use the bispectrum, a three-point statistic in Fourier space, to test whether the clustering of Lyman-α emitters can distinguish different arrangements of ionized regions. In related work, we use absorption at the 21-cm line to study the temperature of neutral gas. We compare the power spectrum of that absorption with simulations and test whether a U-Net and boosted trees can recover gas properties from noisy spectra.</p>
    <p class="project-links"><a href="{{ '/publications/#emitter-bispectrum' | relative_url }}">Lyman-α emitter bispectrum paper</a><a href="{{ '/publications/#forest-without-trees' | relative_url }}">21-cm power spectrum preprint</a><a href="{{ '/publications/#neutral-igm-inference' | relative_url }}">21-cm inference paper</a></p>
  </section>

  <section class="research-theme" aria-labelledby="inference">
    <h2 id="inference">Inferring the physics of intergalactic gas</h2>

    <h3>Warm dark matter and quasar proximity zones</h3>
    <p>At redshift 6, much of the Lyman-α forest is opaque, but a quasar’s ionizing radiation lets some light through the surrounding gas. We use simulations to compare how the transmitted flux fluctuates in these proximity zones under warm and cold dark matter models. The warm dark matter models show weaker fluctuations on some scales even after the gas has been heated by ionizing radiation. The size of the effect depends on how ionized the gas was before the quasar turned on.</p>
    <p class="project-links"><a href="{{ '/publications/#warm-dark-matter-proximity-zones' | relative_url }}">Warm dark matter preprint</a></p>

    <h3>Information-maximising neural networks</h3>
    <p>Different thermal histories and cosmologies can leave similar signatures in the Lyman-α forest. We train a network on simulated spectra to compress Fourier-space data into summaries that retain information about the parameters of interest. We compare these parameter estimates with Bayesian constraints from Markov chain Monte Carlo applied to the flux power spectrum. We also test how spectral noise and resolution affect the estimates.</p>
    <p class="project-links"><a href="{{ '/publications/#imnn' | relative_url }}">Information-maximising neural network paper</a></p>

    <h3>Higher-order clustering of absorbers</h3>
    <p>Two-point correlations describe how often absorbers occur in pairs at a given separation. Three-point correlations measure additional structure in absorber triplets. I measure these statistics along quasar sightlines, use bootstrap resampling to estimate uncertainty, and use hydrodynamical simulations to study clustering across nearby sightlines. Comparing observations and simulations helps assess how the clustering depends on the thermal and ionization state of the gas.</p>
    <p class="project-links"><a href="{{ '/publications/#higher-order-clustering' | relative_url }}">Higher-order clustering proceedings</a><a href="{{ '/publications/#quasar-triplets' | relative_url }}">Projected quasar triplets paper</a><a href="{{ '/publications/#redshift-evolution' | relative_url }}">Redshift evolution paper</a></p>
  </section>
</div>
</div>
