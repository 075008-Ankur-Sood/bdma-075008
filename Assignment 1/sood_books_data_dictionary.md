# Data Dictionary — `sood_books_db` (Assignment 1)

- **Student:** Ankur Sood (`075008`) — PGDM (Big Data Analytics), Batch 07, Section K
- **Institution:** FORE School of Management, New Delhi
- **Database:** `sood_books_db` (MongoDB Atlas / Compass GUI)
- **Validated Scale:** **57,000 clean documents** across 5 interconnected collections (`57,260` raw before 7-rule cleaning)
- **Period Covered:** September–November 2026 (synthetic dataset, deterministic Mulberry32 PRNG `seed = 202612`)

---

## 1. `books` (`15,000` Clean Documents)
*Granularity: One document represents one unique book edition in the SOOD Books catalog.*

| Field Path | BSON Type | Key / Link | Units / Allowed Values | Nullable | Business Meaning |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `_id` | `String` | Primary Key (PK) | `SB-BK-00001` .. `SB-BK-15000` | No | Unique catalog edition identifier |
| `isbn` | `String` | Unique Key (UK) | 13-digit ISBN-13 string | No | Natural book identifier used for deduplication |
| `title` | `String` | Attribute | Free text | No | Official catalog edition title |
| `authors[]` | `Array<String>` | Embedded (1:Few) | Non-empty author list (1–3) | No | Credited author(s) for the edition |
| `genre` | `String` | Attribute | `Fiction`, `Self-Help`, `Mystery`, `History`, `Sci-Fi`, `Data Science` | No | Standardized retail shelving category |
| `format` | `String` | Attribute | `Paperback` (11,740), `Hardcover` (3,260) | No | Physical binding type |
| `published_year` | `Int32` | Attribute | Calendar year (`1985–2026`) | No | Publication year (capped at `2026`) |
| `price_inr` | `Double` | Attribute | INR (`₹349.00–₹1,549.00`) | No | Current retail list price in Indian Rupees |
| `stock_qty` | `Int32` | Attribute | Copies (`>= 0`; 40 at `0`) | No | Available physical copies on hand (`0` = stockout) |
| `publisher.name` | `String` | Embedded (1:1) | Publishing house name | No | Imprint / publisher name |
| `publisher.city` | `String` | Embedded (1:1) | City name or `null` | Yes | Headquarters city (`2,500` valid nulls when undisclosed) |

---

## 2. `customers` (`10,000` Clean Documents)
*Granularity: One document represents one registered retail or online shopper account.*

| Field Path | BSON Type | Key / Link | Units / Allowed Values | Nullable | Business Meaning |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `_id` | `String` | Primary Key (PK) | `SB-CUS-00001` .. `SB-CUS-10000` | No | Unique registered shopper identifier |
| `full_name` | `String` | Attribute | Display name | No | Registered customer full name |
| `loyalty_tier` | `String` | Attribute | `Bronze` (64.6%), `Silver` (24.7%), `Gold` (10.7%) | No | Membership tier |
| `joined_date` | `ISODate` | Attribute | UTC timestamp (Sep–Nov 2026) | No | Account registration date |
| `is_active` | `Boolean` | Attribute | `true`, `false` | No | Indicates active account status |
| `contact.email` | `String` | Unique / Emb (1:1) | Email address | No | Primary login and receipt email (deduplication key) |
| `contact.phone` | `String` | Embedded (1:1) | 10-digit mobile or `null` | Yes | Optional SMS contact (`1,250` valid nulls omitted at POS) |
| `contact.city` | `String` | Embedded (1:1) | `New Delhi`, `Gurugram`, `Bengaluru`, `Mumbai`, `Noida`, `Chandigarh`, or `null` | Yes | Home city (`628` valid nulls / `6.28%` declined geo-tagging) |

---

## 3. `orders` (`12,000` Clean Documents)
*Granularity: One document represents one paid or refunded retail purchase receipt.*

