---
# Old AcademicPages version, replaced by the v2 homepage (/index.html).
# Kept in the repo but not built. To bring it back, delete the next line
# (and remove this URL from redirect_from in /index.html).
published: false
layout: archive
title: "Fun"
permalink: /fun/
author_profile: true
---

{% include base_path %}

Fun fact about me:  
I’m a huge roller coaster fanatic. I still haven’t found one that can actually make me scream.

I also enjoy travel, soccer, and photography.

<style>
  .fun-masonry{
    column-count: 3;
    column-gap: 14px;
    margin-top: 1rem;
  }
  .fun-masonry a{
    break-inside: avoid;
    display: block;
    margin-bottom: 14px;
  }
  .fun-masonry img{
    width: 100%;
    height: auto;
    display: block;
    border-radius: 12px;
  }
  @media (max-width: 1100px){
    .fun-masonry{ column-count: 2; }
  }
  @media (max-width: 700px){
    .fun-masonry{ column-count: 1; }
  }
</style>

<div class="fun-masonry">
  <a href="/images/01.jpg" target="_blank" rel="noopener noreferrer">
    <img src="/images/01.jpg" alt="Photo 01">
  </a>
  <a href="/images/02.jpg" target="_blank" rel="noopener noreferrer">
    <img src="/images/02.jpg" alt="Photo 02">
  </a>
  <a href="/images/03.jpg" target="_blank" rel="noopener noreferrer">
    <img src="/images/03.jpg" alt="Photo 03">
  </a>
  <a href="/images/04.jpg" target="_blank" rel="noopener noreferrer">
    <img src="/images/04.jpg" alt="Photo 04">
  </a>
  <a href="/images/06.jpg" target="_blank" rel="noopener noreferrer">
    <img src="/images/06.jpg" alt="Photo 06">
  </a>
</div>
