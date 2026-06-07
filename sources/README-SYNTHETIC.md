# Synthetic Source Pack

This folder contains fictional demo data for a Codex for Work 101 walkthrough.

Customer context: The Home Depot Outdoor Garden & Seasonal category pod.

Important:

- All records, vendors, SKUs, stores, prices, costs, dates, and performance values are synthetic.
- This source pack does not contain confidential, proprietary, or customer-sensitive Home Depot data.
- Brand references are limited to public visual cues and common retail merchandising vocabulary.
- Outputs generated from these files should cite the source file, tab, row, or field behind important numbers.
- QA issues are embedded naturally in the supplier PDFs (not labeled) so Codex can demonstrate genuine review, cleanup, and traceability.

## Supplier line-review PDFs (`supplier-line-reviews/`)

Twelve fictional vendor packets, each in a deliberately different format/brand so structuring them is non-trivial:

| File | Vendor | Doc type |
| --- | --- | --- |
| `patiocraft-assortment-review.pdf` | PatioCraft | Polished assortment review |
| `grillforge-spec-cutsheet.pdf` | GrillForge | Technical spec cut-sheet |
| `terraseed-quote-sheet.pdf` | TerraSeed | Dense quotation / ERP export |
| `shadepeak-sell-sheet.pdf` | ShadePeak | Catalog sell sheet |
| `outdoorpro-email-thread.pdf` | OutdoorPro | Forwarded email thread + pricing grid |
| `evergrow-promo-placement.pdf` | Evergrow Living | Promo / secondary-placement request form |
| `emberline-premium-pitch.pdf` | Emberline Grills *(new entrant)* | Premium brand pitch |
| `verdance-plant-sellsheet.pdf` | Verdance Botanicals *(new entrant)* | Live-plant nursery sell sheet |
| `ampflow-spec-sheet.pdf` | AmpFlow Power *(new entrant)* | Battery-platform spec sheet |
| `harborview-catalog.pdf` | Harborview Living *(new entrant)* | Outdoor decor catalog |
| `patiocraft-promo-email.pdf` | PatioCraft | Short promo-negotiation email |
| `grillforge-placement-memo.pdf` | GrillForge | Secondary-placement memo |

Six incumbents (in `item-master.csv`) plus four new entrants. Existing vendors evolve their current SKUs; new entrants propose net-new items — which is what makes the workbook's assortment-gap analysis interesting. The verification answer key for the seeded QA issues lives at the project root (`../qa-answer-key.md`), intentionally **outside** this folder so it is not visible to the demo.

Primary workflow chain:

1. Supplier line-review documents + item master + assortment rules -> structured line-review workbook.
2. Category sales + store groups + promo calendar -> interactive category dashboard.
3. Workbook + dashboard + prior-week outline + brand kit -> weekly merchandising business review deck.
