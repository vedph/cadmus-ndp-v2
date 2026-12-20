# History

- 2026-12-20: updated packages.
- 2026-12-15: updated packages adding security pipeline.

## 18.2.1

- 2026-12-02: updated packages.

## 18.2.0

- 2026-11-29: data services aligned to the shared architecture (`Fusi.Api.DataServices`):
  - updated MOL (2.0.1), MUFI (4.0.0), TaxoStore (3.1.0), Iconclass (0.1.0); added Pleiades (4.2.0), integrated with `AddPleiadesServices` (endpoints `api/lookup`, `api/qsearch`, `api/places`).
  - each data service is registered with `Add...Services(config)`, reading its own configuration section and connection string. MUFI is no longer registered by hand. `AddApplicationPart` is no longer required for the data services' controllers.
  - each data service initializes in the background, independently: the API starts at once, and the endpoints of a service return 503 until its data are ready. `StopOnInitializationFailure` is `false` for all, so that a failing service does not stop the API.
  - new endpoints: `api/data-services/status` (status of all the data services), `health` (all health checks), `health/data` (data services only).
  - settings: new `Mufi` and `Pleiades` sections and `ConnectionStrings:Pleiades`.
  - Docker: the PostgreSQL service uses `postgis/postgis` (required by Pleiades); added `CONNECTIONSTRINGS__TAXOSTORE` (it was missing, so TaxoStore used `localhost` inside the container) and `CONNECTIONSTRINGS__PLEIADES`; fixed `CONNECTIONSTRINGS__ICONCLASS`, which pointed to the `mol` database; mounted `./iconclass-data` at `/data/iconclass` and `./pleiades-dump` at `/var/pleiades`.
- 2026-11-28: updated packages (added Iconclass API support).

## 18.1.0

- 2026-11-23: updated packages (history editor support).
- 2026-11-16: updated thesaurus `cod-decoration-type-hidden`.

## 18.0.0

- 2026-11-14: ⚠️ upgraded to .NET 11.

## 17.0.0

- 2026-11-06: updated packages (v17).

## 16.0.9

- 2026-11-02: updated packages.

## 16.0.8

- 2026-10-23: updated packages (authorization revision).

## 16.0.7

- 2026-10-18:
  - updated packages.
  - fixed sample taxonomy.
  - updated API startup code with proper rate limiting configuration.
- 2026-10-16:
  - updated packages.
  - removed flags from sample `nodes.csv`.
- 2026-10-15:
  - updated packages.
  - added thesaurus `asserted-id-tags`. Currently this is unique, but we can possibly have variants and configure them in settings according to the context.
  - updated taxonomies CSV.
- 2026-10-14:
  - updated packages.
  - added settings for codicology contents part editor.
- 2026-10-03: updated packages.
- 2026-09-29: refactored Dockerfile to support also MacOS ARM: the test image was created as `vedph2020/cadmus-ndp-api:16.0.6-rev1`.
- 2026-09-27: updated packages.
- 2026-09-26: updated thesauri: `cod-content-annotation-types`, `cod-edit-types`.

## 16.0.5

- 2026-09-25: updated packages (added import/export to API).
- 2026-09-23: in profile, renamed material to support and emblem to stemma.
- 2026-09-22: renamed formulas in settings for measurements.

## 16.0.4

 - 2026-09-22:
  - updated packages.
  - added codicology location ranges part.
  - added measurements part to mansuscript profile and settings for it (computed proportion and size).
  - added emblem item.
  - migrated to MTP test platform (<https://learn.microsoft.com/en-us/dotnet/core/testing/migrating-vstest-microsoft-testing-platform>).

## 16.0.3

- 2026-09-14: updated packages (including fixes to TaxoStore).

## 16.0.2

- 2026-09-13: updated TaxoStore packages (added logging).

## 16.0.1

- 2026-09-13: updated TaxoStore packages.

## 16.0.0

- 2026-09-13: fixes to Dockerfile (needed to copy `props` files and add `.nuget.config` to `.dockerignore` to avoid usages of local NuGet repository outside of the local host).
- 2026-09-11:
  - added toponyms to mock taxonomies deriving them from thesaurus `categories@ctx`.
  - updated packages.
- 2026-09-08:
  - configured TaxoStore with mock taxonomies.
  - ⚠️ removed iconography facet.
  - updated packages.
- 2026-09-03:
  - updated packages.
  - added `hideArtists` to API profile settings.

## 15.0.0

- 2026-07-22: updated packages.
