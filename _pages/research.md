---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
description: Optimization, uncertainty, and reliable decisions in energy and transportation systems.
_styles: |
  /* 930px × 1.3; scoped to the Research page. */
  .container {
    max-width: 1209px;
  }
  .research-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.75rem;
    margin: 2rem 0;
  }
  .research-card {
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow: hidden;
    color: var(--global-text-color);
    background: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-radius: 0.4rem;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.1);
    text-decoration: none;
  }
  .research-card-main {
    display: flex;
    flex-direction: column;
    flex: 1;
    color: inherit;
    text-decoration: none;
  }
  .research-card-main[href]:hover {
    color: inherit;
    text-decoration: none;
  }
  .research-card-main[href]:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: -3px;
  }
  .research-resource-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    padding: 0 1.25rem 1.25rem;
  }
  .research-resource-links a {
    display: inline-flex;
    align-items: center;
    min-height: 2.5rem;
    padding: 0.35rem 0.65rem;
    border: 1px solid currentColor;
    border-radius: 0.25rem;
    font-size: 0.875rem;
    line-height: 1.4;
  }
  .research-resource-links a:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 3px;
  }
  .research-card img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 8 / 5;
    object-fit: contain;
    background: #fff;
  }
  .research-card-body {
    display: flex;
    flex-direction: column;
    flex: 1;
    padding: 1.25rem;
  }
  .research-card h2 {
    margin: 0 0 0.85rem;
    font-size: 1.35rem;
    font-weight: 500;
    line-height: 1.3;
  }
  .research-card-summary {
    margin: 0;
    font-size: 1rem;
    line-height: 1.55;
  }
  .research-image-credit {
    margin: 0;
    padding: 0 1.25rem 1rem;
    font-size: 0.875rem;
    line-height: 1.4;
  }
  @media (max-width: 800px) {
    .research-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @media (max-width: 575px) {
    .research-grid { grid-template-columns: minmax(0, 1fr); }
  }
---

<div class="research-grid">
  {% assign projects = site.projects | sort: "importance" %}
  {% for project in projects %}
  <article id="{{ project.slug }}" class="research-project research-card">
    {% assign pdf_url = project.pdf | default: "" | strip %}
    {% assign pdf_available = false %}
    {% if pdf_url != "" %}
      {% if pdf_url contains '://' %}
        {% assign pdf_href = pdf_url %}
        {% assign pdf_available = true %}
      {% else %}
        {% assign pdf_file = site.static_files | where: "path", pdf_url | first %}
        {% if pdf_file %}
          {% assign pdf_href = pdf_url | relative_url %}
          {% assign pdf_available = true %}
        {% endif %}
      {% endif %}
    {% endif %}
    {% if pdf_available %}
    <a class="research-card-main" href="{{ pdf_href | escape }}" target="_blank" rel="noopener noreferrer" aria-labelledby="{{ project.slug }}-title">
    {% else %}
    <div class="research-card-main">
    {% endif %}
      <img src="{{ project.image | relative_url }}" alt="{{ project.image_alt | escape }}" width="640" height="400" loading="lazy">
      <div class="research-card-body">
        <h2 id="{{ project.slug }}-title">{{ project.title }}</h2>
        <p class="research-card-summary">{{ project.summary }}</p>
      </div>
    {% if pdf_available %}
    </a>
    {% else %}
    </div>
    {% endif %}
    {% if project.image_credit %}
      <p class="research-image-credit">Image:
        {% if project.image_credit_url %}
          <a href="{{ project.image_credit_url | escape }}" target="_blank" rel="noopener noreferrer">{{ project.image_credit | escape }}</a>
        {% else %}
          {{ project.image_credit | escape }}
        {% endif %}
      </p>
    {% endif %}
    {% capture resource_links %}
      {% if pdf_available %}
        <a href="{{ pdf_href | escape }}" target="_blank" rel="noopener noreferrer">{{ project.pdf_label | default: "Paper" | escape }}</a>
      {% endif %}
      {% for resource in project.resources %}
        {% assign resource_url = resource.url | default: "" | strip %}
        {% assign resource_label = resource.label | default: "" | strip %}
        {% assign resource_available = false %}
        {% if resource_url != "" and resource_label != "" %}
          {% if resource_url contains '://' %}
            {% assign resource_href = resource_url %}
            {% assign resource_available = true %}
          {% else %}
            {% assign resource_file = site.static_files | where: "path", resource_url | first %}
            {% if resource_file %}
              {% assign resource_href = resource_url | relative_url %}
              {% assign resource_available = true %}
            {% endif %}
          {% endif %}
        {% endif %}
        {% if resource_available %}
          <a href="{{ resource_href | escape }}" target="_blank" rel="noopener noreferrer">{{ resource_label | escape }}</a>
        {% endif %}
      {% endfor %}
    {% endcapture %}
    {% assign resource_links = resource_links | strip %}
    {% if resource_links != "" %}
      <nav class="research-resource-links" aria-label="Resources for {{ project.title | escape }}">{{ resource_links }}</nav>
    {% endif %}
  </article>
  {% endfor %}
</div>
