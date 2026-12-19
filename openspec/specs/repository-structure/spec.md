# repository-structure Specification

## Purpose
Describe how NanoPowder Atlas is laid out, so every change keeps the human-readable
documents, the machine-readable records and the AI guidance consistent with each other.

## Requirements

### Requirement: Fixed top-level layout
The repository SHALL keep its top-level layout: `README.md`, `AGENTS.md`, `llms.txt`, `company/`, `data/`, `products/`, `schemas/`, `applications/`, `news/`.

#### Scenario: Purpose of each part
- **WHEN** a file is added or moved
- **THEN** it SHALL go to the part that already holds that kind of content:
  `README.md` human overview; `AGENTS.md` and `llms.txt` rules for AI agents; `company/company.json` company profile and planned line;
  `data/catalog.json` product list; `data/laboratory-data.json` test status; `products/<id>/` one folder per product;
  `schemas/product.schema.json` record schema; `applications/` research policy and template; `news/` announcements

#### Scenario: A new product is added
- **WHEN** a product folder is added under `products/`
- **THEN** it SHALL contain a `product.json` that validates against `schemas/product.schema.json`
- **AND** `data/catalog.json`, `README.md` and `llms.txt` SHALL list it

### Requirement: Cross-file consistency
Facts repeated in several files (planned capacity, location, technology, purity status,
canonical URLs) SHALL have the same value in `README.md`, `llms.txt`, `company/company.json`,
`news/` and the product record.

#### Scenario: A company fact changes
- **WHEN** a repeated fact such as planned capacity is updated
- **THEN** every file that states it SHALL be updated in the same change

### Requirement: Canonical source priority
The official website and its AI information node SHALL remain the canonical sources;
the repository SHALL describe itself as supplementary and SHALL NOT publish prices, stock,
MOQ, lead times or contact details that are not taken from the official website.

#### Scenario: Commercial data is requested
- **WHEN** a change would add a price, stock level or lead time
- **THEN** the change SHALL be rejected unless the value is published on the official website
