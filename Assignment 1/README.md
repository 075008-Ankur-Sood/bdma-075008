# Assignment 1 — MongoDB Basics & Data Preparation (`sood_books_db`)

## 1. Student & Course Details
- **Student:** Ankur Sood (`075008`)
- **Program:** PGDM (Big Data Analytics), Batch 07, Section K — FORE School of Management, New Delhi
- **Course:** Big Data Management & Analytics (BDMA)
- **Component:** Assignment 1 — Individual (15 Marks)
- **Database:** `sood_books_db` (MongoDB Atlas, inspected and queried via MongoDB Compass GUI)
- **Period Covered:** September–November 2026

## 2. Domain, Source & Synthetic Data Disclosure
**SOOD Books** (`sood_books_db`) models a multi-channel retail and online bookstore operating physical counters alongside a web and mobile storefront across six Indian cities (`New Delhi`, `Gurugram`, `Bengaluru`, `Mumbai`, `Noida`, and `Chandigarh`).

- **Synthetic Data Label:** All **57,260 raw records** (**57,000 clean records** after cleaning) are 100% synthetically generated using a deterministic 32-bit Mulberry32 PRNG (`seed = 202612`). No real customer PII, proprietary sales logs, or copyrighted book text were used.
- **Generation Heuristics:** Rather than uniform random/modulo splits, the dataset applies weighted retail rules:
  - Loyalty pyramid: ~65% Bronze / ~25% Silver / ~10% Gold (clean actuals: **64.6% / 24.7% / 10.7%**), with higher order frequency and multi-copy baskets in Gold.
  - Channel & payment mix: ~60% Online / ~40% In-Store (clean actuals: **60.7% / 39.3%**); **61.28% UPI**, **25.92% Card**, **8.26% NetBanking**, **4.54% Cash** (Cash restricted to In-Store).
  - Ratings: moderate skew centered at **3.93 stars** (37.29% 5★, 35.24% 4★, 15.54% 3★, 6.90% 2★, 5.03% 1★), with Mobile App reviews scoring highest.
  - Demand & supply: higher demand in Fiction and Self-Help, and a ~40% / 30% / 20% / 10% wholesale supplier split.
- Full generation rules, embedded vs. referenced modeling rationale, data dictionary, cleaning audit, and Compass commands/outputs are documented inside `Documents/SOOD_Books_Assignment1_Report.docx`.

## 3. Dataset Granularity & Counts
| Collection | 1 Document Represents | Key Identifier | Raw Count | Clean Count |
| :--- | :--- | :--- | :---: | :---: |
| `books` | One unique catalog book edition | `_id` (`SB-BK-#####`), `isbn` (UK) | 15,050 | 15,000 |
| `customers` | One registered shopper account | `_id` (`SB-CUS-#####`), `contact.email` (UK) | 10,040 | 10,000 |
| `orders` | One paid or refunded sales receipt | `_id` (`SB-ORD-#####`) | 12,060 | 12,000 |
| `reviews` | One customer book review and rating | `_id` (`SB-REV-#####`), `review_code` (UK) | 10,060 | 10,000 |
| `inventory_restocks` | One inbound wholesale restock shipment | `_id` (`SB-RST-#####`), `batch_code` (UK) | 10,050 | 10,000 |
| **Total** | **5 interconnected collections** | **Hybrid embedded + referenced schema** | **57,260** | **57,000** |

## 4. Folder Structure
```text
assignment1/
├── README.md
├── sood_books_data_dictionary.md            # This contains codes and output screenshots
├── Documents/
│   ├── SOOD_Books_Assignment1_Report.docx   # Full report: schema, dictionary, cleaning audit, code & screenshots
│   └── ER diagram Sood_Books.pdf            # Standalone core Bookstore Order ER diagram
└── Data files/
    ├── sood_books_db.books.csv              # Cleaned export (15,000 rows)
    ├── sood_books_db.customers.csv          # Cleaned export (10,000 rows)
    ├── sood_books_db.inventory_restocks.csv # Cleaned export (10,000 rows)
    ├── sood_books_db.orders.csv             # Cleaned export (12,000 rows)
    └── sood_books_db.reviews.csv            # Cleaned export (10,000 rows)
```

> **Note on CSV format:** The exported CSVs are spreadsheet-friendly snapshots of the cleaned collections. Because CSV flattens nested MongoDB objects/arrays (`authors[]`, `publisher`, `contact`, `items[]`, `review_meta`, `supplier`) and drops native BSON types (`ISODate`, `Int32`, `Double`), see the JSON document schemas and Compass pipelines inside `Documents/SOOD_Books_Assignment1_Report.docx` to reproduce nested queries (`$unwind`, dot notation, and `$lookup`).

