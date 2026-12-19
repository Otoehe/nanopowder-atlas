# product-records Specification

## Purpose
Define the machine-readable product records and how they relate to the catalog and the
laboratory-data status file.

## Requirements

### Requirement: Product record schema
Each `products/<id>/product.json` SHALL contain `id`, `name`, `supplier` and `specifications`;
each specification SHALL contain at least `value` and `status`, and MAY contain `unit`,
`independently_verified` and `evidence`.

#### Scenario: Schema validation
- **WHEN** a product record is changed
- **THEN** it SHALL validate against `schemas/product.schema.json`

### Requirement: Catalog links every record
`data/catalog.json` SHALL list every product with its `id`, `name` and relative `record` path,
and every listed path SHALL exist.

#### Scenario: Current catalog
- **WHEN** the catalog is read
- **THEN** it SHALL contain `iron-oxide-nanopowder` pointing to `../products/iron-oxide/product.json`

### Requirement: Laboratory-data status per product
`data/laboratory-data.json` SHALL track, per product, the status of ICP-OES/ICP-MS, XRD,
TEM/SEM and BET tests and SHALL NOT mark a planned test as completed.

#### Scenario: Tests are still planned
- **WHEN** no product-specific report has been published
- **THEN** `published_product_specific_reports` SHALL stay empty

### Requirement: Application studies use the template
Every application study under `applications/` SHALL follow `STUDY-TEMPLATE.md` and state whether
it concerns this exact product.

#### Scenario: A literature study is added
- **WHEN** a new application study is added
- **THEN** it SHALL record the material and phase studied, study type, source, date and limitations
