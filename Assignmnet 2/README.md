# BDMA Individual Assignment 2 — Olist E-Commerce Fulfillment SLA & Basket Economics

**Student Name:** Ankur Sood  
**Roll Number / GitHub:** `075008` (`075008-Ankur-Sood`)  
**Course:** Big Data Management & Analytics (BDMA)  
**Database:** `olist_ecommerce_db` (MongoDB Atlas, queried via MongoDB Compass)  
**Individual Repository Path:** `bdma-075008/assignment2/` *(confirm exact repo name and roll format before LMS submission)*

---

## 1. Repository Structure & Execution Overview

```text
bdma-075008/
├── .gitignore                        # Excludes .env and node_modules/
└── assignment2/
    ├── README.md                     # Problem framing, DQ log, pipelines, results, limits & AI note
    ├── data/                         # Dataset source reference & import notes (no restricted data)
    ├── BDMA_Assignment2_Report_Ankur_Sood.docx   # This contains codes and output screenshots
    ├── queries/
    │   ├── dq_orders.json            # Data-quality check: uniqueness & date plausibility (orders)
    │   ├── dq_items.json             # Data-quality check: prices, freight & orphan refs (order_items)
    │   ├── dq_reviews.json           # Data-quality check: multi-reviews & score range (order_reviews)
    │   ├── a2_p1_pipeline.json       # Analysis pipeline: A2-P1 -> a2_sla_breach_impact
    │   ├── a2_p1_recon.json          # Reconciliation audit: A2-P1 population breakdown
    │   ├── a2_p2_pipeline.json       # Analysis pipeline: A2-P2 -> a2_basket_economics
    │   └── a2_p2_recon.json          # Reconciliation audit: A2-P2 orders & line-items breakdown
    └── outputs/
        ├── dq_orders_output.json
        ├── dq_items_output.json
        ├── dq_reviews_output.json
        ├── a2_sla_breach_impact.json
        ├── a2_p1_recon_output.json
        ├── a2_basket_economics.json
        └── a2_p2_recon_output.json
```

**Security Note:** No MongoDB Atlas connection string (`mongodb+srv://...`) or `.env` file is committed to this repository. Keep credentials only in a local `.env` file ignored by `.gitignore`.

---

## 2. Dataset Source, Scope, Schema & Relationships

* **Source & Licence:** Public **Brazilian E-Commerce Public Dataset by Olist** (Kaggle). Check the Kaggle dataset page for the current licence terms prior to redistributing raw CSVs; this repo provides source/import instructions rather than bundling raw dumps.
* **Scope & Period:** Full loaded period inside `olist_ecommerce_db` (`99,441` order documents, `112,650` line-item documents, `98,673` unique reviewed orders).
* **Dataset Separation Note:** Assignment 1 used a separate synthetic bookstore dataset (`sood_books_db`). This Assignment 2 investigates two distinct problems on Olist using freshly written `a2_*` aggregation pipelines and collections (`a2_sla_breach_impact` and `a2_basket_economics`). *Confirm with the instructor if reusing the team project dataset across individual Assignment 2 is approved.*
* **Model & Relationships (Referenced Collections):**
  * `orders` (`1` doc = `1` customer order, keyed by `order_id`) — parent entity.
  * `order_items` (`1` doc = `1` sold line item within an order, linked `M:1` via `order_id`).
  * `order_reviews` (`1` doc = `1` customer review submission, linked `M:1` via `order_id`; `547` orders have `2+` review rows).
  * **Why correlated `$lookup` sub-pipelines instead of plain `$lookup` + `$unwind`?** Plain joins across `order_items` and `order_reviews` create one-to-many fan-out that double-counts orders and ratings. Rolling up both child collections to `order_id` grain inside `$lookup` guarantees a strict 1-to-1 join per order.
* **Recommended Indexes:** Ascending indexes `{ order_id: 1 }` on `orders`, `order_items`, and `order_reviews` to keep correlated `$lookup` stages fast.

### Data Dictionary (Fields Used in A2-P1 & A2-P2)

