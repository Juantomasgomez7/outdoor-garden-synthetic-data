# Synthetic Data Inventory — Codex for Work 101 (The Home Depot)

All files are fictional / synthetic. **Inputs live in `sources/`** (what Codex reads during the demo). Generated reference + verification artifacts are listed separately at the bottom.
_Last updated: 2026-06-03._

---

## Generated this session

### Supplier line-review PDFs — `sources/supplier-line-reviews/` (12 files)

| File | Vendor | Doc type |
|------|--------|----------|
| `patiocraft-assortment-review.pdf` | PatioCraft | Polished assortment review |
| `grillforge-spec-cutsheet.pdf` | GrillForge | Technical spec cut-sheet |
| `terraseed-quote-sheet.pdf` | TerraSeed | ERP quotation |
| `shadepeak-sell-sheet.pdf` | ShadePeak | Catalog sell sheet |
| `outdoorpro-email-thread.pdf` | OutdoorPro | Forwarded email thread + pricing grid |
| `evergrow-promo-placement.pdf` | Evergrow Living | Promo / secondary-placement request form |
| `emberline-premium-pitch.pdf` | Emberline Grills *(new entrant)* | Premium brand pitch |
| `verdance-plant-sellsheet.pdf` | Verdance Botanicals *(new entrant)* | Live-plant nursery sell sheet |
| `ampflow-spec-sheet.pdf` | AmpFlow Power *(new entrant)* | Battery-platform spec sheet |
| `harborview-catalog.pdf` | Harborview Living *(new entrant)* | Outdoor decor catalog |
| `patiocraft-promo-email.pdf` | PatioCraft | Short promo-negotiation email |
| `grillforge-placement-memo.pdf` | GrillForge | Secondary-placement memo |

### Sales data — `sources/`
- `category-sales.csv` — **600 rows**, 10 stores × 9 weeks (2026-03-07 → 05-02), current year, **14 seeded defects** (dups, blanks, mismatched IDs, stale subclass labels).
- `category-sales-ly.csv` — **594 rows**, clean prior-year baseline (2025 weeks); powers the dashboard's year-over-year **comp** view.

---

## Pre-existing context files (also synthetic) — `sources/`
- `item-master.csv` — current assortment (12 SKUs) with class/subclass/retail/cost/MAP.
- `store-groups.csv` — 10 stores → region / district / store_group / climate / volume tier.
- `promo-calendar.csv` — planned promo events (dates, class, vendor-funding flag).
- `assortment-rules.md` — QA rules, per-class margin floors, good/better/best targets.
- `brand-kit.md` — public Home Depot brand cues + merchandising glossary.
- `prior-week-wbr-outline.md` — WBR deck style reference.
- `README-SYNTHETIC.md` — source-pack readme.

---

## Related artifacts (NOT synthetic input)
- `gold-standard/line-review-workbook_outdoor-garden_spring-2026_v1.xlsx` — hand-built **WF2 reference target** (the "what good looks like" Codex reproduces on camera). Kept out of `sources/` so the input pile stays clean.
- `qa-answer-key.md` (project root) — every seeded defect across the PDFs **and** the sales data, for on-camera verification. Deliberately out of `sources/`.

---

**Totals:** 14 synthetic **input** files generated this session (12 PDFs + 2 sales CSVs) · 7 pre-existing context files · 1 gold-standard reference output.
