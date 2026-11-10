As of November 10, 2026, we've redirected all Spanish-language pages to their English-language counterparts. This work involved installing nginx redirects on the www app, as well as adding a script to create those redirects, some regression tests, and some related work. This page, pulled from the [GitHub PR](https://github.com/usagov/usagov-2021/pull/2942), provides an overview. 

## Jira Task

https://gsa-standard.atlassian-us-gov-mod.net/browse/USAGOV-2946

## Description

This hot-patch implements the 2026-11-10  directive to redirect all Spanish-language pages to their English-language equivalents.

**www app (nginx)**
- New `.docker/src-www/etc/nginx/partials/es-redirect-map.conf` is a generated `map` of 654 Spanish paths to their English targets. It is included at http level from `conf.d/default.conf`. Each path is listed with and without the trailing slash, and matching is case-insensitive through `$request_uri_lowercase`.
- `partials/www_common.conf.tmpl`: right after `internal_redirects.conf`, a mapped path returns **302** to its English target. Any other `/es` path returns 302 to `/`. Because of this catch-all, the Spanish 404 is never served.
  - 302 rather than 301 keeps the change reversible.
  - Targets are relative paths, so this works the same on www, beta-stage and beta-dr.
- `/espanol/*` rewrites still 301 to `/es/...`, which then 302s to English.

**Map generator:** `scripts/es-redirect-map.php`
- Plain PHP; it reads `published-pages.csv` (the `drush usapubcsv` output, published at `/ppr/published-pages.csv`).
- It picks the target for each Spanish page in this order:

  | Count | Rule |
  |---|---|
  | 537 | The language toggle points at a published English page. |
  | 59 | State pages: matched to the English state page by state abbreviation (they have no toggle). Abbreviations come from `node__field_state_abbr` via `--state-abbr`. |
  | 25 | Wizard steps: sent to the nearest ancestor with a target (`/where-report-scams`). |
  | 33 | Everything else goes to `/`: no toggle, or the toggle points at an unpublished English page. These need business review. |

- Regenerate with `php scripts/es-redirect-map.php published-pages.csv --state-abbr=<file> --report=report.csv`. The report lists the reason for every row.

**Drupal**
- Removed the English/Español header toggle. `{% block translation %}` is now empty in `top_nav`, `top_nav_es`, `wizard-top-nav` and `wizard-top-nav-es`.
- `usa_translation_page_attachments_alter()` now strips every `rel="alternate"` hreflang head link. That covers both our conlang/altlang links and the ones core `content_translation` adds. The old implementation is in git history.
- Spanish content stays in the CMS and in the S3 static export. It just isn't reachable through www any more.

**Regression tests:** `automated_tests/e2e-cypress/cypress/e2e/regression_testing/`, the suite the a11y GitHub workflows run. Merged in from `USAGOV-2946-es-removal-regression-tests`.
- Removed the `/es` paths from every spec.
- Homepage test 4 and content page test 31 now assert that the language toggle is absent.
- New `es_redirects.cy.js` checks that sample `/es` URLs return a 302 to the right English page, and that English pages have no hreflang or toggle. The redirect checks are skipped when the base URL is the CMS.
- Fixed the English path check in `wizards.cy.js`.
- The full suite passes against beta-dr, 75/75, both locally and in the DR A11Y Regression Tests GitHub action.



