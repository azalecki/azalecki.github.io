---
layout: page
title: Personal
img: assets/img/thumbnails/forestpreserve_crop.png
importance: 1
category: maps
---

<link rel="stylesheet" href="https://unpkg.com/photoswipe@5/dist/photoswipe.css">
<link rel="stylesheet" href="https://unpkg.com/photoswipe-dynamic-caption-plugin/photoswipe-dynamic-caption-plugin.css">


<style>
.pswp-gallery {
  column-count: 2;       /* always 2 columns */
  column-gap: 15px;
}
.pswp-gallery a {
  display: block;
  margin-bottom: 15px;
  break-inside: avoid;   /* keeps each image from splitting across columns */
}
.pswp-gallery a.wide {
  column-span: all;      /* landscape maps stretch across the full gallery width */
}
.pswp-gallery img {
  width: 100%;
  height: auto;          /* natural aspect ratio, no cropping */
  border-radius: 4px;
  display: block;
}
/* Captions live in the HTML but are only shown inside the lightbox */
.pswp-caption-content {
  display: none;
}
</style>


## Burlington's Housing Crisis

<div class="pswp-gallery">

  <a href="/assets/img/burlington/Burlington_medium.png"
     data-pswp-width="2120" data-pswp-height="3000" data-cropped="true"
     target="_blank">
    <img src="/assets/img/burlington/Burlington_medium.png" alt="Description of image 4" />
    <span class="pswp-caption-content">
      <strong>Image 4 title</strong><br>Caption text here.
    </span>
  </a>
</div>

## Forest Preserves of the Far Northwest Side

<div class="pswp-gallery">

  <a href="/assets/img/forestpreserves/ForestPreservesoftheFarNorthwestSide_medium.png"
     data-pswp-width="2120" data-pswp-height="3000" data-cropped="true"
     target="_blank">
    <img src="/assets/img/forestpreserves/ForestPreservesoftheFarNorthwestSide_medium.png" alt="Description of image 4" />
    <span class="pswp-caption-content">
      <strong>Image 4 title</strong><br>Caption text here.
    </span>
  </a>
</div>


## Experiments

<div class="pswp-gallery">

  <a href="/assets/img/southhero/southhero_medium.png"
     data-pswp-width="2120" data-pswp-height="3000" data-cropped="true"
     target="_blank">
    <img src="/assets/img/southhero/southhero_medium.png" alt="Description of image 4" />
    <span class="pswp-caption-content">
      <strong>Image 4 title</strong><br>Caption text here.
    </span>
  </a>

  <a href="/assets/img/vtform/vturbanforms.png"
     data-pswp-width="2120" data-pswp-height="3000" data-cropped="true"
     target="_blank">
    <img src="/assets/img/vtform/vturbanforms.png" alt="Description of image 4" />
    <span class="pswp-caption-content">
      <strong>Image 4 title</strong><br>Caption text here.
    </span>
  </a>
</div>

<script type="module">
  import PhotoSwipeLightbox from 'https://unpkg.com/photoswipe@5/dist/photoswipe-lightbox.esm.min.js';
  import PhotoSwipe from 'https://unpkg.com/photoswipe@5/dist/photoswipe.esm.min.js';
  import PhotoSwipeDynamicCaption from 'https://unpkg.com/photoswipe-dynamic-caption-plugin/photoswipe-dynamic-caption-plugin.esm.js';

  const lightbox = new PhotoSwipeLightbox({
    gallery: '.pswp-gallery',   // class selector: every matching div becomes its own gallery
    children: 'a',
    pswpModule: PhotoSwipe
  });

  const captionPlugin = new PhotoSwipeDynamicCaption(lightbox, {
    type: 'auto'
  });

  lightbox.init();
</script>