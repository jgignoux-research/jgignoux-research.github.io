---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 1
distinct_sections: true
seo_description: "Publications of Jérémie Gignoux in development and public economics: agriculture, education, social policies, natural disasters and inequality of opportunity."
---

{% include bib_search.liquid %}

<div class="publications">

<h2>Journal articles</h2>

{% bibliography --query @article %}

<h2>Book chapters</h2>

{% bibliography --query @incollection %}

</div>