| Field Path | BSON Type | Key / Link | Units / Allowed Values | Nullable | Business Meaning |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `_id` | `String` | Primary Key (PK) | `SB-ORD-00001` .. `SB-ORD-12000` | No | Unique sales receipt identifier |
| `customer_id` | `String` | FK -> `customers._id` | Valid `SB-CUS-#####` | No | Purchasing customer reference |
| `order_date` | `ISODate` | Attribute | UTC timestamp (Sep–Nov 2026) | No | Transaction checkout timestamp |
| `channel` | `String` | Attribute | `Online` (60.7%), `In-Store` (39.3%) | No | Sales channel |
| `payment_method` | `String` | Attribute | `UPI`, `Card`, `NetBanking`, `Cash` | No | Tender type (`Cash` restricted to `In-Store`) |
| `payment_status` | `String` | Attribute | `Paid` (11,533), `Refunded` (467) | No | Settlement outcome |
| `items[].book_id` | `String` | FK -> `books._id` | Valid `SB-BK-#####` | No | Referenced catalog edition inside line item |
| `items[].title` | `String` | Embedded Snapshot | Text | No | Point-in-time book title snapshot at checkout |
| `items[].qty` | `Int32` | Embedded (1:Few) | Copies (`>= 1`) | No | Quantity purchased for that line item |
| `items[].unit_price_inr` | `Double` | Embedded Snapshot | INR (`> 0`) | No | Historical unit price charged at checkout |
| `total_amount_inr` | `Double` | Attribute | INR (`> 0`) | No | Total receipt amount (`qty * unit_price_inr`) |

---

## 4. `reviews` (`10,000` Clean Documents)
*Granularity: One document represents one customer book review and star rating submission.*

| Field Path | BSON Type | Key / Link | Units / Allowed Values | Nullable | Business Meaning |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `_id` | `String` | Primary Key (PK) | `SB-REV-00001` .. `SB-REV-10000` | No | Unique review identifier |
| `review_code` | `String` | Unique Key (UK) | `REV-2026-#####` | No | Natural business key used for deduplication |
| `book_id` | `String` | FK -> `books._id` | Valid `SB-BK-#####` | No | Reviewed catalog title |
| `customer_id` | `String` | FK -> `customers._id` | Valid `SB-CUS-#####` | No | Authoring customer account |
| `rating` | `Int32` | Attribute | Stars (`1–5`; mean `3.93`) | No | Customer star rating (clamped to `[1, 5]`) |
| `sentiment` | `String` | Attribute | `Positive`, `Neutral`, `Negative` | No | Polarity label (see note below on 32 backfill mismatches) |
| `review_date` | `ISODate` | Attribute | UTC timestamp (Sep–Nov 2026) | No | Review submission date |
| `review_meta.verified_purchase` | `Boolean` | Embedded (1:1) | `true`, `false` | No | Flags verified buyers |
| `review_meta.platform` | `String` | Embedded (1:1) | `Mobile App`, `Web`, `In-Store Kiosk` | No | Review submission channel |
| `review_meta.helpful_votes` | `Int32` | Embedded (1:1) | Votes (`0–15`) | No | Community helpfulness counter |

---

## 5. `inventory_restocks` (`10,000` Clean Documents)
*Granularity: One document represents one inbound wholesale inventory replenishment shipment.*

| Field Path | BSON Type | Key / Link | Units / Allowed Values | Nullable | Business Meaning |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `_id` | `String` | Primary Key (PK) | `SB-RST-00001` .. `SB-RST-10000` | No | Unique restock shipment identifier |
| `batch_code` | `String` | Unique Key (UK) | `BATCH-2026-#####` | No | Warehouse receiving batch code (deduplication key) |
| `book_id` | `String` | FK -> `books._id` | Valid `SB-BK-#####` | No | Restocked catalog title |
| `qty_added` | `Int32` | Attribute | Copies (`10–90`) | No | Wholesale units delivered in shipment |
| `unit_cost_inr` | `Double` | Attribute | INR (`₹177.85–₹966.58`) | No | Wholesale procurement unit cost |
| `restock_date` | `ISODate` | Attribute | UTC timestamp (Sep–Nov 2026) | No | Shipment receiving date |
| `status` | `String` | Attribute | `Received`, `Inspected`, `Shelved` | No | Warehouse put-away workflow state |
| `supplier.name` | `String` | Embedded (1:1) | 4 wholesale suppliers | No | Distributor name |
| `supplier.city` | `String` | Embedded (1:1) | Hub city | No | Supplier dispatch city |
| `supplier.lead_time_days` | `Int32` | Embedded (1:1) | Days (`2–5`) | No | Contracted SLA delivery lead time |

---

## Data Quality Notes
- **Valid Optional Nulls:** `books.publisher.city` (`2,500`), `customers.contact.phone` (`1,250`), and `customers.contact.city` (`628` / `6.28%`) are intentionally nullable and were retained without imputation.
- **Sentiment Backfill Note:** Uniformly backfilling 80 null `reviews.sentiment` values to `"Positive"` left **32** reviews whose `sentiment` (`"Positive"`) disagrees with `rating` (`1–3` stars). Downstream sentiment work should derive polarity directly from `rating`.