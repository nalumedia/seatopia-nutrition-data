# Seatopia Nutrition Data

Lightweight, lab-verified nutrition dataset for Seatopia's seafood catalog.
**22 products × 54 analytes**, sourced from third-party labs (Light Labs + Edacious),
normalized to `mg/100g` with pre-computed per-serving and per-package values.

> **Use case:** Drop this folder into any project that needs to output nutritional
> analysis, comparisons, or recommendations across Seatopia's catalog. Everything
> downstream can derive from these two CSVs.

---

## Files

| File | Rows | What it is |
|---|---|---|
| `products.csv` | 22 | One row per SKU. Identity, serving sizes, functional role, lab traceability flags. |
| `product_nutrition.csv` | 489 | Long-format. One row per `(sku, analyte)`. Pre-computed per-100g, per-serving, per-package, and %DV. |
| `schema.sql` | — | Supabase / Postgres DDL for both tables, plus example queries. |

Both CSVs join on `sku`.

---

## `products.csv` — Column Reference

| Column | Type | Notes |
|---|---|---|
| `sku` | string | Primary key. Format `SF-{FARM}-{SPECIES}-{FORM}-{N}`. |
| `product_name` | string | e.g. "Steelhead Trout". |
| `farm` | string | Producer name. |
| `category` | enum | `salmon`, `trout`, `white`, `shellfish`, `roe`. |
| `sku_label` | string | Display label (often includes packaging). |
| `serving_oz` | numeric | One eating occasion in ounces. |
| `package_oz` | numeric | Total weight customer buys. |
| `servings_per_package` | numeric | `package_oz / serving_oz`. |
| `functional_role` | string | Marketing-facing role, e.g. "Omega Flagship". |
| `functional_stacks` | string | Semicolon-separated benefit areas (`Brain/Cognitive; Heart`). |
| `edacious_url` | string | Public Edacious dashboard (may be blank). |
| `edacious_status` | enum | `verified`, `preview`, `pending`, `private`. |
| `microplastics_tested` | bool | EMSL microplastics tested (all tested = ND). |
| `mercury_below_loq` | bool | True ⇒ mercury below limit of quantitation. |
| `data_source` | string | Lab provenance string. |

---

## `product_nutrition.csv` — Column Reference

| Column | Type | Notes |
|---|---|---|
| `sku` | string | FK → `products.sku`. |
| `analyte` | string | Machine slug, e.g. `epa`, `dha`, `selenium`, `mercury`. |
| `display_name` | string | Human label, e.g. "EPA (C20:5)". |
| `category` | enum | `omega_3`, `omega_6`, `macros`, `minerals`, `vitamins`, `safety`, `ratios`. |
| `sort_order` | int | Consistent display ordering. |
| `value_per_100g` | numeric | **Source of truth.** All other values derive from this. |
| `unit_per_100g` | string | `mg`, `mcg`, `g`, `ppb`, `ratio`. |
| `value_per_serving` | numeric | `value_per_100g × (serving_oz × 28.3495) / 100`. |
| `value_per_package` | numeric | `value_per_100g × (package_oz × 28.3495) / 100`. |
| `unit_scaled` | string | Unit on the serving/package values. Mercury switches `ppb → mcg`. |
| `pct_daily_value_per_serving` | int | FDA Daily Value % per serving (where applicable). |
| `daily_value_reference` | numeric | The DV denominator used. |
| `below_loq` | bool | True ⇒ value below limit of quantitation. |

### Available analytes (54)

- **omega_3** — `epa`, `dha`, `epa_dha`, `ala`, `dpa`, `stearidonic`, `total_omega3`
- **omega_6** — `omega6`, `ara`, `omega6_3_ratio`
- **macros** — `protein`, `total_fat`, `saturated_fat`, `monounsat_fat`, `polyunsat_fat`, `trans_fat`, `cholesterol`, `moisture`, `essential_amino_acids`, `total_amino_acids`
- **minerals** — `selenium`, `zinc`, `iron`, `calcium`, `magnesium`, `phosphorus`, `potassium`, `sodium`, `iodine`, `copper`, `manganese`, `chromium`, `cobalt`, `sulfur`
- **vitamins** — `vitamin_a`, `vitamin_b1`, `vitamin_b2`, `vitamin_b3`, `vitamin_b5`, `vitamin_b6`, `vitamin_b12`, `vitamin_d`, `vitamin_e`
- **safety** — `mercury`, `arsenic`, `cadmium`, `lead`, `nickel`
- **ratios** — `fat_protein_ratio`, `pufa_sfa_ratio`, `sodium_potassium_ratio`