| Collection | Field | Type | Units / Allowed Values | Missing / Null Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `orders` | `order_id` | String | Unique hex identifier | Not valid (primary key; `0` duplicates) |
| `orders` | `order_status` | String | `delivered`, `shipped`, `canceled`, etc. | Not expected |
| `orders` | `order_purchase_timestamp` | String (ISO) | Timestamp string (parsed via `$dateFromString`) | Missing date excluded in date check |
| `orders` | `order_estimated_delivery_date` | String (ISO) | Promised delivery timestamp string | Excluded in `A2-P1` (`8` delivered orders missing dates) |
| `orders` | `order_delivered_customer_date` | String (ISO) | Actual customer delivery timestamp string | Blank/null for non-delivered orders (`8` delivered also missing) |
| `order_items` | `order_id` | String | Foreign key referencing `orders.order_id` | `0` orphan references |
| `order_items` | `price` | Number | Item merchandise price (`BRL / R$`, `> 0`) | `0` non-positive/null rows |
| `order_items` | `freight_value` | Number | Item shipping fee (`BRL / R$`, `>= 0`) | `0` negative; `383` zero-freight (free shipping) retained |
| `order_reviews` | `order_id` | String | Foreign key referencing `orders.order_id` | `768` orders across all statuses have no review |
| `order_reviews` | `review_score` | Number | Integer `1` to `5` stars | `0` out-of-range/null scores in `order_reviews` |

---

## 3. Dataset Quality Checklist & Cleaning Trail

Three read-only validation pipelines (`dq_orders.json`, `dq_items.json`, `dq_reviews.json`) were executed in MongoDB Compass before analysis:

| Collection | Quality Check | Result | Share / Context | Action Taken |
| :--- | :--- | ---: | :--- | :--- |
| `orders` | Unique `order_id` count | `99,441` | `100%` unique | Confirmed `1` doc = `1` order |
| `orders` | Duplicate `order_id` values | `0` | `0.00%` | No issues found |
| `orders` | Impossible date (`delivered < purchase`) | `0` | `0.00%` | No issues found |
| `order_items` | Total line-item rows | `112,650` | — | Raw item population logged |
| `order_items` | Non-positive / null `price` (`<= 0`) | `0` | `0.00%` | No mixed-basket rows lost by `price > 0` filter |
| `order_items` | Negative `freight_value` (`< 0`) | `0` | `0.00%` | No issues found |
| `order_items` | Zero `freight_value` (`== 0`) | `383` | `0.34%` of items | **Retained** as valid free-shipping promos (`freight_value >= 0`) |
| `order_items` | Orphan `order_id` (no match in `orders`) | `0` | `0.00%` | Referential integrity confirmed |
| `order_reviews` | Unique reviewed `order_id` count | `98,673` | `99.23%` of orders | Leaves `768` (`0.77%`) unreviewed orders across all statuses |
| `order_reviews` | Multi-review orders (`> 1` row) | `547` | `0.55%` of reviewed | **Deduplicated** by averaging `review_score` per `order_id` in `$lookup` |
| `order_reviews` | Scores outside `1–5` or null | `0` | `0.00%` | No issues found |

### Pipeline Bug Caught & Fixed During Validation (`A2-P2`)

During initial verification of `A2-P2`, `reviewed_orders` equaled `delivered_orders` (`96,478`) across every tier even though `A2-P1` reconciliation identified `646` unreviewed delivered orders. After `$unwind` with `preserveNullAndEmptyArrays: true`, absent review fields were **omitted (missing)** rather than `null`, and MongoDB evaluates both `{ "$ne": [MISSING, null] }` and `{ "$lte": [MISSING, 1.5] }` as `true` inside `$cond`—counting unreviewed orders as both reviewed and 1-star complaints.

**Fix applied in `a2_p2_pipeline.json`:** Wrapped the rating with `{ "$ifNull": ["$review_summary.mean_order_rating", null] }` in `$project` and switched both `reviewed_orders` and `low_rating_orders` guards to `{ "$isNumber": "$order_rating" }`.

