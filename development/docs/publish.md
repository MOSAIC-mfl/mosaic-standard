# Publishing

Each repository publishes itself with GitHub Actions; the live API is deployed by Jenkins on the
CIAT server. Every `main` is protected: changes go through a pull request with its checks and are
merged as one commit.

| Repository | Workflow or job | Runs on | Publishes |
|---|---|---|---|
| mosaic-standard | `Check` | pull requests, pushes | nothing (lint, tests, generated files, the catalogue validated against the standard) |
| catalog | `Validate`, `Publish` | pull requests; push to `main` | `catalog/` on GitHub Pages: the built catalogue (and the frozen STAC at `/catalog/stac/`); then a notice to mosaic-api (`repository_dispatch: catalog-updated`, through the GitHub App) |
| mosaic-api | Jenkins job (`Jenkinsfile`) | push to `main` (within 15 minutes); every 15 minutes when the published catalogue changed; at least once a day; by hand | the live API on the CIAT server ([deployment.md](https://github.com/MOSAIC-mfl/mosaic-api/blob/main/docs/deployment.md)) |
| mosaic-api | `Check and publish` (GitHub Actions) | pull requests and push to `main`; `catalog-updated`; daily; by hand | `mosaic-api/` on GitHub Pages: the static copy of the API |
| website | `Deploy to GitHub Pages`, `Lint frontend` | push to `main` (deploy); pull requests (lint) | `website/`, built with `PUBLIC_MOSAIC_API_MODE` and `PUBLIC_MOSAIC_API_URL` |
| mosaic-skills | `Check` | pull requests, pushes | nothing (the skills' scripts and references checked) |

A change to the catalogue reaches the website through the API: the live API harvests within about
15 minutes of the catalogue being published, and the static copy is rebuilt by the notice. The
website needs no rebuild.

## Order of a release that touches several repositories

1. **mosaic-standard**: the catalogue and the API build with it.
2. **catalog**: records and profiles valid against the new standard.
3. **mosaic-api**: Jenkins deploys the merge within 15 minutes (or **Build Now**); run
   "Check and publish" by hand if the static copy must change at once.
4. **website**: deploys by itself.

Before merging the website, check the API it will read: `/v1/sources` (harvest date), `/v1/records`
(fields the website uses) and `/v1/landscapes`.

## After a release

Look at the pages listed in [run-locally.md](run-locally.md#pages-to-look-at-after-a-change), on
`https://mosaic-mfl.github.io/website/`, in light and dark mode and on a phone.

## Rolling back

- website: revert the merge on `main` (a pull request), or run the deploy workflow on the previous
  commit; the API keeps working with either.
- catalog: revert the merge; `Publish` republishes and the API harvests the reverted catalogue.
  Tag `main` before a large merge (`git tag pre-<topic>-<date>`).
- mosaic-api: revert the merge; Jenkins deploys the previous code and the static copy is rebuilt.
  The snapshot on the server is replaced at the next harvest.

## Which API the website reads

Two settings in the website's `.github/workflows/deploy-pages.yml`, no code change:

```yaml
PUBLIC_MOSAIC_API_MODE: live          # or static
PUBLIC_MOSAIC_API_URL: https://<address of the API>
```

The live API on the CIAT server is the main one; the static copy on GitHub Pages serves the same
responses as files and can be used as a fallback.
