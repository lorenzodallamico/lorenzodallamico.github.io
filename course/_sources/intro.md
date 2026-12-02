---
myst:
  html_meta:
    description: "Codebook and lecture notes for the course Complessità nei sistemi sociali (Laurea Magistrale in Fisica dei Sistemi Complessi, Università di Torino)."
---

# Complessità nei sistemi sociali

<div class="hero">
  <img src="_static/logo.png" alt="A starling murmuration at sunset" class="hero-img">
  <div class="hero-text">
    <p class="hero-kicker">Laurea Magistrale in Fisica dei Sistemi Complessi · Università di Torino</p>
    <p class="hero-title">Lecture notes &amp; Python codebook</p>
    <p class="hero-author">Lorenzo Dall'Amico, PhD · ISI Foundation</p>
  </div>
</div>

This site collects the **lecture notes** and the **Python notebooks** of the course. Each part of the codebook
follows one chapter of the notes: the notes give the theory, the notebooks show how to put it into practice on
synthetic and real-world networks.

::::{grid} 1 2 2 2
:gutter: 3

:::{grid-item-card} {fas}`book-open` Lecture notes
:link: notes
:link-type: doc
:class-card: card-accent

Read online or download the full notes (PDF), or a single chapter.
:::

:::{grid-item-card} {fab}`python` Setting up Python
:link: python
:link-type: doc

Install the environment to run the notebooks on your machine.
:::
::::

## Course map

::::{grid} 1 2 3 3
:gutter: 3

:::{grid-item-card} 2 · Networks and graphs
:link: 01_intro/net1
:link-type: doc

Loading graphs, sparse matrices, degree, paths, clustering, centrality and assortativity.
+++
<a href="notes/02_networks_and_graphs.pdf" target="_blank">Notes, ch. 2 (PDF)</a>
:::

:::{grid-item-card} 3 · Random graphs
:link: 02_rdn/net3
:link-type: doc

Erdős–Rényi, configuration model, stochastic block model, Barabási–Albert and Watts–Strogatz.
+++
<a href="notes/03_random_graphs.pdf" target="_blank">Notes, ch. 3 (PDF)</a>
:::

:::{grid-item-card} 4 · Temporal graphs
:link: 03_temp/TemporalNet
:link-type: doc

SocioPatterns data, reachability, burstiness, activity-driven and attractiveness models.
+++
<a href="notes/04_temporal_graphs.pdf" target="_blank">Notes, ch. 4 (PDF)</a>
:::

:::{grid-item-card} 5 · Network robustness
:link: 04_perc/spectral
:link-type: doc

Spectra of random graphs, percolation, targeted attacks, cascades and weak ties.
+++
<a href="notes/05_network_robustness.pdf" target="_blank">Notes, ch. 5 (PDF)</a>
:::

:::{grid-item-card} 6 · Epidemics
:link: 05_sir/SIR
:link-type: doc

SIR on networks, epidemic threshold, vaccination strategies, weak ties and communities.
+++
<a href="notes/06_epidemics.pdf" target="_blank">Notes, ch. 6 (PDF)</a>
:::

:::{grid-item-card} 7 · Diffusion and graph Laplacian
:link: 06_GFT/GFT
:link-type: doc

Heat diffusion, graph Fourier transform, Tikhonov regularization and graph filters.
+++
<a href="notes/07_diffusion_and_graph_laplacian.pdf" target="_blank">Notes, ch. 7 (PDF)</a>
:::

:::{grid-item-card} 8 · Community detection
:link: 07_CD/CD
:link-type: doc

Modularity and Louvain, Bayesian inference in the SBM, spectral clustering.
+++
<a href="notes/08_community_detection.pdf" target="_blank">Notes, ch. 8 (PDF)</a>
:::
::::

```{admonition} Code and data
:class: note
All data sets and the helper functions in `src/` are available in the
[GitHub repository](https://github.com/lorenzodallamico/CSS). Each notebook can be downloaded with the
{fas}`download` button at the top of its page.
```
