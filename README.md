# Sales Enterprise — public demo

A static, no-login build of the **Sales Enterprise** app (manufacturing use case 14), deployed to GitHub Pages:

**https://sfc-gh-dfreriks.github.io/mfg-sales-enterprise-public/**

Across every entity and ERP, where do revenue and margin come from, is the pipeline big enough for the plan, where do discounts leak,
which reps and campaigns deliver, which customers are slipping, and how much of the business do the CRM and the storefront actually see?
The live version runs on Snowflake (dbt on Snowflake, dynamic tables, a semantic view and a Cortex Agent). This site is a read-only
snapshot of it. **All data is synthetic.**

## Landscape

Apex Flow Technologies, five company codes, group currency USD. Two SAP instances feed one canonical model; each slot can be switched
between SAP ECC, SAP S/4HANA and SAP Business Data Cloud (BDC data products, optional).

| Slot | In this snapshot | Company codes | Main tables |
|---|---|---|---|
| SAP B | S/4HANA group system | US01 Houston (USD), DE01 Stuttgart (EUR), MX01 Monterrey (MXN) | VBAK/VBAP, PRCD_ELEMENTS (pricing conditions), VBRK/VBRP, KNA1/KNVV, BUT000, MARA/MAKT, T023/T023T, T001/TVKO |
| SAP A | ECC 6.0 of the acquired Fortaleza group | BR01 Campinas (BRL), CA01 Toronto (CAD) | VBAK/VBAP, KONV (pricing conditions via VBAK.KNUMV), VBRK/VBRP, KNA1/KNVV, MARA/MAKT, T023/T023T, T001/TVKO |

**Augmentation sources** (vendor examples; every feed is synthetic): CRM (Salesforce Sales Cloud: opportunities, activities, reps), sales
planning (Anaplan: plan versions and quota), marketing automation (Marketo / HubSpot style: campaigns, leads, touches), configure-price-quote
(Salesforce CPQ / PROS style), a B2B storefront (SAP Commerce style) and FX rates.

Data flow: native-shaped source tables -> spec-generated dbt adapters -> a canonical silver layer (21 objects) -> 11 gold marts -> a
semantic view and a Cortex Agent -> this app.

## Pages

Executive Overview, Revenue, Bookings & Backlog, Pipeline & Coverage, Forecast vs Plan, Marketing Funnel, Campaign ROI, Quotes (CPQ),
Pricing & Discounts, Gross Margin, Sales Reps, Customer Health, Products, Online Commerce, CRM vs ERP Coverage, plus Data Sources, Field
Mapping, SAP Metadata, Sources & Lineage (dbt) and Pipeline in 3D. Every page has an Ask Cortex panel; in this snapshot the answers to the
suggested questions are pre-generated.

## What the data shows (last 12 months to October 2026)

- USD 136.3M of revenue at a 48.9% gross margin, USD 29.5M of open pipeline.
- DE01 discounts control valves 22.9% off list, mostly manual discounts, against 8-12% elsewhere.
- MX01 has the thinnest Q1 2027 pipeline: 0.19x its plan.
- One DE01 rep wins 54% of deals against a 32% median, at a 22.5% average discount against 10.7%.
- BR01, the acquired ECC entity, sells mostly outside the CRM: 5.7% of its direct bookings have an opportunity.
- 82 completed online orders (USD 2.3M) never became SAP sales orders, so they were never invoiced.
- Ironbridge Mining in the US all but stopped ordering: revenue down 70% year on year.
- The US Q4 2026 forecast is 1.27x its order run-rate; every other entity sits at 0.86-0.93x.
- Compressor quotes are accepted 13% of the time against 33-36% for every other product group.

## Filters in this snapshot

All companies or one, each for all years or one. Switching source systems and free-text Ask Cortex questions need the live deployment.

## Build locally

```bash
npm ci
VITE_STATIC=1 BASE_PATH=/mfg-sales-enterprise-public/ npx vite build
```
