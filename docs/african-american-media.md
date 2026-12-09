---
layout: default
title: "African American Media"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "African American Media sampling windows, weekly downloader counts and geographic observations"
---

{::nomarkdown}
{% include media-report-heading.html %}
{:/}

[African American Media results](../index.html)

# African American Media

{% assign publication = site.data.publication -%}
{% assign cohorts = publication.samples | group_by_exp: 'sample', 'sample.start | slice: 0, 4' | sort: 'name' -%}
{% assign release = '../releases/' | append: publication.release | append: '/' -%}

## Set definition

<span id="black-led"></span>The historical roster covers works produced by a U.S. company that feature African American characters, actors, creators, or storylines. Co-productions qualify when a major partner is a U.S. production company. Works produced exclusively outside the U.S. fall outside this roster.

**{{ publication.sample_count }} samples and {{ publication.weekly_observations }} weekly observations**, from {{ publication.start }} to {{ publication.end }}. Each cohort below groups samples by the year its observation window began. The four Mellon 7.7 studies identify their own September 2026 selection rules. The romance study used the broader Round 3 Black-led cohort of 382 media objects.

| Cohort | Samples |
| --- | ---: |
{% for cohort in cohorts -%}
| {{ cohort.name }} | {{ cohort.size }} |
{% endfor %}

<div style="height: 50px;"></div>

## Graphs

Each line follows one sample from its first observed week. All ten cohort figures use the same vertical scale. Values are raw cumulative-prefix downloader counts. Gaps mark missing observations. Select a line to highlight it, or open the weekly values for exact counts and coverage.

{% for cohort in cohorts %}
### {{ cohort.name }}

{% assign name = 'collection-weekly-' | append: cohort.name -%}
{% assign svg = name | append: '.svg' -%}
{::nomarkdown}
<figure class="aam-graph">
{% include {{ svg }} %}
<figcaption>{{ cohort.name }} cohort. <a href="{{ release }}{{ svg }}">Download SVG</a> · <a href="{{ release }}{{ name }}.csv">Weekly values (CSV)</a> · <a href="{{ name }}.html">Observation windows and coverage</a>.</figcaption>
</figure>
{:/}
{% endfor %}

{::nomarkdown}
{% include collection-comparison.html %}
{:/}

## Tables

The archived aggregate and itemized tables report their own observation dates. The geographic tables give the U.S. week checkpoints and regional shares for Africa and Asia. The dated roster records the window used for each sample in the graphs above.

{% include blackled-meta-collection-table.html %}
<div style="height: 50px;"></div>

{% include blackled-media-objects-table.html %}
<div style="height: 50px;"></div>

{% include black-led-geo-slices-usa-weeks-1-5-15.html %}
<div style="height: 50px;"></div>

{% include black-led-geo-slices-africa.html %}
<div style="height: 50px;"></div>

{% include black-led-geo-slices-asia.html %}

### Maps

<script defer src="../resources/izzi-leaflet-map-geojson.js"></script>

{% include blackled-image-table.md %}

## Data and method

- [Sample roster and observation windows (CSV)]({{ release }}roster.csv)
- [Weekly downloader counts and coverage (CSV)]({{ release }}weekly.csv)
- [Country counts and worldwide shares for the paired samples (CSV)]({{ release }}countries.csv)
- [Dated manifest with source revisions, checksums and renderer (JSON)]({{ release }}manifest.json)
- [Earlier normalized weekly graph (SVG)](https://raw.githubusercontent.com/alpha60-devops/alpha60-results-african-american-media/7cd48d36c47bfdaa656aeb0937c55dbd55d4cd79/_includes/blackled-downloads-by-week-normalized-start.svg)
- [JSON field documentation](data-json.2026.html)

Annual audits match the sample key and both observation dates. When the dates differ, the roster links to the collection’s cumulative measurements. Weekly values use the reported cumulative counts through each week. The same torrent can contribute in successive weeks.

### Commentary, Questions

#### Africa 60 Most Popular

The historical commentary highlighted *The Lovebirds* and *Queen Charlotte* in its discussion of African circulation. The [romance study](romance-genre.html) gives the observation windows, country weights and denominators used in its broader comparison.
