---
layout: page
permalink: /publications/
title: publications
description: (*) denotes equal contribution. 
years: [2027, 2026, 2025, 2024, 2023, 2018]
nav: true
nav_order: 1
---
<!-- _pages/publications.md -->
<div class="publications">

{%- for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f {{ site.scholar.bibliography }} -q @*[year={{y}}]* %}
{% endfor %}

</div>
