# Outdoor Garden & Seasonal — Synthetic Demo Data

Fully synthetic data for a Codex for Work demo: The Home Depot's Outdoor Garden & Seasonal weekly assortment and promo planning. **No real, confidential, or customer data.** Every vendor, SKU, price, and figure is fictional.

## What's here

**`sources/`** — everything Codex reads during the demo:

| Item | File(s) |
|------|---------|
| Vendor line-review PDFs (12, inconsistent formats) | `sources/supplier-line-reviews/*.pdf` |
| Weekly sales (current year, 600 rows, seeded data-quality defects) | `sources/category-sales.csv` |
| Prior-year baseline (year-over-year view) | `sources/category-sales-ly.csv` |
| Item master (current assortment) | `sources/item-master.csv` |
| Store groups | `sources/store-groups.csv` |
| Promo calendar | `sources/promo-calendar.csv` |
| Vendor contacts | `sources/vendor-contacts.csv` |
| Assortment rules (margin floors, good/better/best targets) | `sources/assortment-rules.md` |
| Brand kit + merchandising glossary | `sources/brand-kit.md` |
| Prior-week WBR outline (deck-style reference) | `sources/prior-week-wbr-outline.md` |

**`gold-standard/`** — the worksheet structure Codex populates:

- `gold-standard/line-review-workbook_outdoor-garden_spring-2026_v1.xlsx`

See `synthetic-data-inventory.md` for the full file-by-file inventory.
