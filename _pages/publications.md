---
layout: academic
title: "Publications"
classes: academic-site
permalink: /publications/
description: "Journal articles, preprints, and conference proceedings by Soumak Maitra and collaborators."
lead: "Journal articles, preprints, and conference proceedings."
---

{% assign publications = site.data.publications | sort: "sort_date" | reverse %}
{% assign years = publications | group_by_exp: "paper", "paper.sort_date | slice: 0, 4" %}
{% assign ads_profile = site.author.links | where: "label", "NASA ADS" | first %}

<div class="section-layout">
  <nav class="section-nav" aria-label="Publication years">
    <h2>Browse by year</h2>
    <ul>
      {% for year in years %}
        <li><a href="#year-{{ year.name }}">{{ year.name }}</a></li>
      {% endfor %}
    </ul>
    <a href="{{ ads_profile.url | escape }}">NASA ADS library</a>
  </nav>

  <div class="publication-years">
    {% for year in years %}
      <section class="publication-year" aria-labelledby="year-{{ year.name }}">
        <h2 id="year-{{ year.name }}">{{ year.name }}</h2>
        <ul class="publication-list" role="list">
          {% for paper in year.items %}
            <li id="{{ paper.id }}">
              <p class="publication-type">{{ paper.type | escape }}</p>
              <h3 id="{{ paper.id }}-title">{{ paper.title | escape }}</h3>
              <p class="publication-authors">
                {%- for author in paper.authors -%}
                  {%- if author == site.author.name -%}
                    <strong>{{ author | escape }}</strong>
                  {%- else -%}
                    {{ author | escape }}
                  {%- endif -%}
                  {%- unless forloop.last %}, {% endunless -%}
                {%- endfor -%}
              </p>
              {% if paper.venue %}<p class="publication-venue">{{ paper.venue | escape }}</p>{% endif %}
              <div class="project-links">
                {% if paper.doi %}
                  <a id="{{ paper.id }}-journal" href="https://doi.org/{{ paper.doi | escape }}" aria-labelledby="{{ paper.id }}-journal {{ paper.id }}-title">Journal</a>
                {% elsif paper.published_url %}
                  <a id="{{ paper.id }}-proceedings" href="{{ paper.published_url | escape }}" aria-labelledby="{{ paper.id }}-proceedings {{ paper.id }}-title">Proceedings PDF</a>
                {% endif %}
                {% if paper.arxiv %}
                  <a id="{{ paper.id }}-arxiv" href="https://arxiv.org/abs/{{ paper.arxiv | escape }}" aria-labelledby="{{ paper.id }}-arxiv {{ paper.id }}-title">arXiv</a>
                {% endif %}
                {% if paper.ads %}
                  <a id="{{ paper.id }}-ads" href="{{ paper.ads | escape }}" aria-labelledby="{{ paper.id }}-ads {{ paper.id }}-title">NASA ADS</a>
                {% endif %}
              </div>
            </li>
          {% endfor %}
        </ul>
      </section>
    {% endfor %}
  </div>
</div>
