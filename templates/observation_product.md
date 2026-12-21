# {Observation family or release}

> Template: prepare one readable record per retained family or release. Replace braces, remove these instructions, and adapt relative links when copying. Intermediate processing stages can be brief derivation notes; a separate report per site/year/file is not required.

## Purpose and identity

{State the scientific purpose and intended use: reusable observation product or calibration-specific release.}

| Item | Recorded value |
| --- | --- |
| Product identity/version | {Unambiguous family/release; predecessor if this is a scientific revision} |
| Product state | {Files present here / external only / preparation incomplete; include the reason when material} |
| Sites and actual coverage | {Site list; first/last dates and material gaps from the retained data} |
| Variables and units | {Exact variable names, meanings and physical units} |
| Resolution and calendar | {Hourly/daily/etc.; time zone/clock, time bounds and calendar where relevant} |
| Soil definition, if relevant | {Depth intervals/effective depth; integration and stock/ratio definitions} |
| Known limitations | {Scientific or provenance qualifications affecting use} |

## How the product was derived

{Give the short sequence from identified upstream data to this retained product. Name the source collection/version, processing repository/revision/configuration if established, and material manual operations. Link existing authoritative records rather than repeating them.}

{Record what is known and what is missing. For the historical SR products, preserve the qualifications in the [inventory](../observations/OBSERVATION_INVENTORY.md): lost extraction wrapper, unavailable monthly-to-yearly aggregation script, unconfirmed Marshall basis, and confirmed manual CDO combination along time. Include only the qualifications applicable to this record. The current processing code alone does not establish a historical generating revision.}

| Stage or source | Role and known location | Evidence or limitation |
| --- | --- | --- |
| {Upstream product} | {Source/version and machine/path or URL} | {Recorded origin or remaining gap} |
| {Retained final product} | {Actual file(s) selected for the hub} | {Which copy/version supplied them} |

Recovery of unavailable historical scripts is not required before retaining an existing product. A later regenerated dataset should have its own identity and derivation.

## Quality control and uncertainty

{Explain existing filters/flags, missing-value handling and coverage selection. Do not silently add conversion or filtering while making a hub copy.}

{Define each uncertainty field and what population/interval it describes. Distinguish observation uncertainty, spatial/plot spread, surrogate error and depth/model terms in calibration bundles. If the meaning is not established, say so and explain the limitation for downstream use.}

## Files and use

| Retained file or group | Contents and use | Location/access |
| --- | --- | --- |
| {File or coherent group} | {Variables, sites/years and purpose} | {Relative link for hub data; machine/path for external evidence} |

{Provide a small loading/use example only when needed. State which final files are included, which intermediates remain on HPC and where they can be found. Two storage copies of the same product do not require two hub copies; resolve and identify differing versions rather than assuming equivalence.}

## Relationships and changes

{Link known downstream calibration releases, experiment evaluations or analyses. Small observation copies in plotting bundles retain this product's identity. Explain compatibility limits or meaningful differences from the previous product when applicable.}

Atmospheric forcing and generated surface NetCDFs belong in the [experiment input record](../experiments/README.md). Link the common NCAR–NEON catalog or underlying soil-source CSV when shared; do not reclassify all catalog objects as observations.
