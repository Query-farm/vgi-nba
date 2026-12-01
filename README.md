<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">NBA, WNBA &amp; G League Standings, Scores &amp; Stats in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nba/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nba/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nba/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nba?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nba/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nba</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

NBA, WNBA, and NBA G League standings, scores, box scores, and statistics as ordinary DuckDB
tables. `vgi-nba` fetches data on demand from the NBA's public Stats API (`stats.nba.com`) and its
content CDNs (`cdn.nba.com`, `cdn.wnba.com`) and returns typed rows. It needs no credentials and
does not rehost or persist any league dataset. It is not affiliated with, endorsed by, or
sponsored by the NBA, the WNBA, or the NBA G League.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nba/">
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

ATTACH 'nba' AS nba (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-nba@v0.3.1 vgi-nba'
);

-- The NBA has thirty active teams with stable identifiers.
SELECT count(*) = 30 AS thirty_teams FROM nba.nba.current_teams;

-- Every active WNBA team has an all-time franchise summary row.
SELECT count(*) >= 13 AS populated
FROM nba.wnba.franchise_history
WHERE row_kind = 'franchise';

-- Final 2025-26 NBA standings: 30 teams whose wins equal their losses in
-- total.
SELECT count(*) = 30 AND sum(wins) = sum(losses) AS balanced
FROM nba.nba.standings(season := 2025);
```

## Documentation

- **[Orchard: NBA, WNBA &amp; G League Standings, Scores &amp; Stats](https://query.farm/products/orchard/connectors/nba/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nba/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
