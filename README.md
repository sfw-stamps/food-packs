# Food packs

Nutrition data for packaged foods, by country. One file per country, for offline barcode lookup.

| File | Country | Products | Version |
|---|---|---:|---|
| gb-2026-12.db.gz | United Kingdom | 131,686 | 2026-12 |
| us-2026-12.db.gz | United States | 769,985 | 2026-12 |

- Format: SQLite database, gzip compressed. The `info` table describes the columns. `packs.json` lists the files with SHA-256 checksums.
- Only products with calories, protein, fat and carbohydrates are included. Products with impossible numbers, invalid barcodes or in-store barcodes are left out. The United States pack uses both sources below; the other packs use Open Food Facts only. When both sources have the same barcode, USDA is used if its numbers pass the checks.
- Carbohydrates follow the label of each country: they include fiber in the United States, and exclude it in the United Kingdom.
- Numbers may be wrong or out of date. Always check the label.

## License

This database is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in individual contents of the database are licensed under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).

It contains data from:

- [Open Food Facts](https://world.openfoodfacts.org) (ODbL 1.0), data of 2026-12-27
- [USDA FoodData Central](https://fdc.nal.usda.gov), Branded Foods, 2026-10-29 (CC0 1.0)

Not affiliated with Open Food Facts or the U.S. Department of Agriculture.
