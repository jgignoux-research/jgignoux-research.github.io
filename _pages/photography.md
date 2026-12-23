---
layout: page
permalink: /photography/
title: Photography
description: Photographic documentation of fieldwork
nav: true
nav_order: 5

# Photos are in assets/img/photography/ (light versions only, about 1000 pixels wide).
# "columns" lists the photos of each column, from top to bottom; "wide" is a full-width photo below them.
# "fill: true" lets a photo adjust its height so that both columns end at the same level.
galleries:
  - title: Oil palm plantations
    columns:
      - - { file: plantation-1.jpg, w: 1000, h: 663, alt: "Two men on motorbikes fitted with baskets on a track through an oil palm plantation, next to harvested fruit bunches" }
        - { file: plantation-2.jpg, w: 1000, h: 663, alt: "Worker wearing a conical hat and holding tools among felled oil palms" }
        - { file: plantation-3.jpg, w: 1000, h: 663, alt: "Man walking past a cleared plantation, with another man sitting on a motorbike fitted with baskets" }
      - - { file: plantation-4.jpg, w: 1000, h: 1357, fill: true, alt: "Man using a long pole to reach the top of an oil palm" }
        - { file: plantation-5.jpg, w: 1000, h: 663, alt: "Three men resting in a wooden shelter" }
  - title: Cities
    columns:
      - - { file: city-1.jpg, w: 1000, h: 663, alt: "Houses with tin and tiled roofs along a canal bank" }
      - - { file: city-2.jpg, w: 1000, h: 663, alt: "Canal lined with trees and houses" }
    wide: { file: city-3.jpg, w: 1400, h: 928, alt: "Low-rise neighbourhood along railway tracks, with a tower block and an elevated road" }

_styles: >
  .photo-columns { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 14px; }
  .photo-column { display: flex; flex-direction: column; gap: 14px; }
  .photo-gallery img { display: block; width: 100%; height: auto; cursor: zoom-in; }
  .photo-gallery { margin-bottom: 2.5rem; }
  @media (min-width: 577px) { .photo-gallery img.photo-fill { flex: 1 1 0; min-height: 0; object-fit: cover; object-position: bottom; } }
  @media (max-width: 576px) { .photo-columns { grid-template-columns: 1fr; } }
distinct_sections: true
seo_description: "Photographs by Jérémie Gignoux from fieldwork in Indonesia: oil palm plantations and cities."
---

I have started documenting the field work I conduct for my research projects with photographs. These were taken during field missions in Indonesia.

{% for gallery in page.galleries %}

<h2>{{ gallery.title }}</h2>
<div class="photo-gallery">
<div class="photo-columns">
{% for column in gallery.columns %}<div class="photo-column">
{% for p in column %}<img{% if p.fill %} class="photo-fill"{% endif %} src="{{ '/assets/img/photography/' | append: p.file | relative_url }}" width="{{ p.w }}" height="{{ p.h }}" alt="{{ p.alt }}" loading="lazy" data-zoomable>
{% endfor %}</div>
{% endfor %}</div>
{% if gallery.wide %}{% assign p = gallery.wide %}<img src="{{ '/assets/img/photography/' | append: p.file | relative_url }}" width="{{ p.w }}" height="{{ p.h }}" alt="{{ p.alt }}" loading="lazy" data-zoomable>
{% endif %}</div>
{% endfor %}

Do not hesitate to [contact me](mailto:jeremie.gignoux@psemail.eu) if you would like to learn more.