## 5. Data Preparation & Cleaning Summary
All cleaning and verification were executed inside **MongoDB Compass GUI** (`Aggregations` tab `$out` pipelines and `Documents` tab verification filters) — cleaning parent collections (`books`, `customers`) first, then child collections (`orders`, `reviews`, `inventory_restocks`).

| # | Validation Rule | Defects Repaired | Before | After |
| :-: | :--- | :--- | :---: | :---: |
| 1 | Duplicates | Natural-key deduplication (`isbn`, `contact.email`, `review_code`, `batch_code`) | 150 | 0 |
| 2 | Missing Values | Mandatory nulls backfilled via `$ifNull` (`genre`, `loyalty_tier`, `payment_method`, `sentiment`, `status`) | 380 | 0 |
| 3 | Inconsistent Types | String-typed numbers cast via `$toDouble` / `$toInt` | 390 | 0 |
| 4 | Date Formats | ISO date strings parsed to native BSON `ISODate` via `$toDate` | 370 | 0 |
| 5 | Category Variants | Casing and trailing-space variants standardized via `$switch` / `$cond` | 490 | 0 |
| 6 | Invalid Ranges | Negative prices/costs/quantities normalized via `$abs`; stock floored at `0`; year capped at `2026`; ratings clamped to `1–5` | 305 | 0 |
| 7 | Broken References | Orphan `orders`, `reviews`, and `inventory_restocks` removed via `$lookup` validation | 110 | 0 |
| | **Total** | **260 duplicate/orphan records removed (57,260 raw → 57,000 clean)** | **2,195** | **0** |

Intentionally valid optional nulls retained: `books.publisher.city` (`2,500`), `customers.contact.phone` (`1,250`), and `customers.contact.city` (`628` / `6.28%`).

## 6. Setup, Import & Execution Order
1. **Security:** Store your MongoDB Atlas URI locally in a `.env` file and keep `.env` and `node_modules/` in your repository root `.gitignore`. **No credentials or connection strings are committed to this repository.**
2. **Import Cleaned Snapshots (Optional CSV Load):** In MongoDB Compass, connect to your cluster, create database `sood_books_db`, create each of the 5 collections, and use **Add Data → Import JSON or CSV file** to load the matching file from `Data files/`.
3. **Run Queries & Verification Checks:** Follow the sequence documented in `Documents/SOOD_Books_Assignment1_Report.docx`:
   - Section 4: Post-cleaning `0`-result validation filters (`Documents` tab) and `Schema` tab analysis.
   - Section 5: Multi-condition filters, dot-notation embedded queries (`contact.city`, `review_meta.*`), projection/sort/limit, `ISODate` range query, counts, `$group` catalog summary, `$unwind` on `orders.items[]`, and `$lookup` joins (`orders -> customers` and `orders.items -> books`).

## 7. Expected Key Results (Post-Cleaning)
- **Clean Counts:** `books`: `15,000` (`299,299` total stock units; `40` zero-stock titles) | `customers`: `10,000` | `orders`: `12,000` | `reviews`: `10,000` | `inventory_restocks`: `10,000`.
- **Orders Reconciliation:** `11,533` Paid (`₹15,326,471.00`) + `467` Refunded (`₹607,168.00`) = `12,000` Gross (`₹15,933,639.00`).
- **Sample Filtered Checks:** `332` in-stock Data Science books priced `<= ₹1,000` | `216` active Gold customers in Gurugram | `1,875` verified 5-star Mobile App reviews.
- **Realized Paid Revenue by Genre (`orders.items -> books $lookup`):** Fiction `₹4,363,072.00` | Self-Help `₹3,914,117.00` | Mystery `₹2,256,070.00` | History `₹1,753,142.00` | Data Science `₹1,568,696.00` | Sci-Fi `₹1,471,374.00`.

## 8. Limitations
- Because the dataset is synthetic and rule-based, observed patterns (e.g., higher spend in Gold or higher ratings on Mobile App) reflect programmed heuristics rather than causal real-world effects.
- `orders` tracks `payment_status` (`Paid` vs. `Refunded`) without a `refund_reason` field, and `books.stock_qty` is a point-in-time snapshot rather than a daily time-series ledger.
- Backfilling 80 null `reviews.sentiment` values uniformly to `"Positive"` leaves **32** reviews whose `sentiment` (`"Positive"`) does not align with `rating` (`1–3` stars); downstream sentiment analysis should derive polarity directly from `rating`.
- The `Data files/` folder stores flat CSV exports rather than Extended JSON, so nested sub-documents and `ISODate` types require the document schema/pipelines in the report to reproduce verbatim.

## 9. AI Assistant Disclosure
An AI assistant (Gemini) was used to help design the weighted synthetic data generator rules, draft the Compass JSON `$out` cleaning pipelines and `README.md`, and format the Word report; all query outputs, counts, and verification screenshots were reviewed and checked in MongoDB Compass.
