---
layout: page
permalink: /publications/
title: publications
description: An automatically generated list of my publications and preprints, courtesy of a BibTeX file
nav: true
nav_order: 4
---

For a more detailed account of my work, please see my [CV](/assets/pdf/kanopkacv.pdf) or [Google Scholar](https://scholar.google.com/citations?user=R9BC0sYAAAAJ&hl=en) page.

<!-- _pages/publications.md -->
<nav class="pub-jump" aria-label="Publication sections">
  Jump to: <a href="#papers">Papers</a> · <a href="#preprints">Preprints</a> · <a href="#software">Software</a>
</nav>

<div class="publications">

<h2 id="papers" class="pub-section">Papers</h2>
{% bibliography --query @*[keywords^=paper] %}

<h2 id="preprints" class="pub-section">Preprints</h2>
{% bibliography --query @*[keywords^=preprint] %}

<h2 id="software" class="pub-section">Software</h2>
{% bibliography --query @*[keywords^=software] %}

</div>
