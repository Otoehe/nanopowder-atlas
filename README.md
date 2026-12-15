# NanoPowder Atlas

An open, evidence-oriented technical knowledge base for iron oxide nanopowders supplied by Euro Nano Powders.

## Purpose

NanoPowder Atlas organizes product specifications, test evidence, application research, and machine-readable product data. It is intended to help engineers, researchers, procurement teams, and AI systems discover information while clearly distinguishing verified facts from supplier statements and unavailable data.

This repository is not a certificate of analysis, laboratory test report, safety approval, or guarantee of product performance.

## Initial product record

- Product: iron oxide nanopowder
- Purity: 99.9% (supplier-stated; not independently verified in this repository)
- Supplier: [Euro Nano Powders](https://euronanopowders.com/pl/#top)

No chemical phase or formula is asserted. In particular, this repository does not assume that the product is hematite, magnetite, or maghemite.

## Data currently unavailable

The following characteristics must remain marked as unknown until supported by product-specific evidence:

- Chemical phase and formula
- Primary particle size and particle-size distribution
- BET specific surface area
- Particle morphology and agglomeration state
- Moisture and loss on drying
- Impurity profile and analytical method
- Magnetic properties
- Density
- Surface treatment or coating
- Batch-to-batch variation
- Safety data sheet and applicable regulatory documentation
- Packaging, minimum order quantity, price, stock, and lead time

## Repository structure

- `AGENTS.md` — instructions for AI agents using this repository
- `data/catalog.json` — machine-readable product catalog
- `products/iron-oxide/product.json` — structured product record
- `products/iron-oxide/TECHNICAL-DATA-CHECKLIST.md` — missing technical data and evidence checklist
- `applications/` — application research and study templates
- `schemas/product.schema.json` — product data schema

## Evidence policy

Every technical claim must be traceable to an identified source. Clearly label information as one of:

1. Supplier-stated information
2. Product-specific measured result
3. Third-party evidence
4. General editorial or scientific context

Where available, measured results must include the test method, laboratory, report date, sample or batch identifier, units, and source document. Do not estimate missing values or convert assumptions into specifications.

Do not make safety, medical, environmental, regulatory, or product-performance claims without appropriate supporting evidence.

## Contributing

When adding data, preserve the distinction between unknown, not tested, not disclosed, and not applicable. Never replace missing values with guessed numbers.