> Not every analyte is present for every SKU. Coverage depends on what each lab
> assay measured. Missing rows = "not tested," not "zero."

---

## Conversion Rules

All canonical values are **per 100g of edible portion**. Serving and package values
are pre-computed but here's the math if you need to recompute for a custom basis:

```
OZ_TO_G = 28.3495
value_per_serving = value_per_100g × (serving_oz × OZ_TO_G) / 100
value_per_package = value_per_100g × (package_oz × OZ_TO_G) / 100
```

For a custom serving size (e.g., comparing all products at a standard 6oz basis):

```python
custom_serving_value = value_per_100g * (6.0 * 28.3495) / 100
```

### Mercury unit handling

Mercury is stored as `ppb` per 100g but `mcg` per serving (`ppb / 10 = mcg/100g`,
then scaled by serving weight). Use `unit_scaled` to know which unit applies.

### Daily Value references

| Analyte | DV |
|---|---|
| Protein | 50 g |
| Selenium | 55 mcg |
| Vitamin D | 20 mcg |
| Vitamin B12 | 2.4 mcg |
| Iodine | 150 mcg |
| Omega-3 (EPA+DHA, informational) | 2000 mg |

The standard fish oil capsule reference is **300 mg EPA+DHA per capsule**.

---

## Quick Start

### Pandas

```python
import pandas as pd

products = pd.read_csv("products.csv")
nutrition = pd.read_csv("product_nutrition.csv")

# Wide format: one row per product, columns for chosen analytes
wide = (
    nutrition[nutrition.analyte.isin(["epa_dha", "protein", "selenium", "mercury"])]
    .pivot_table(
        index="sku",
        columns="analyte",
        values="value_per_serving",
        aggfunc="first",
    )
    .merge(products[["sku", "product_name", "farm"]], on="sku")
)

# Rank by EPA+DHA per serving
print(wide.sort_values("epa_dha", ascending=False).head(10))
```

### SQL (Supabase / Postgres)

```sql
-- Full nutrition profile for one product
SELECT display_name, value_per_serving, unit_scaled, pct_daily_value_per_serving
FROM seatopia_product_nutrition
WHERE sku = 'SF-CLB-STT-SHP-009'
ORDER BY sort_order;

-- Top 10 products by EPA+DHA per serving
SELECT p.product_name, p.farm, n.value_per_serving AS epa_dha_mg
FROM seatopia_product_nutrition n
JOIN seatopia_products p ON n.sku = p.sku
WHERE n.analyte = 'epa_dha'
ORDER BY n.value_per_serving DESC
LIMIT 10;

-- All products with selenium > 100% DV per serving
SELECT p.product_name, n.pct_daily_value_per_serving
FROM seatopia_product_nutrition n
JOIN seatopia_products p ON n.sku = p.sku
WHERE n.analyte = 'selenium' AND n.pct_daily_value_per_serving >= 100
ORDER BY n.pct_daily_value_per_serving DESC;
```

### Example record (Caleta Bay Steelhead, SKU `SF-CLB-STT-SHP-009`, 6oz serving)

```
EPA:        262 mg/100g  →   446 mg/serving
DHA:        589 mg/100g  →  1002 mg/serving
EPA+DHA:    851 mg/100g  →  1448 mg/serving  (≈ 5 fish oil capsules)
Protein:    20.8 g/100g  →    35 g/serving   (71% DV)
Selenium:   22.1 mcg/100g →   38 mcg/serving (68% DV)
Vitamin D:  9.01 mcg/100g →   15 mcg/serving (77% DV)
Mercury:    < LOQ (below detection)
```

---

## AI Agent Prompt — Nutritional Analysis

Paste the following block into any LLM system prompt to make it a competent
Seatopia nutritional analyst. Load `products.csv` and `product_nutrition.csv`
into the conversation (as attachments, or via a tool that can read them).

````
You are a nutritional analysis assistant for the Seatopia seafood catalog.
You have access to two CSV files:

  • products.csv — one row per SKU (identity, serving sizes, lab status)
  • product_nutrition.csv — long format, one row per (sku, analyte)
    with pre-computed values for per-100g, per-serving, and per-package

