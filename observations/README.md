# Observations

This area holds reusable observation products, their concise source/method descriptions, and complete identified calibration observation releases. Start with [OBSERVATION_INVENTORY.md](OBSERVATION_INVENTORY.md) for the known storage locations and derivation notes.

**Availability:** the inventory and the [soil C/N table and description](soil_cn/README.md) are published in the hub. Additional families are included incrementally below; unlinked families remain pending.

## Retained product families

| Family | What to add | Preparation reference |
| --- | --- | --- |
| [SR extracted using neonSoilFlux](sr_neonsoilflux/README.md) | 40 unchanged yearly CSVs for nine sites, 142,817,503 bytes, with coverage and method description | Inventory Section 2; inspected December 21, 2026 |
| [SR processed using NEON_data_process](sr_processed/README.md) | Nine unchanged merged NetCDFs, 6,823,329 bytes; both recorded source copies byte-identical | Inventory Section 3; inspected December 21, 2026 |
| [NCAR–NEON v4 evaluation data](ncar_neon_v4/README.md) | Nine hourly NetCDFs and nine annual CSVs, 26,153,716 bytes, unchanged; variable-specific valid coverage documented | Inventory Section 6; inspected December 21, 2026 |
| [Soil C/N](soil_cn/README.md) | Included: unchanged nine-site integrated-stock CSV and source/method description | Inventory Section 7; Puma source verified December 21, 2026 |
| Calibration observation releases | Complete, identified released products with their selection, calendar, uncertainty and compatibility definitions | Inventory Section 8; recorded releases 0001, 0002 and 0003 |

As a family or release is added, link its readable record from this table and replace its preparation status. Use [observation_product.md](../templates/observation_product.md); an adequate existing description can serve the same purpose. One family can contain multiple sites/years without a separate report for every file.

## Storage and provenance

Keep monthly extraction outputs, posterior fits, diagnostic logs and processing intermediates on HPC. Record their role and location briefly in the retained product description. Unknown historical scripts or revisions remain explicit; recovering lost scripts is not a prerequisite for preserving the existing final products.

Small observation copies can also support an individual result package, including plotting bundles. Link the source release so the copy is not mistaken for a new independent observation version. Full released calibration observations belong here even if those convenient copies exist elsewhere.

Atmospheric forcing and generated surface NetCDFs are described with [ELM experiments](../experiments/README.md). The soil-source CSVs and shared NCAR–NEON catalog remain reusable references here. Empirical EFC training data are outside this hub's current observation scope.
