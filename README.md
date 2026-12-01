<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Amplitude Events, Funnels, Retention and Cohorts in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-amplitude/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-amplitude/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-amplitude/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-amplitude?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/amplitude/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-amplitude</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[Amplitude](https://amplitude.com) product analytics as SQL, read-only: raw events streamed from the
[Export API](https://amplitude.com/docs/apis/analytics/export) with the time range pushed down, the
[Dashboard REST API](https://amplitude.com/docs/apis/analytics/dashboard-rest) charts (event
segmentation, funnels, retention, active users, sessions, revenue LTV) as long rows, user search,
activity and profiles, behavioral cohorts and their members, the tracking plan
([Taxonomy API](https://amplitude.com/docs/apis/analytics/taxonomy)) and chart annotations. Works with
US and EU data residency projects.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/amplitude/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'amplitude' AS amplitude (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-amplitude'
);

-- The events() result columns (binds only; create an amplitude secret and
-- drop LIMIT 0 for rows)
SELECT event_time, event_type, user_id, revenue
FROM amplitude.main.events()
LIMIT 0;

-- The segmentation() result columns (binds only)
SELECT series_label, period, value
FROM amplitude.main.segmentation(
  'Purchase',
  DATE '2026-11-01',
  DATE '2026-11-07'
)
LIMIT 0;

-- Top spenders among events uploaded since a time
SELECT user_id, sum(revenue) AS revenue
FROM amplitude.main.events(late_hours := 0)
WHERE server_upload_time >= TIMESTAMPTZ '2026-11-14 00:00:00+00' AND revenue > 0
GROUP BY user_id
ORDER BY revenue DESC
LIMIT 10;
```

## Documentation

- **[Orchard: Query Amplitude Events, Funnels, Retention and Cohorts](https://query.farm/products/orchard/connectors/amplitude/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/amplitude/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests: export window, ZIP/ZIP64 parsing and resume, chart shapes, CSV
make test-sql                  # test/sql/amplitude.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
