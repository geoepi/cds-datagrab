# Production validation summary

This document records the latest validated production portfolio. Configured future dates are not treated as observed data.

## Validated portfolio production

Atlas portfolio run `20261204T170024Z_portfolio` completed on 2026-12-04 and validated coverage through **2026-11-21**. The manifest at `/project/disease_ecology/cds-datagrab-output/runs/production/_portfolio/20261204T170024Z_portfolio/portfolio_manifest.json` records `status: success` and `common_daily_end: 2026-11-21`. The checkout and installed package both used commit `a6f2ec6c7742f5b2d79cce589ff207f60966f988`.

| Measure | Validated result |
|---|---:|
| ERA5-Land products | 8 |
| Standalone products | 4 |
| Portfolio products | 12 |
| Validated daily coverage | 2022-01-01 through 2026-11-21 |
| Daily observations per product | 1,786 |
| Total daily observations | 21,432 |
| Complete ISO weeks per product | 254 |
| Total weekly outputs | 3,048 |
| Complete ISO-week coverage | 2022-W01 through 2026-W46 (ends 2026-11-15) |
| Missing daily or weekly outputs | 0 |
| Products that passed daily, weekly, sidecar, geometry, and portfolio validation | 12 |
| Configured hard horizon | 2022-01-01 through 2026-12-31 |

All five source workflows delivered valid observations through 2026-11-21. The update added 18 daily and two weekly TIFFs per product, for 216 daily and 24 weekly TIFFs in total. The cumulative aggregation included W45, which began before the incremental daily window, and W46. Aggregation excluded incomplete week W47. The update reused the November 3 inventory, and the child manifests recorded zero TIFF replacements.

The first attempt, `20261204T164058Z_portfolio`, was cancelled when the ERA5-Land worker exited while CDS was still processing its request. The four standalone source jobs finished successfully. Retrieval job `21422137` validated the archive from the original CDS request, and the recovery portfolio reused that archive and the completed standalone outputs.

The five recovery source jobs (`21422142`, `21422143`, `21422144`, `21422146`, `21422147`), five aggregation jobs (`21422148`–`21422152`), and validator `21422153` all completed with exit code 0. The validator confirmed daily geometry, spatial coverage, value ranges, daily and weekly sidecars, weekly outputs, and synchronized coverage for all 12 products.

The 240 new TIFFs and their 240 sidecars have group `proj-disease_ecology` and mode `0640`. An access audit confirmed project-group directory traversal and identical checksums before and after the group correction.

## Portfolio orchestration status

Portfolio orchestration has completed successfully on Atlas across the full dependency chain: source workflows → weekly aggregation → portfolio validation. The operator entry point remains:

```bash
bash hpc/submit_all_products.sh --through latest-common --mode plan
bash hpc/submit_all_products.sh --through latest-common --mode update
```

The parent manifest records the common endpoint, job IDs, dependency strings, per-product expected/present/missing counts, complete-week count, and final status. A submitted job is not success: only successful source and aggregation work followed by successful final validation establishes a completed portfolio.

## Restart and recovery validation

Validated behavior includes:

- complete monthly requests fast-forward without reopening source archives;
- complete products within incomplete requests fast-forward independently;
- missing product dates can be processed without rewriting complete products;
- valid daily TIFFs and request-specific sidecars are reused;
- processing is resumable; and
- production provenance sidecars can be audited/repaired without rewriting TIFFs.

A March 2022 soil-water layer 1 recovery test processed 31 missing daily TIFFs for `era5land_soilwater_l1_mean`, while the other seven products were `reused_complete`. A second identical run performed complete-month fast-forward with `written=0`, `reused=248`, and `status=success`.

The historical `era5_mintemp` sidecar repair is completed recovery evidence: 1,668 daily TIFFs were checked and 1,668 missing daily sidecars were written without rewriting raster values. `scripts/backfill_daily_sidecars.R` is a maintenance utility only. It defaults to a dry-run, `--apply` writes metadata sidecars for a scoped date range, and it must not be invoked for routine portfolio updates.

## Provenance repair validation

Historical sidecar provenance repair was applied and validated with:

```text
examined=2585
already_correct=2585
needs_repair=0
ambiguous=0
missing_sidecar=0
failed=0
```

TIFF checksums before and after repair were identical. The repair utility is date/request scoped, defaults to dry-run, updates only whitelisted sidecar fields under `--apply`, writes no TIFFs, fails ambiguous mappings rather than guessing, and retains an audit CSV in the output-root diagnostics directory.

## Coverage and validation safeguards

ERA5-Land coverage repair is bounded and auditable. It uses original finite projected donors, at most four cells per repair component, local target radius two, up to eight inverse-distance donors, and a source fallback no wider than 35 km. Three structural source-absence cells are represented by `spatial_domain/derived/era5land_support_mask.tif` and excluded from daily/weekly completeness checks without modifying the master template. Supported-cell gaps, larger components, invalid-range candidates, and incomplete donor support remain failures.

The source-value validator tolerates only floating-point noise at finite hard bounds using an absolute tolerance of `1e-10`; the scientific volumetric soil-water range remains exactly `[0, 1]`. Values within tolerance are normalized to the boundary, while material violations fail. The reader result retains raw and normalized extrema and source clamp counts; current daily sidecars persist the normalized source extrema as `source_minimum` and `source_maximum`.

NetCDF/read failures preserve the original condition class, message, call, and bounded traceback/call-stack details. If secondary failure bookkeeping fails, that diagnostic error is recorded separately and does not replace the original reader error.

## Related validation references

The protected template checksum remains:

```text
4BE01F0ECAFF35216A72EB8F27E791311AF90D35B5A4FFF1E46A74EDB6DC633B
```

See [the output schema](output_schema.md), [the operator runbook](operator_runbook.md), and [the staged request lifecycle](era5land_request_lifecycle.md) for field-level and operational details. Exact ephemeral Atlas job IDs are intentionally omitted.
