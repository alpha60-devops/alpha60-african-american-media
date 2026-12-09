---
layout: default
title: "African American Media"
author: "Benjamin De Kosnik <bkoz@gnu.org>"
description: "Analysis of African American Media peer-to-peer distribution"
---


{::nomarkdown}
<img src="resources/a60-logo-block-gray.simple.svg?sanitize=true" height="50" width="100">

<div style="height: 50px;">
</div>
{:/}


## About

These are results from sampling peer swarms associated with *media objects*
being *shared* on the internet. Here, *media objects* are instances of media
that represent a specific film, television series or episode, or recorded
event as a file or archive. *Sharing* means the BitTorrent peer-to-peer file
sharing protocol. This is part of the long-term [Alpha60](https://alpha60.co/)
project.

## African American Media

This collection covers U.S.-produced works featuring African American characters, actors, creators, or storylines. A co-production qualifies when a major partner is a U.S. production company. See the [set definition and current results](docs/african-american-media.html#set-definition).

Annual cohorts: 2017 to 2026. Observation dates vary by media object.

<div style="height: 50px;"><span id="historical-curated-black-led-roster"></span><span id="historical-african-american-media-roster"></span></div>
{% include african-american-media-objects-list.html %}
<div style="height: 50px;"></div>


## Results, Commentary
- <span id="annual-geographic-rankings"></span>[Africa-60 regional rankings](https://alpha60-devops.github.io/alpha60-results/docs/region-top-africa-60.html)
- [African American Media](docs/african-american-media.html)
- [Black Panther and Wakanda Forever: weekly and geographic comparisons](docs/african-american-media.html#weekly-comparison)
- <span id="round-3-analyses--mellon-77"></span>[Francophone countries: Lupin and Black Panther](docs/francophone.html)
- [Anglophone countries and USA production](docs/anglophone.html)
- [Romance and Africa60: the full Round 3 Black-led cohort](docs/romance-genre.html)
- [Black Panther, Ironheart and Eyes of Wakanda in Africa60](docs/wakanda-forever.html)

<div style="height: 50px;"></div>


## Data

### Forms

The [report downloads](docs/african-american-media.html#data-and-method) contain the roster, weekly observations, country counts and dated source manifest. The itemized links above open an annual audit for the same observation window or the original cumulative data.

Each form links to an example from this collection’s `data/` directory.

- [Cumulative measurements (JSON)](data/abbott-elementary-113-cumulative.json)
  - `<collection-key>-cumulative.json` — Collection totals and cumulative summaries.
- [Cumulative BTIH and media-object measurements (JSON)](data/abbott-elementary-113-cumulative-btiha-media-objects.json)
  - `<collection-key>-cumulative-btiha-media-objects.json` — Torrent/media inventory and per-BTIH cumulative measurements.
- [Cumulative network classifications (JSON)](data/abbott-elementary-113-cumulative-ip-swarm.json)
  - `<collection-key>-cumulative-ip-swarm.json` — IP-swarm and network summaries.
- [Weekly measurements (JSON)](data/abbott-elementary-113-week.json)
  - `<collection-key>-week.json` — Weekly collection, BTIH, and country measurements.
- [Geographic observations (GeoJSON)](data/abbott-elementary-113-cumulative.geojson)
  - `<collection-key>-cumulative.geojson` — Cumulative downloader and uploader geography.
- [Canonical media-object metadata (repository access required)](https://github.com/alpha60-devops/alpha60-swarm-metadata/tree/main/metadata)
  - `<collection-key>.json` — Descriptive source metadata.
- [JSON field documentation](docs/data-json.2026.html)

### [Source](https://github.com/alpha60-devops/alpha60-results-african-american-media/tree/main/data)


{::nomarkdown}
<svg width="100" height=100>
    <circle cx="20" cy="50" r="10" fill="black"/>
</svg>
{:/}
