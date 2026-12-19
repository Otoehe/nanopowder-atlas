# evidence-policy Specification

## Purpose
Keep every technical statement traceable and keep unknown values explicit, so that people and
AI agents never receive invented product data.

## Requirements

### Requirement: Evidence classification
Each technical statement SHALL be labelled as one of: supplier-stated information,
product-specific measured result, third-party evidence, or general scientific or editorial context.

#### Scenario: Supplier-stated purity
- **WHEN** purity 99.9% is shown
- **THEN** it SHALL be marked supplier-stated and `independently_verified: false`
  until a product-specific report exists

### Requirement: Explicit missing-data states
Missing values SHALL use one of the distinct states `unknown`, `not_disclosed`, `not_tested`,
`not_applicable`, and SHALL NOT be replaced by estimates.

#### Scenario: Particle size is not measured
- **WHEN** no product-specific measurement of particle size exists
- **THEN** the record SHALL keep an explicit missing state instead of a value from literature

### Requirement: No assumed phase
The iron oxide product SHALL NOT be described as hematite, magnetite or maghemite
until XRD or equivalent product-specific evidence confirms the phase.

#### Scenario: A study on magnetite is added
- **WHEN** a study about magnetite is added under `applications/`
- **THEN** it SHALL be marked as related-material evidence, not as evidence about this product

### Requirement: Measured results carry provenance
A product-specific measured result SHALL include, where available: source document,
test method or standard, laboratory, report date, sample or batch ID, value and unit,
uncertainty or detection limit.

#### Scenario: A laboratory report arrives
- **WHEN** an XRD, ICP, TEM/SEM or BET report is added
- **THEN** `data/laboratory-data.json` SHALL move that test out of
  `planned_or_requires_product_specific_evidence` and list the report in
  `published_product_specific_reports` with its provenance fields

### Requirement: No unsupported claims
The repository SHALL NOT state that the product or company is safe, certified, compliant,
medically suitable, EU-funded, a strategic project, or that the production line is operating,
unless cited evidence supports it.

#### Scenario: Production line announcement
- **WHEN** the planned plasma line in Poland (up to 2 t/month) is mentioned
- **THEN** it SHALL be described as planned, with no launch date or capacity presented as current output
