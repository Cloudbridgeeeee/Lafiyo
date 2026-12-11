# Lafiyo — proposed AWS architecture

Lafiyo is designed on AWS to handle patchy, paper-first data from many clinics, refresh forecasts as reports arrive, and keep publicly funded health data protected.

## Request flow

1. Clinic reports
2. Amazon S3
3. Textract + Glue
4. SageMaker AI
5. AWS Lambda
6. DynamoDB
7. Storekeeper approval
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host demand models

Trains clinic-level forecasting models that account for seasonality, disease patterns and missing reports, evaluated against held-out months before use.

### Amazon Textract

**Role:** Read paper stock cards

Extracts quantities from photographed stock cards and paper reports so clinics without digital systems are still included.

### AWS Glue

**Role:** Standardise item data

Maps local item names and pack sizes to the essential medicines list so every clinic's data compares like with like.

### Amazon S3

**Role:** Store submissions and history

Holds stock reports and consumption history encrypted at rest, separated per state programme.

### AWS Lambda

**Role:** Build reorder and transfer plans

Combines forecasts with stock levels, expiries, routes and cold-chain limits to produce recommended movements.

### Amazon DynamoDB

**Role:** Keep plans and approvals

Stores recommendations, approvals and audit events with fast reads for dashboards and the mobile app.

### Amazon Bedrock

**Role:** Draft availability summaries

Drafts plain-language LGA availability summaries for programme managers from approved data, always edited by a person.

## Principles

- **Built for real data** — Missing and late reports widen forecast ranges instead of breaking them.
- **No patient records** — Forecasts use aggregate consumption, never individual patient data.
- **Scales to a state** — From one LGA to every primary health centre.

## Safeguards

- **People approve** — Storekeepers and pharmacists approve every reorder and transfer.
- **Honest ranges** — Forecasts show their uncertainty, wider where reports are missing.
- **No clinical advice** — Lafiyo plans supply. It never advises on diagnosis, prescribing or dosing.
- **Protected programme data** — Aggregate data only, encrypted and access-controlled per state.

## MVP scope

We start with the primary health centres in one LGA. Clinics report stock on a phone, Lafiyo forecasts demand and recommends transfers and reorders, and storekeepers approve every movement — so we can compare stock-outs and wastage with the previous year.

- Mobile and paper stock capture
- Forecasts for essential medicines and vaccines
- Redistribution recommendations
- Reorder suggestions for the LGA store
- Availability report
