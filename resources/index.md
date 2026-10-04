---
title: Resources
nav:
  order: 4
  tooltip: Lab data, tools, and bioinformatics education
---

# {% include icon.html icon="fa-solid fa-toolbox" %}Resources

Explore data resources and tools maintained or developed by the Dong Lab, along with recommended resources for learning bioinformatics.

{% include section.html %}

## Data

<div class="resource-cards">
{% for resource in site.data.resources %}
  {% if resource.category == "Data" %}
    {% include card.html
      style="small"
      title=resource.title
      title_link=false
      link=resource.link
      image=resource.image
      description=resource.description
      buttons=resource.buttons
    %}
  {% endif %}
{% endfor %}
</div>

{% include section.html %}

## Tools

<div class="resource-cards">
{% for resource in site.data.resources %}
  {% if resource.category == "Tools" %}
    {% include card.html
      style="small"
      title=resource.title
      title_link=false
      link=resource.link
      image=resource.image
      description=resource.description
      buttons=resource.buttons
    %}
  {% endif %}
{% endfor %}
</div>

{% include section.html %}

## Bioinformatics Education

These external resources are highly recommended for learning data visualization, statistics, and genomics.

<h3 class="education-title"><span class="tag">Data visualization</span> Points of View</h3>

The *Nature Methods* column series on data visualization, published from 2010 to 2016 and renewed in 2026.

[Read the 2026 article](https://www.nature.com/articles/s41592-026-03143-5)

<h3 class="education-title"><span class="tag">Statistics</span> Points of Significance</h3>

The *Nature Methods* column series on statistics, beginning in 2013.

[Browse the collection](https://www.nature.com/collections/qghhqm/pointsofsignificance)

<h3 class="education-title"><span class="tag">Genomics</span> PH525x Biomedical Data Science</h3>

Learning materials for the PH525x Biomedical Data Science series.

[Read the online book](https://genomicsclass.github.io/book/)