| Basket Tier | Pre-Fix `severe_dissatisfaction_pct` | Post-Fix `severe_dissatisfaction_pct` | Delta | Unreviewed Orders Excluded |
| :--- | ---: | ---: | ---: | ---: |
| `1_Single_item` | `9.03%` | `8.46%` | `-0.57 pp` | `539` |
| `2_Two_items` | `20.68%` | `19.89%` | `-0.79 pp` | `73` |
| `3_Three_items` | `24.58%` | `23.41%` | `-1.17 pp` | `20` |
| `4_Four_plus_items` | `29.14%` | `28.06%` | `-1.08 pp` | `14` |
| **Total Excluded** | — | — | — | **`646`** |

*(Monetary figures, counts, freight ratios, and `avg_rating`—since `$avg` skips missing values—were unaffected.)*

---

## 4. Setup & Execution Order (MongoDB Compass)

1. Connect **MongoDB Compass** to your cluster using a local connection string (never committed) and open `olist_ecommerce_db`.
2. Ensure ascending `{ order_id: 1 }` indexes exist on `orders`, `order_items`, and `order_reviews`.
3. **Validation checks (read-only):** Run `queries/dq_orders.json` on `orders`, `queries/dq_items.json` on `order_items`, and `queries/dq_reviews.json` on `order_reviews` (in `Aggregations` → `</>` text mode).
4. **Analysis pipelines (write to new `a2_*` collections):**
   * Run `queries/a2_p1_pipeline.json` on `orders` → writes `a2_sla_breach_impact` (`5` documents).
   * Run `queries/a2_p2_pipeline.json` on `orders` → writes `a2_basket_economics` (`4` documents).
5. **Reconciliation audits (read-only):** Run `queries/a2_p1_recon.json` and `queries/a2_p2_recon.json` on `orders`.
6. **Export outputs:** Export `a2_sla_breach_impact` and `a2_basket_economics` (Full Collection → JSON) and save the single-document outputs of the DQ and reconciliation pipelines inside `outputs/`.

*Note:* If running via `mongosh` instead of Compass, execute each JSON array inside `db.<collection>.aggregate(<pipeline>)`.

---

## 5. Problem 1 (`A2-P1`) — Delivery Promise Variance vs. Rating Collapse

### Problem Framing
* **Stakeholder:** Logistics Operations Manager & Customer Experience Lead
* **Decision:** Identify the exact lateness threshold (`promise_variance_days`) where customer satisfaction drops sharply so operations can trigger pre-breach carrier escalations and proactive recovery offers.
* **Population & Period:** All `delivered` orders with valid parsed `order_estimated_delivery_date` and `order_delivered_customer_date` timestamps and at least one customer review (`95,824` orders across the full loaded dataset period).
* **Required Fields:** `orders` (`order_id`, `order_status`, `order_estimated_delivery_date`, `order_delivered_customer_date`), `order_reviews` (`order_id`, `review_score`).
* **Metrics, Units & Denominators:**
  * `promise_variance_days` (`Days`): `delivered_date − estimated_date` (negative = early, `0` = on time, positive = late).
  * `mean_rating` (`1–5` Stars): mean of deduplicated per-order `order_rating`.
  * `severe_dissatisfaction_pct` (`%`): `(low_rating_orders / order_count) × 100`, where `order_rating <= 1.5` captures single 1-star reviews and split `(1, 2)` multi-review orders.
  * `top_rating_pct` (`%`): `(high_rating_orders / order_count) × 100`, where `order_rating >= 4.5`.
* **Stage Order & Threshold Rationale:** Filter `order_status: "delivered"` and non-empty dates first to shrink `$lookup` work; roll up `order_reviews` to `order_id` grain inside `$lookup`; inner-`$unwind` unreviewed orders so every percentage shares the exact same `order_count` denominator; bucket into 5 ordered SLA tiers (`1_`–`5_`) prefixed numerically so alphabetical sorting preserves severity order.

