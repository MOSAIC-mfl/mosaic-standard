# Overview: how MOSAIC fits together

MOSAIC is built from a few repositories in the [MOSAIC-mfl](https://github.com/MOSAIC-mfl)
organisation, each with one job. This page says what each one holds, how a record travels from the
catalogue to the website, and where to read more.

## The repositories

| Repository | Holds | Published as |
|---|---|---|
| [mosaic-standard](https://github.com/MOSAIC-mfl/mosaic-standard) | The metadata standard v0.2 (schemas, vocabularies, crosswalks, landscape profile schemas), the tool `mosaic_catalog` (validate, build), boundaries, the legacy of the first pipeline, and these docs | Used by the catalogue's and the API's workflows; its schemas and vocabularies are published with the catalogue |
| [catalog](https://github.com/MOSAIC-mfl/catalog) | Data only: `records/<ID>/record.yaml` (146 records) and `landscapes/<CODE>/` (landscape profiles; KEN-LVB, PER-PCL and IND-CH have map explorers) | `https://mosaic-mfl.github.io/catalog/`: `catalog.json`, `manifest.json`, `landscapes/`, the standard's `schema/`, `vocab/`, `crosswalks/`; the frozen STAC of the first pipeline at `/catalog/stac/` |
| [mosaic-api](https://github.com/MOSAIC-mfl/mosaic-api) | The API: harvests every configured source (today the MOSAIC catalogue and the CGIAR Climate Data Hub) into one model and serves it | Live on the CIAT server (port 4201), deployed by Jenkins ([deployment.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/docs/deployment.md)); a static copy of the same responses on `https://mosaic-mfl.github.io/mosaic-api/` |
| [website](https://github.com/MOSAIC-mfl/website) | The website (Astro and React) | `https://mosaic-mfl.github.io/website/` |
| [mosaic-skills](https://github.com/MOSAIC-mfl/mosaic-skills) | The assistant skills: `mosaic-contribute` (dataset records) and `mosaic-landscape-profile` (landscape pages) | Installed in Claude Code or uploaded to the Claude app |
| [landscape-data](https://github.com/MOSAIC-mfl/landscape-data) | Small files of the map explorers (tiles, GeoJSON), one folder per landscape | `https://mosaic-mfl.github.io/landscape-data/<CODE>/` |

Large explorer files (rasters, PMTiles) are on Hugging Face, in the
[MOSAIC-CGIAR](https://huggingface.co/MOSAIC-CGIAR) organisation. Part of the small files of KEN-LVB
and PER-PCL is still read from the GitHub Pages of the repositories they were migrated from (the
`site` root in their `explorer.yaml`); moving them to landscape-data changes only that root.

## How a record reaches the website

```
catalog  ──pull request──▶  Validate (the standard's validator)  ──merge──▶  Publish
                                                                              │ builds and publishes
                                                                              ▼
CDH (cdh-catalog, YAML) ───────────────┐                  https://mosaic-mfl.github.io/catalog/
                                       ▼                                      │
                       mosaic-api harvest  ◀──────────────────────────────────┘
                       (Jenkins on the CIAT server: within 15 minutes of a new catalogue,
                        and at least once a day)
                                       │
                                       ▼
                       snapshot (one JSON file, no database)  ──▶  API (FastAPI, five endpoints)
                                                                              │
                                                                              ▼
                                          website (in the browser): reads the API when a page opens
```

1. A record or profile enters the catalogue through a pull request; `Validate` runs the standard's
   validator, and a record that breaks the schema cannot be merged.
2. After the merge, `Publish` builds the catalogue with the standard's tool and publishes it on the
   catalogue's GitHub Pages.
3. Jenkins checks the published catalogue every 15 minutes; when it changed, it harvests every
   source and restarts the API. The harvest is incremental and a source that fails keeps its
   previous records.
4. The website reads the API each time a page opens, so a new record or profile needs no website
   rebuild. It talks to the API through one port with two adapters, live and static, chosen by
   `PUBLIC_MOSAIC_API_MODE` and `PUBLIC_MOSAIC_API_URL` in its deployment.

## The API

Five endpoints: `/v1/sources`, `/v1/records`, `/v1/records/{source}/{id}`, `/v1/landscapes`,
`/v1/landscapes/{code}`. `/v1/records` filters by `source`, `theme`, `landscape`, `geography`,
`data_kind`, `access`, `license` and `processing_status` (OR inside a filter, AND across, accent-
and case-insensitive) and counts every value (`include_facets=true`). Every record keeps its
provenance (source, link to the original, date read). Records of the same resource in different
sources are linked. Quality is complete or incomplete against the standard's minimum level.

The API follows a ports-and-adapters design: a new source is one adapter and one translator plus a
line in the configuration ([adding-a-source.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/docs/adding-a-source.md)).

## The standard

Version 0.2.0, built on the core of the CGIAR Climate Data Hub (v0.5.0) and adapted to MOSAIC:
living landscapes, 16 themes, an access level for every record, `processing_status` (declared,
never inferred), data dictionaries, and two levels of completeness (minimum and recommended).
Nothing is invented: what a source does not state stays empty and is listed for review in
`review/`. See [standard.md](../../docs/standard.md) and [fields.md](../../docs/fields.md).

## Landscape profiles

A landscape page is configuration in `catalog/landscapes/<CODE>/` (`profile.yaml`,
`explorer.yaml`, `story.yaml`, `studies.yaml`, `sources.yaml`), drawn by the website's shared
modules and validated like a record. See [landscape-profiles.md](../../docs/landscape-profiles.md)
and the skill guide [landscape-profile-skill.md](landscape-profile-skill.md).

## Where to read more

| Topic | Page |
|---|---|
| Publishing a change across repositories | [publish.md](publish.md) |
| Running everything on one computer | [run-locally.md](run-locally.md) |
| Access, keys and permissions | [access-and-security.md](access-and-security.md) |
| Adding or changing a record | [catalog/README.md](https://github.com/MOSAIC-mfl/catalog/blob/main/README.md) |
| The API and its deployment | [mosaic-api/README.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/README.md), [deployment.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/docs/deployment.md) |
| The website | [website/frontend/docs/architecture.md](https://github.com/MOSAIC-mfl/website/blob/main/frontend/docs/architecture.md) |
| Decisions | `docs/adr/` in mosaic-standard, mosaic-api and website |
