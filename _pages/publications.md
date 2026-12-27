---
layout: page
permalink: /publications/
title: Publications
description: Publications in reversed chronological order.
nav: true
nav_order: 2
---

<style>
  .post-header .post-title { display: none; }
  .publications ol.bibliography li .author em {
    font-style: normal;
    font-weight: 700;
    border-bottom: none;
    text-decoration: none;
  }
</style>

<!-- _pages/publications.md -->
<div class="publications">

<h2>Preprints</h2>
{% bibliography --query @article %}

<h2>Conference Proceedings</h2>
{% bibliography --query @inproceedings %}

#<h2>Thesis</h2>
#{% bibliography --query @phdthesis %}

</div>
