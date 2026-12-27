---
layout: page
permalink: /publications/
title: Publications
description: Publications in reversed chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<div class="publications">

<h2>Preprints</h2>
{% bibliography --query @article %}

<h2>Conference Proceedings</h2>
{% bibliography --query @inproceedings %}

</div>
