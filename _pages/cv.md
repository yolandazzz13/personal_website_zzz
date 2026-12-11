---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 2
_styles: |
  .cv-links {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    align-items: center;
    margin: 1.5rem 0;
  }
  .cv-download {
    display: inline-block;
    padding: 0.65rem 1rem;
    border: 1px solid currentColor;
    border-radius: 4px;
    font-weight: 500;
  }
---

{% assign cv_url = site.data.socials.cv_pdf | relative_url %}

<div class="cv-links">
  <a class="cv-download" href="{{ cv_url }}" download="Yolanda_Zhou_CV.pdf">Download CV (PDF)</a>
  <a href="{{ cv_url }}" target="_blank" rel="noopener noreferrer">Open CV in a new tab</a>
</div>
