# GLOSSARY.md

## Core Definitions

- **Eligible Sale**:
  - Building class category 01, 02, or 03 (one- to three-family homes).
  - Recorded price >= $10,000.
  - Matched to a PLUTO tax-lot with a valid ZIP code.
- **Comparison Window**:
  - The preceding 12 months ending the day before the sale date (e.g., for a sale on July 10, 2025, the comparison window is July 10, 2024 to July 9, 2025).
- **Reference Median**:
  - The median price of all eligible sales in the same ZIP code during the comparison window.
- **Target Label (Class)**:
  - `1` (positive class): The sale price is strictly *above* the Reference Median.
  - `0` (negative class): The sale price is *equal to or below* the Reference Median.
- **Invalid Transaction / Skipped Row**:
  - Any target sale that has fewer than 20 eligible comparison sales within its ZIP code during the comparison window.
