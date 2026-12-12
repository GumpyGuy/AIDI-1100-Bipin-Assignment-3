# AGENTS.md

## System Overview
This harness orchestrates the development of the Queens Property Sale Binary Classifier across three assignments.

## Stages
- **Stage 1 (A3 - Research & Feature Selection)**: Verify data shapes, join PLUTO data, build labels based on rolling 12-month median, select features.
- **Stage 2 (A4 - Implementation & Training)**: Preprocessing, training, validation, hyperparameter tuning.
- **Stage 3 (A5 - Production & Inference)**: FastAPI service serving address -> prediction pipeline.

## Core Glossary & Rules
- **Eligible Sale**: Building class 01-03, price >= $10,000, matched to a PLUTO lot with a valid ZIP.
- **Comparison Window**: Preceding 12 months, ending the day before the sale date.
- **Target Label (1/0)**: 1 if sale price is above the median price of eligible comparison sales in same ZIP; 0 otherwise. Skipped if < 20 comparison sales.