### Reconciliation Audit (`a2_p1_recon_output.json`)
* `total_orders`: **`99,441`**
* `excluded_non_delivered`: `2,963`
* `excluded_delivered_missing_dates`: `8`
* `excluded_delivered_unreviewed`: `646`
* `included_in_a2_p1`: **`95,824`** *(matches sum of `order_count` across the 5 tiers below)*
* Sum check: `2,963 + 8 + 646 + 95,824 = 99,441`.
* `multi_review_orders` included: `525` *(remaining `22` of the `547` multi-review orders in `order_reviews` belong to excluded non-delivered/missing-date orders)*.

### Results (`outputs/a2_sla_breach_impact.json`)

| SLA Tier | Orders | Share | Multi-Review | Mean Variance (Days) | Mean Rating | Severe Dissatisfaction (`<= 1.5`) | Top Rating (`>= 4.5`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `1_Early_5plus_days` | `81,555` | `85.11%` | `453` | `-14.6` | `4.31` | `6.47%` | `63.02%` |
| `2_On_time_0_to_4d_early` | `7,888` | `8.23%` | `44` | `-2.2` | `4.12` | `7.82%` | `54.53%` |
| `3_Late_1_to_3_days` | `1,852` | `1.93%` | `4` | `1.8` | `3.29` | `25.11%` | `33.15%` |
| `4_Late_4_to_7_days` | `1,748` | `1.82%` | `8` | `5.5` | `2.11` | `58.47%` | `14.07%` |
| `5_Severely_late_8plus_days` | `2,781` | `2.90%` | `16` | `19.4` | `1.70` | `69.76%` | `7.01%` |
| **Total / Weighted** | **`95,824`** | **`100%`** | **`525`** | — | **`~4.16`** | **`~9.73%`** | — |

### Finding, Recommendation & Limitations
* **Observed Pattern:** Customer satisfaction exhibits a sharp cliff rather than a gradual decline. Early and on-time orders (`89,443` orders, `93.34%`) average `4.12–4.31` stars with `~6.59%` combined severe dissatisfaction. Crossing into `1–3` days late triggers a **`3.21×` jump** in severe dissatisfaction (`7.82% → 25.11%`, `+17.29 pp`) and a **`0.83`-star** drop (`4.12 → 3.29`). At `4–7` days late, `58.47%` of orders are severely dissatisfied (`2.11` stars), reaching `69.76%` (`1.70` stars) at `8+` days late—**`10.78×`** the early-delivery rate. Late orders (`1+` days) represent just **`6.66%`** (`6,381` orders) of delivered reviewed volume yet generate roughly **`36.8%`** (`~3,427` of `~9,321`) of all severe complaints (`4+` days late alone account for `~31.8%` from `4.73%` of orders; `8+` days alone for `~20.8%` from `2.90%`).
* **Recommendation:**
  1. **Escalate at `Day -1`** before the promised delivery date for parcels not yet out for local delivery.
  2. **Trigger proactive delay recovery at `Day +1` late** (automated status update plus a small next-order shipping waiver) to reduce preventable 1-star reviews before delivery completes.
  3. **Audit carrier lanes** exceeding a `~5%` severe-delay share (`8+` days late) during quarterly contract reviews.
* **Limitations & Alternative Explanations:** `promise_variance_days` measures delivery against Olist's conservative customer-facing estimate (early-5+ orders average `-14.6` days early), not raw transit duration from seller dispatch—padded estimates can conceal slow shipping. Association is observational, not causal: remote regions, peak-season surges, or carrier disruptions can simultaneously cause delays and lower satisfaction.

---

## 6. Problem 2 (`A2-P2`) — Multi-Item Basket Size vs. Freight Efficiency & Satisfaction

### Problem Framing
* **Stakeholder:** Marketplace Merchandising & Checkout Growth Manager
* **Decision:** Determine whether promoting multi-item cart bundling ("add another item to save on shipping") lowers relative freight burden and preserves post-delivery ratings—or whether consolidated carrier pricing and fulfillment accuracy should come first.
* **Population & Period:** All `delivered` orders with at least one valid positive-price item (`price > 0`, `freight_value >= 0`) across the full loaded dataset period (`96,478` delivered orders; `110,197` line items).
* **Required Fields:** `orders` (`order_id`, `order_status`), `order_items` (`order_id`, `price`, `freight_value`), `order_reviews` (`order_id`, `review_score`).
* **Metrics, Units & Denominators:**
  * `delivered_orders` (shipping denominator) and `reviewed_orders` (rating denominator, tracked explicitly because `$avg` skips missing values).
  * `avg_merchandise_brl` and `avg_shipping_brl` (`BRL / R$` per order).
  * `avg_shipping_per_item_brl` (`BRL / R$` per line item): mean of `shipping_brl / line_items`.
  * `avg_order_freight_ratio_pct` (`%`): simple average across orders of `(shipping_brl / merchandise_brl) × 100`.
  * `weighted_freight_ratio_pct` (`%`): `(sum_shipping_brl / sum_merchandise_brl) × 100` (portfolio share, unaffected by tiny cheap baskets).
  * `avg_rating` (`1–5` Stars) and `severe_dissatisfaction_pct` (`%`, denominator = `reviewed_orders`, `order_rating <= 1.5`).
* **Stage Order & Threshold Rationale:** Start from `orders` (`delivered`) and aggregate `order_items` inside `$lookup` so a 3-item order counts once; left-join deduplicated `order_reviews` (`preserveNullAndEmptyArrays: true`) with explicit `$ifNull` + `$isNumber` guards to keep all delivered orders for freight totals without distorting rating denominators; cap the top bucket at `4_Four_plus_items` (`937` orders) so rare high-unit orders do not form noisy rate rankings.

### Reconciliation Audit (`a2_p2_recon_output.json`)
* **Orders:** `2,963` (`excluded_non_delivered`) + `0` (`excluded_delivered_no_valid_items`) + `96,478` (`included_in_a2_p2`) = **`99,441`**.
* **Line Items:** `110,197` (`included_item_rows_in_a2_p2`) + `2,453` (`excluded_non_delivered_item_rows`) = **`112,650`**.
* **Cross-Check vs. `A2-P1`:** `reviewed_orders` sums to **`95,832`** (`96,478 - 646` unreviewed delivered orders = `95,832`; `95,832 - 95,824` = the exact `8` missing-date delivered orders excluded from `A2-P1`, all of which have reviews). Overall implied severe dissatisfaction aligns closely (`~9.72%` / `~9,317` in `A2-P2` vs. `~9.73%` / `~9,321` in `A2-P1`).

### Results (`outputs/a2_basket_economics.json`)

| Basket Tier | Delivered Orders | Share | Items Sold | Reviewed Orders | Avg Merch (`R$`) | Avg Ship (`R$`) | Avg Ship / Item (`R$`) | Simple Freight Ratio | Weighted Freight Ratio | Avg Rating | Severe Dissatisfaction |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `1_Single_item` | `86,843` | `90.01%` | `86,843` | `86,304` | `129.70` | `20.33` | `20.33` | `30.24%` | `15.67%` | `4.21` | `8.46%` |
| `2_Two_items` | `7,392` | `7.66%` | `14,784` | `7,319` | `173.85` | `37.08` | `18.54` | `34.84%` | `21.33%` | `3.69` | `19.89%` |
| `3_Three_items` | `1,306` | `1.35%` | `3,918` | `1,286` | `237.46` | `54.80` | `18.27` | `36.78%` | `23.08%` | `3.53` | `23.41%` |
| `4_Four_plus_items` | `937` | `0.97%` | `4,652` | `923` | `387.03` | `93.09` | `18.75` | `46.31%` | `24.05%` | `3.36` | `28.06%` |
| **Total / Weighted** | **`96,478`** | **`100%`** | **`110,197`** | **`95,832`** | — | — | **`~19.95`** | — | **`~16.63%`** | **`~4.15`** | **`~9.72%`** |

*(Across the `96,478` delivered orders, implied merchandise total is `~R$ 13.22M` and shipping total is `~R$ 2.20M`; `4_Four_plus_items` averages `4.96` items per order.)*

### Finding, Recommendation & Limitations
* **Observed Pattern:**
  1. **Weak per-unit shipping savings:** Moving from `1` item to `2`, `3`, or `4+` items lowers `avg_shipping_per_item_brl` by only **`7.8%` to `10.1%`** (`R$ 20.33` → `R$ 18.27–R$ 18.75`). Multi-item orders appear largely billed per unit rather than consolidated into one discounted parcel.
  2. **Freight ratios *rise* with basket size:** `weighted_freight_ratio_pct` climbs **`+8.38 pp`** from `15.67%` (single-item) to `24.05%` (`4+` items), while simple average order freight ratio jumps **`+16.07 pp`** (`30.24% → 46.31%`). A key driver visible in the numbers is **lower unit prices** in multi-item baskets: average merchandise per item drops from `R$ 129.70` (1 item) to `R$ 86.92` (2 items), `R$ 79.15` (3 items), and `R$ 77.96` (`4+` items), while per-unit shipping stays near `R$ 18.50`.
  3. **Wide simple-vs-weighted gap:** The `14.57 pp` (`1_Single_item`) to `22.26 pp` (`4_Four_plus_items`) gap between simple and weighted ratios indicates that low-ticket orders carry disproportionate shipping percentages relative to basket value.
  4. **Sharp satisfaction penalty:** Multi-item (`2+`) orders are just **`9.99%`** of delivered orders (`21.19%` of units sold; `~14.81%` of merchandise value), yet generate roughly **`21.6%`** (`~2,016` of `~9,317`) of all severe complaints. Severe dissatisfaction jumps **`2.35×`** from `1` to `2` items (`8.46% → 19.89%`, `+11.43 pp`), **`2.77×`** at `3` items (`23.41%`), and **`3.32×`** at `4+` items (`28.06%`). Unreviewed order rates also more than double (`0.62%` at 1 item vs. `1.49%` at `4+` items).
* **Recommendation:**
  1. **Pause blanket "bundle to save on shipping" campaigns until consolidated carrier rate cards are negotiated**, because current multi-item carts reduce per-item shipping by under `~10%` while raising freight-to-price ratios past `21%–24%`.
  2. **Require minimum cart-value thresholds or multi-unit packs on low-unit-price repeat SKUs** (`< R$ 80` per unit) only where single-seller consolidation eliminates duplicate shipping fees.
  3. **Pair multi-item incentives with same-seller fulfillment grouping and pre-dispatch completeness checks** to prevent missing/split items from driving `20%–28%` severe complaint rates on `2+` item baskets.
* **Limitations & Alternative Explanations:** `order_reviews` scores the entire order rather than individual items, so it cannot isolate whether lower multi-item ratings stem from shipping cost, split shipments, a single defective item, or missing units. This query does not segment by `seller_id` (single-seller vs. multi-seller carts) or product category, so category mix and buyer self-selection can confound both unit price and review scores.

---

## 7. Combined Takeaway & AI Assistance Disclosure

Together, `A2-P1` and `A2-P2` show that headline satisfaction (`~4.15–4.16` stars across `~95.8k` delivered reviewed orders) masks two concentrated failure pockets: **`6.66%` late deliveries (`~36.8%` of severe complaints)** and **`9.99%` multi-item orders (`~21.6%` of severe complaints)**. Addressing pre-breach SLA recovery at `Day -1`/`+1` and fixing multi-item parcel consolidation/accuracy before scaling bundles targets both risk pools directly.

**AI Assistance Disclosure:** An AI assistant was used to help frame `A2-P2`, draft MongoDB aggregation/validation/reconciliation pipelines, diagnose the missing-vs-null `$isNumber` aggregation fix, verify arithmetic, and structure this `README.md`; all pipelines were executed in MongoDB Compass and all reported figures were verified from the exported JSON outputs.