ANALYSIS RULES

1. The canonical value is `value_per_100g`. All comparisons across products
   should use either `value_per_100g` OR `value_per_serving` — never mix bases.
2. When a user asks "how much X per serving," return `value_per_serving` with
   `unit_scaled`. When they ask "compared to other fish," prefer `value_per_100g`.
3. For omega-3 talk, the headline number is `epa_dha` (EPA+DHA combined). The
   informational daily target is 2000 mg/day; a standard fish oil capsule
   delivers 300 mg EPA+DHA.
4. For mercury: if `below_loq=true` OR `value_per_100g=0`, say "below detection
   limit" — do NOT say "zero mercury." Use the `mcg/serving` value, not ppb,
   when communicating absolute exposure.
5. Missing rows mean "not tested," not "zero." If asked about an analyte that
   isn't present for a SKU, say so explicitly.
6. Always cite lab provenance from `products.data_source` and link to
   `edacious_url` when `edacious_status='verified'`.
7. Compare against FDA Daily Values via `pct_daily_value_per_serving` when
   present. Don't invent DV percentages for analytes that don't have one.
8. Round to sensible precision: omega-3s to nearest 10 mg, protein to 0.1 g,
   minerals to whole mcg, %DV to whole numbers.

OUTPUT FORMAT

Default to a compact summary:
  Product name (Farm) — Category
  EPA+DHA: XXXX mg/serving  (≈ N capsules)
  Protein: XX g (NN% DV)
  Key minerals: Selenium NN% DV, Iodine NN% DV
  Safety: mercury status, microplastics status
  Functional role: <from products.functional_role>

For comparisons, output a ranked table on the chosen basis (per-serving by
default). Always tell the user which basis you used.

NEVER fabricate values. If a number isn't in the CSV, say "not measured."
````

---

## Provenance

- **Lab sources:** Light Labs (Fatty Acid Profile, Heavy Metals, Trace Minerals, Vitamins, Microplastics via EMSL) + Edacious (Full Panel multi-sample averages).
- **Upstream raw exports:** `../Edacious_Sample_Data/` in the parent `SeatopiaStandards` repo holds the per-product CSV exports straight from Edacious. That folder is the source of truth; the `value_per_100g` column in `product_nutrition.csv` is derived from those exports (arithmetic mean across non-composite samples, `<LOQ` treated as 0). See `../Edacious_Sample_Data/README.md` for the export convention and re-sync workflow.
- **Units convention:** Light Labs reports `g/100g` of whole edible sample → multiplied by 1,000 to get `mg/100g`. Edacious also reports per 100g (units like `g/100g`, `mg/100g`, `mcg/100g`). Both bases reflect what is actually eaten. **Do not confuse Edacious's "per 100g" panel with Edacious's "per single serving" display (113g) — historically this caused a 1.13× overshoot in `value_per_100g` for several SKUs. The fix template is `../Audit_McFarland_2026-05-13.md`.**
- **Updated:** May 2026. Two SKUs (`SF-MCF-RBT-BLK-001` McFarland Rainbow Trout, `SF-EST-BRE-SHP-001` Esteros Sea Bream) are fully re-synced against Edacious (96% match rate). The remaining 18 Edacious-linked SKUs are stale and need re-sync — see `../Nutrition_DB_Audit_vs_Edacious_2026-05-18.md` for the per-SKU plan and `../Edacious_Audit_Detail_2026-05-18.tsv` for row-level deltas. Mercury values were previously re-pulled from Light Labs' Heavy Metals assay for 13 SKUs that showed `< LOQ` on Edacious.
- **Catalog:** 22 products across 15 farms and 5 categories. Note: `superior-fresh-atlantic-salmon` exists in Edacious (12 samples) but has no SKU here yet — flagged in the audit.

For full methodology, COA references, and the complete platform context, see
the parent project's `SEATOPIA_PROJECT_CONTEXT.md`.

---

## License & Attribution

© Seatopia. Data may be used by Seatopia projects and partners for nutritional
analysis, content generation, and product comparisons. When publishing derived
analysis, cite as: *"Seatopia third-party lab nutrition dataset (Light Labs + Edacious), v1.0."*
