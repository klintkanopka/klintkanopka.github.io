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
<div class="publications">

{% comment %}
refs.bib is pulled from github.com/klintkanopka/cv at build time and also holds
other categories (talks, briefs, chapters); only list papers, preprints, and software.
The category keyword must come first in the keywords field (e.g. {paper,selected}).
{% endcomment %}
{% bibliography --query @*[keywords~=^(paper|preprint|software)] %}

</div>
