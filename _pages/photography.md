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
  .photo-gallery a { display: block; cursor: zoom-in; }
  .photo-gallery img { display: block; width: 100%; height: auto; }
  .photo-gallery { margin-bottom: 2.5rem; }
  @media (min-width: 577px) { .photo-gallery a.photo-fill { flex: 1 1 0; min-height: 0; } .photo-gallery a.photo-fill img { height: 100%; object-fit: cover; object-position: bottom; } }
  @media (max-width: 576px) { .photo-columns { grid-template-columns: 1fr; } }
  .slideshow-button { margin-bottom: 2rem; background: none; border: 1px solid var(--global-theme-color); border-radius: 4px; color: var(--global-theme-color); padding: 0.35rem 0.9rem; cursor: pointer; }
  .slideshow-button:hover { background: var(--global-theme-color); color: var(--global-bg-color); }
  .pswp--ui-visible .pswp__bg { opacity: 0.96 !important; transition: opacity 0.2s; }
  .pswp::after { content: "© Jérémie Gignoux. All rights reserved."; position: absolute; bottom: 12px; left: 50%; transform: translateX(-50%); padding: 0.2rem 0.7rem; border-radius: 4px; background: rgba(0, 0, 0, 0.65); color: #fff; font-size: 0.8rem; white-space: nowrap; pointer-events: none; z-index: 1; }
images:
  photoswipe: true # opens the photos in a slideshow (arrows, keyboard, swipe)
distinct_sections: true
seo_description: "Photographs by Jérémie Gignoux from fieldwork in Indonesia: oil palm plantations and cities."
---

I have started documenting the field work I conduct for my research projects with photographs. These were taken during field missions in Indonesia.

<button type="button" class="slideshow-button" onclick="document.querySelector('.pswp-gallery a').click()">View as a slideshow</button>

<div class="pswp-gallery">
{% for gallery in page.galleries %}

<h2>{{ gallery.title }}</h2>
<div class="photo-gallery">
<div class="photo-columns">
{% for column in gallery.columns %}<div class="photo-column">
{% for p in column %}<a{% if p.fill %} class="photo-fill" data-cropped="true"{% endif %} href="{{ '/assets/img/photography/' | append: p.file | relative_url }}" data-pswp-width="{{ p.w }}" data-pswp-height="{{ p.h }}"><img src="{{ '/assets/img/photography/' | append: p.file | relative_url }}" width="{{ p.w }}" height="{{ p.h }}" alt="{{ p.alt }}" loading="lazy"></a>
{% endfor %}</div>
{% endfor %}</div>
{% if gallery.wide %}{% assign p = gallery.wide %}<a href="{{ '/assets/img/photography/' | append: p.file | relative_url }}" data-pswp-width="{{ p.w }}" data-pswp-height="{{ p.h }}"><img src="{{ '/assets/img/photography/' | append: p.file | relative_url }}" width="{{ p.w }}" height="{{ p.h }}" alt="{{ p.alt }}" loading="lazy"></a>
{% endif %}</div>
{% endfor %}
</div>

© Jérémie Gignoux. All rights reserved.

Do not hesitate to <a href="#" class="mail" data-u="jeremie.gignoux" data-d="psemail.eu">contact me</a> if you would like to learn more.
