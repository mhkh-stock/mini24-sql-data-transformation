# Mini #24 — SQL Data Transformation Pack: full documentation

I am Muhammad Hashir. This document explains the whole project in one place: what it is, what data it uses,
how each query works, what comes out, and where the limits are.

**SAMPLE / DEMO data only.** The shop is fictional. The customers are fictional. The sales are fictional. I
never claim this as real client work. The SQL techniques are the real part.

## 1. Overview

This is a SQL data transformation pack. It takes one deliberately messy sales extract. It cleans that
extract with ten SQL techniques. Each technique is its own `.sql` file. Each technique also has a CSV with
its exact expected output.

The ten techniques are:

1. CASE recode and price bands.
2. CAST and type conversion.
3. String cleaning.
4. Date parsing.
5. NULL handling.
6. Dedup with ROW_NUMBER().
7. Pivoting with CASE.
8. Conditional aggregation.
9. Splitting a composite code.
10. A full bronze-to-silver pipeline.

Techniques 1 to 9 each fix one kind of mess. Technique 10 chains all of them into one clean mart. The mart
must reconcile with the source. If it does not reconcile, the cleaning is wrong.

The pack runs on SQLite. It needs only Python 3 and its standard library. There is nothing to install.
`requirements.txt` says the same thing in two lines.

Who is this for? It is for a hiring manager who wants proof of SQL cleaning skill. It is for a learner who
wants one small file per technique. It is also for me, as a reference I can reuse on real extracts. Every
query states its problem in its header comment. Every query states its expected result in the same header.
So a reader can run a query and check the answer at once.

The raw layer holds 112 rows in total. That is 15 customer rows, 9 products, 34 order rows and 54 lines. The
clean mart holds 52 order lines. It covers 32 orders and 10 buying customers. Clean revenue is PKR 346,800.
The check suite runs 210 checks. All 210 pass.

## 2. Business problem

The business question is short. "Can I trust this extract?" "And what does it take to make it trustworthy?"

Real source systems rarely send clean tables. They send prices as text, like "Rs. 2,500". They send dates in
two formats side by side. They spell one category nine different ways. They spell three channels eleven
different ways. They leave fields blank. They send the same customer twice. They pack two facts into one
code, like "LAH-00001".

None of that data can go straight into a dashboard. Text prices do not sum. Mixed dates do not group by
month. Nine category spellings make nine fake categories. Duplicate rows double-count customers and revenue.
A blank price can quietly become a free item. That last one is the dangerous one. In SQLite, `CAST('' AS
INTEGER)` returns 0. So a missing price looks like PKR 0 if I parse it carelessly.

This pack answers the question in a practical way. It shows the mess exactly as it arrived. It fixes one
kind of mess per file. It writes every cleaning rule down in the open. It keeps the raw column beside the
cleaned column. Then it proves the clean result reconciles to the rupee.

There is a second question under the first one. "Can another analyst check my work?" That is why every
technique ships its expected output as a CSV. That is why the checks recompute every number from the raw
files. A cleaning step nobody can audit is a step nobody can trust.

## 3. What it delivers

The pack delivers five things.

First, ten runnable SQL files in `sql/`. Each file runs on its own against the demo database. Each file
opens with the problem, the method and the expectation.

Second, ten expected-output CSVs in `outputs/`. Together they hold 262 data rows. That is 9 + 54 + 15 + 34 +
54 + 12 + 6 + 4 + 32 + 52. A reader can diff a fresh query run against the shipped CSV.

Third, one clean mart. Technique 10 produces it as a single SELECT. It has 52 rows and 15 clean columns. One
row is one order line. Every column is typed, named and free of NULLs.

Fourth, a teaching write-up in `outputs/findings.md`. It gives the headline numbers first. Then it explains
what each technique proves. It names one common mistake per technique.

Fifth, proof. `outputs/summary.json` holds every headline number. `outputs/test_results.json` holds the
check result. `src/checks.py` recomputes all of it from the raw CSVs.

The verified headline numbers are:

| Measure | Value |
|---|---|
| Raw customer rows | 15, for 12 unique customers |
| Raw products | 9 |
| Raw order rows | 34, for 32 unique orders |
| Raw order lines | 54, for 52 unique lines |
| Clean customers | 12 |
| Clean orders | 32 |
| Clean lines | 52 |
| Units sold | 81 |
| Clean revenue | PKR 346,800 |
| Dedup removed | 3 customer rows, 2 order rows, 2 line rows |
| NULLs fixed by rule | 2 lines, worth PKR 32,500 |
| NULL-fixed share of revenue | 9.37% |
| Months covered | Jan to Jun 2026, 6 months |
| Buying customers in the mart | 10 of 12 |
| Products sold | 8 of 9 |
| Unknown-city orders | 5 |
| Premium lines (PKR 10,000+) | 8 |
| Checks | 210 passed, 0 failed |

Revenue by month is:

| Month | Orders | Revenue (PKR) |
|---|---|---|
| 2026-01 | 5 | 37,100 |
| 2026-02 | 6 | 50,000 |
| 2026-03 | 4 | 30,500 |
| 2026-04 | 5 | 62,100 |
| 2026-05 | 5 | 72,900 |
| 2026-06 | 7 | 94,200 |
| Total | 32 | 346,800 |

Revenue by channel is nearly level. Phone is PKR 117,000, which is 33.74%. Online is PKR 116,600, which is
33.62%. In-Store is PKR 113,200, which is 32.64%. Orders by channel are Online 11, In-Store 10 and Phone 11.

Revenue by category is also nearly level at the top. Kitchen is PKR 106,000, which is 30.57%. Furniture is
PKR 105,600, which is 30.45%. Electronics is PKR 104,000, which is 29.99%. Stationery is PKR 31,200, which
is 9.00%.

The average order is PKR 10,837.50. The median order is PKR 10,250. The smallest order is PKR 2,400. The
largest order is PKR 20,400. The average line is PKR 6,669.23. The smallest line is PKR 1,200. The largest
line is PKR 18,000.

I state these numbers here because the code proves them. Section 9 explains how the checks prove them.
Section 11 puts the evidence beside each result.

## 4. Data

All data in this project is SAMPLE data. I invented the shop, the people and the sales. The shop is called
"Noor Electronics". It is the same fictional shop I used in earlier minis. The period is January to June
2026. Order dates run from 2026-01-08 to 2026-06-28. The currency is Pakistani rupees, written as PKR.

I generated the data with `src/generate_data.py`. Every value is a hard-coded literal. There is no
randomness and no network call. Re-running the generator gives byte-identical files. The checks prove that
on every run.

The mess is planted on purpose. That is the honest label for it. Every messy value parses back to one clean
value. So the clean mart must reconcile exactly to PKR 346,800. If it does not, my cleaning is wrong, not
the data. Real source mess is less tidy than this. Section 12 says what that means for reuse.

There are four raw files in `data/raw/`. Each file name ends in `_SAMPLE.csv`. That suffix is deliberate.
Nobody should mistake these files for a real extract.

### 4.1 Customers: `customers_raw_SAMPLE.csv`

This file has 15 rows and 6 columns. The grain is one row per customer record version. It is not one row per
customer. Three customer codes appear twice. They are CUST-001, CUST-003 and CUST-007. So 15 rows hold 12
unique customers.

The columns are `customer_code`, `name`, `city`, `signup_date_text`, `email` and `updated_at`. Codes run
from CUST-001 to CUST-012. Names arrive in mixed case. One name has two leading spaces: "  ayesha khan". Two
names arrive in full capitals. Cities arrive in mixed case too. One city is "  rawalpindi " with spaces on
both sides. Three raw rows have a blank city. Four raw rows have a blank email. Signup dates mix ISO and
DD/MM/YYYY. Six raw signup dates use slashes and nine use ISO. After dedup, three signup dates still use
slashes. `updated_at` is the row version date. The latest row per code wins the dedup.

After dedup, the 12 customers are Ayesha Khan in Lahore, Bilal Ahmed in Karachi, Fatima Noor in Islamabad,
Hassan Raza in Rawalpindi, Zainab Ali with no city, Usman Tariq in Peshawar, Maryam Siddiqui in Lahore, Ali
Nawaz in Multan, Sara Malik in Faisalabad, Omar Farooq with no city, Hina Shah in Quetta and Danish Iqbal in
Hyderabad. Only 10 of the 12 ever ordered. Hina Shah and Danish Iqbal never bought anything. Two deduped
customers have no city on file. They are Zainab Ali and Omar Farooq. Two deduped customers have no email on
file. They are Usman Tariq and Sara Malik.

### 4.2 Products: `products_raw_SAMPLE.csv`

This file has 9 rows and 4 columns. The grain is one row per catalogue product. The columns are
`product_code`, `name`, `category_raw` and `price_text`. Codes run from PRD-01 to PRD-09.

The category column holds 9 raw spellings. They are "electronics", "Electronics ", "ELECTRONICS",
"Furniture", "furniture", "stationery", "Kitchen", "kitchen " and "Elec.". Those nine spellings mean four
real categories. Electronics has four products. Furniture has two products. Kitchen has two products.
Stationery has one product.

Prices arrive as text, like "Rs. 2,500". The dearest product is the Office Chair at PKR 18,000. The cheapest
is the Notebook Set at PKR 1,200. The Bluetooth Speaker costs PKR 6,500. It never sold, so it never reaches
the mart. That is why the mart holds 8 products, not 9.

### 4.3 Orders: `orders_raw_SAMPLE.csv`

This file has 34 rows and 6 columns. The grain is one row per order record version. Orders 7 and 19 each
appear twice. The second copy of each is a stale row. So 34 rows hold 32 unique orders.

The columns are `order_id`, `customer_code`, `order_date_text`, `channel_raw`, `order_code` and
`updated_at`. Order ids run from 1 to 32. Buyers run from CUST-001 to CUST-010. Order dates mix two formats.
Among the 34 raw rows, 17 use DD/MM/YYYY and 17 use ISO. Among the 32 live orders, 16 use each format. The
two stale rows add one of each format.

The channel column holds 11 raw spellings. Online arrives as "online", "Online", "ONLINE" and "online ".
In-Store arrives as "in-store", "In Store", "instore" and "In-Store". Phone arrives as "phone", "Phone" and
"PHONE". Cleaned, they mean Online 11 orders, In-Store 10, Phone 11.

I assigned the channel per order by hand in the generator. That way every month sells on all three channels.
A simple modulo rule would tie channel to order number. Order numbers run roughly in date order. So January
would have come out 100% Online. The hand assignment avoids that fake pattern.

The `order_code` packs two facts into one string. "LAH-00001" is a city code plus an order number. The city
codes are LAH, KHI, ISB, RWP, PEW, MUX, FSD, QUE, HYD and UNK. UNK means the customer had no city on file.
Five orders carry UNK: 12, 13, 23, 24 and 28. Those are Zainab Ali's and Omar Farooq's orders.

### 4.4 Order lines: `order_items_raw_SAMPLE.csv`

This file has 54 rows and 6 columns. The grain is one row per order-line record version. Lines 10 and 25
each appear twice as stale copies. So 54 rows hold 52 unique lines.

The columns are `line_id`, `order_id`, `product_code`, `quantity_text`, `unit_price_text` and `updated_at`.
Line ids run from 1 to 52. Products on lines run from PRD-01 to PRD-08. PRD-09 never sold, so it never
appears here.

Quantity arrives as text. Five lines carry spaces around the quantity. They are lines 9, 18, 27, 36 and 45.
Line 5 has a blank quantity. Price also arrives as text, in four shapes. Twelve lines use "Rs. 2,500" style
with a space. Fourteen lines use "Rs.2,500" style with no space. Thirteen lines add a trailing space after
the price. Fourteen lines are plain number text, like "1,200". Line 8 has a blank price. Those two blanks
are the NULL-handling lesson.

Line revenue is quantity times unit price, after cleaning. The 52 clean lines total PKR 346,800 and 81
units. If I sum technique 5 output without dedup, I get PKR 369,700. The extra PKR 22,900 is the two stale
lines counted twice. That gap is exactly why dedup comes before aggregation.

### 4.5 How blanks load

Empty CSV fields load as empty strings, not NULL. That is how the source sends them. The SQL turns blanks
into NULL with `NULLIF(TRIM(x), '')`. It does that before any CAST. Without that step, a blank price becomes
PKR 0. A blank quantity becomes a line that never happened.

## 5. Architecture / pipeline

The pipeline has four stages. Ingest, store, transform, then prove. There is no dashboard in this pack. The
outputs are CSVs, JSON and a findings document. That is deliberate. The skill on show is the transformation
itself.

Stage one is generation. `src/generate_data.py` writes the four raw SAMPLE CSVs. It writes them into
`data/raw/` by default. It also accepts an `--out-dir` argument. The checks use that argument to test
determinism. Generation is optional on a fresh clone. The CSVs already ship in the repo.

Stage two is the build. `src/build.py` deletes any old `data/demo.db`. It runs `data/schema.sql` to create
four bronze tables. It loads the four CSVs verbatim. Empty fields stay empty strings at load time. The load
does not clean anything. The mess stays visible for the SQL to fix.

Stage three is transformation. The build runs `sql/t01` to `sql/t10` in order. It writes one CSV per
technique into `outputs/`. It then derives `outputs/summary.json` from the results. Monthly revenue comes
from the technique 7 pivot. Category revenue comes from technique 8. Channel revenue comes from the
technique 10 mart itself. I read channel totals off the mart on purpose. An unmapped channel then stays in
the sum. It cannot vanish silently from the summary. The build prints the raw counts as it goes. It prints
each technique row count too. It ends with the mart line count, revenue and order count.

Stage four is proof. `src/checks.py` recomputes every number in Python. It re-implements the cleaning rules
without pandas. It rebuilds the database from scratch. It re-runs all ten SQL files. It compares each fresh
result with the shipped CSV. It compares summary, findings and README numbers. It re-runs the generator and
compares bytes. It re-runs the build and compares bytes again. `src/run_tests.py` is a thin wrapper around
the checks. It prints one PASS or FAIL line and sets the exit code.

The data flow in one line is this. Generator literals become raw CSVs. Raw CSVs become bronze tables. Bronze
tables become ten technique outputs. Technique 10 becomes the clean mart. Python checks then re-derive the
same answers alone.

Two design rules run through the whole pack. First, keep the raw beside the clean. Techniques 1 to 5 all
show raw and cleaned side by side. Second, never overwrite the bronze layer. The raw tables stay messy on
purpose. Any step can be re-run from the same starting point.

## 6. Database design

The database is a single SQLite file, `data/demo.db`. The build creates it locally. It is not part of the
repo. `.gitignore` excludes `*.db` for that reason. Anyone can rebuild it from the schema and the CSVs.

`data/schema.sql` defines four bronze tables. They are `raw_customers`, `raw_products`, `raw_orders` and
`raw_order_items`. The schema drops each table if it already exists. So a rebuild always starts from a clean
slate.

The design choice is simple. Almost every column is TEXT. There are no primary keys and no foreign keys.
There are no CHECK constraints either. That is not laziness. Bronze means "as it arrived". If the load
enforced types, the mess would hide. The SQL techniques need the mess visible to fix it.

`raw_customers` has six TEXT columns. They match the customers CSV exactly. `customer_code` and `updated_at`
are NOT NULL. Name, city, signup date and email may be blank text.

`raw_products` has four TEXT columns. `product_code` and `name` are NOT NULL. Category and price stay raw
text.

`raw_orders` has six columns. `order_id` is INTEGER and NOT NULL. The other five columns are TEXT.
`customer_code` and `updated_at` are NOT NULL.

`raw_order_items` also has six columns. `line_id` and `order_id` are INTEGER and NOT NULL. Product code,
quantity text, price text and `updated_at` are TEXT. Quantity and price stay text until technique 2 parses
them.

Relationships exist by meaning, not by constraint. An order line belongs to one order through `order_id`. An
order belongs to one customer through `customer_code`. A line belongs to one product through `product_code`.
The queries join on those keys. The schema sets `PRAGMA foreign_keys = ON`. But it declares no foreign keys
to enforce. So referential integrity is a data property here. The checks confirm the joins reconcile on the
sample. They do not prove an orphan row would be caught. Section 12 returns to that point.

There is no silver table in the database. Technique 10 is a SELECT, not a CREATE TABLE. I kept it a SELECT
so the file runs standalone. It runs the same way as the other nine files. In production, that SELECT
becomes a table build. The findings document says so in plain words.

The mart grain is one row per order line. Its 15 columns are `order_id`, `order_date`, `month`,
`customer_code`, `customer_name`, `city`, `channel`, `order_code`, `city_code`, `product_code`,
`product_name`, `category`, `quantity`, `unit_price_pkr` and `line_revenue_pkr`. Order facts repeat on each
line of the same order. That is normal for a line-grain mart. It is the right grain for revenue by month,
channel and category, which is what this pack reports.

## 7. Transformation & analysis logic

This section walks the ten techniques in order. Each one states the rule, then the result on the sample. The
order matters. Dedup comes before cleaning. Parsing comes before aggregating. NULL rules come before
revenue. Technique 10 chains the steps in that dependency order.

### 7.1 Technique 1: CASE recode and price bands

File: `sql/t01_case_category_price_bands.sql`. It returns 9 rows, one per product.

One CASE maps each raw category spelling to one clean name. The match key is `UPPER(TRIM(category_raw))`.
"ELECTRONICS" and "ELEC." both become Electronics. "FURNITURE" becomes Furniture. "STATIONERY" becomes
Stationery. "KITCHEN" becomes Kitchen. The ELSE branch labels anything else as "UNMAPPED: " plus the raw
value. Nothing is silently dropped. On the sample, 0 categories are unmapped.

A second CASE bands the parsed price. Under PKR 3,000 is Budget. PKR 3,000 to 9,999 is Mid-range. PKR 10,000
and above is Premium. The result is 2 Budget, 5 Mid-range and 2 Premium. Budget holds the Notebook Set at
PKR 1,200 and the Wireless Mouse at PKR 2,500. Premium holds the Dinner Set at PKR 14,500 and the Office
Chair at PKR 18,000. The price parse is technique 2 logic, inlined here. I inlined it so this file runs on
its own.

The lesson is about abbreviations. "Elec." is a spelling, not a category. A CASE that only handles spellings
already seen will misfile the next new spelling. The ELSE branch is where that failure stays visible.

### 7.2 Technique 2: CAST and type conversion

File: `sql/t02_cast_text_to_numbers.sql`. It returns 54 rows, every raw line, duplicates included. Dedup is
technique 6, so this file does not dedup.

The parse has three steps. First, `NULLIF(TRIM(x), '')` turns blanks into NULL. Second, REPLACE strips
"Rs.", commas and spaces. Third, CAST converts the remaining digits to INTEGER. Quantity needs only the
first and third steps. "Rs. 8,500" becomes 8500. "Rs.2500" becomes 2500. " 1 " becomes 1. Line 1 proves the
arithmetic: 2 times 2,500 is PKR 5,000.

Exactly two cells come out NULL. Line 5 has a NULL quantity. Line 8 has a NULL price. Line revenue is NULL
on those two lines. That is correct at this stage. Technique 5 fills them by rule. Summing the non-NULL
revenue here gives PKR 337,200. That number is not clean revenue. It still counts the two stale lines. It
still misses the two NULL-fixed lines. I keep it in this document as a warning example.

### 7.3 Technique 3: string cleaning

File: `sql/t03_string_cleaning.sql`. It returns 15 rows, one per raw customer row. Duplicates stay in,
because dedup is technique 6.

TRIM removes leading and trailing spaces. REPLACE collapses a double space inside the name. UPPER gives one
canonical case for grouping. SUBSTR with INSTR splits first name from last name. Email gets LOWER instead of
UPPER. A mailbox does not care about case. NULLIF turns a blank city into NULL. A blank city is not a place,
so NULL is the honest value.

The raw column stays beside every cleaned column. "  ayesha khan" trims to "ayesha khan". It uppers to
"AYESHA KHAN". It splits into first "ayesha" and last "khan". "  rawalpindi " uppers to "RAWALPINDI". The
output has 12 columns. They are code, raw name, trimmed name, upper name, first name, last name, raw city,
trimmed city, upper city, NULLIF city, cleaned email and `updated_at`.

One honest note belongs here. No sample name actually contains a double space. The REPLACE step is correct,
but the sample never fires it. All sample emails already arrive in lower case too. So the LOWER step also
changes nothing on this data. Both steps are standard practice. Neither is proven by this dataset. Section
12 lists that as a limit.

### 7.4 Technique 4: date parsing

File: `sql/t04_date_parsing.sql`. It returns 34 rows, one per raw order row.

A CASE spots the slash format with `LIKE '%/%'`. It rebuilds "08/01/2026" as "2026-01-08" with SUBSTR.
Characters 7 to 10 are the year. Characters 4 to 5 are the month. Characters 1 to 2 are the day. ISO values
pass through untouched. So order 1 becomes 2026-01-08, which is 8 January. It is not 1 August.
`strftime('%Y-%m', ...)` then pulls the month. A `date()` test marks each row "valid" or "INVALID". All 34
rows are valid. Zero dates are invalid after parsing.

The rule lives in one CASE expression. The pipeline reuses the same expression. Two different date parsers
in one codebase is how a report ends up counting January twice. One parser, written once, is the safer
pattern. In this pack the expression is copied between files. Each file must run standalone, so I accept the
copy. The checks hold all copies to the same answers.

### 7.5 Technique 5: NULL handling

File: `sql/t05_null_handling.sql`. It returns 54 rows, duplicates included.

Two lines are missing a value. Line 5 has no quantity. Line 8 has no price. Dropping both lines would lose
PKR 32,500. Zero-filling both would book two free items. Neither answer is acceptable. So the file states
two rules in the open.

Rule one: a missing quantity counts as 1. The item was still sold once. Only the quantity field was left
blank. Line 5 becomes one Office Chair at PKR 18,000.

Rule two: a missing price falls back to catalogue price. The till price on the day is unknown. The catalogue
price is the documented fallback. Line 8 becomes one Dinner Set at PKR 14,500. The catalogue price comes
from a join to `raw_products`.

COALESCE applies both rules. A `null_flag` column marks every touched line. Exactly 2 rows carry the flag
"fixed NULL". The other 52 rows carry "ok", stale duplicates included. Cleaned quantity and price are never
NULL in the output. A reviewer can find both fixed lines by the flag. A rule that is not written down is a
guess. The next analyst cannot check a guess.

### 7.6 Technique 6: dedup with ROW_NUMBER()

File: `sql/t06_dedup_row_number.sql`. It returns 12 rows, one per customer.

The pattern is ROW_NUMBER() over a partition. Partition by `customer_code`. Order by `updated_at`
descending. Keep only row number 1. That keeps the latest version of each customer. Fifteen raw rows become
12 customers.

CUST-001 keeps "Ayesha Khan", updated 2026-03-10. It drops the "  ayesha khan" row from 2026-01-05. CUST-003
keeps "Fatima Noor" of Islamabad, 2026-04-02. It drops the blank-city row from 2026-02-01. CUST-007 keeps
"Maryam Siddiqui", updated 2026-03-20. It drops the lower-case row from 2026-03-15.

DISTINCT cannot do this job. The duplicate rows differ from each other. Older name, older city, older date.
So they are not duplicates to DISTINCT. The same pattern dedups orders by `order_id`. It takes 34 order rows
down to 32. It dedups lines by `line_id`. It takes 54 line rows down to 52. Technique 10 uses all three
partitions.

One caution: the output is deduped, not cleaned. Names like "bilal ahmed" and "SARA MALIK" stay as sent.
Cities like "  rawalpindi " stay as sent. Signup dates in slash format stay as sent. Cleaning those values
is the pipeline's job.

### 7.7 Technique 7: pivoting with CASE

File: `sql/t07_pivot_sales_by_channel.sql`. It returns 6 rows, one per month.

SQLite has no PIVOT keyword. So each channel column is a conditional sum. `SUM(CASE WHEN channel = 'Online'
THEN revenue END)`. COALESCE wraps each column with a 0 fallback. A month with no sales on a channel shows
0. It does not show a blank that looks like missing data.

Before pivoting, the query cleans its inputs. It dedups orders and lines. It parses prices and dates. It
fills the two NULLs by the technique 5 rules. It normalises channel spelling. Normalising means trim,
upper-case, strip spaces and hyphens, then CASE to Online, In-Store or Phone. Eleven raw spellings collapse
to three channels.

The pivot result is:

| Month | Online | In-Store | Phone | Total | Orders |
|---|---|---|---|---|---|
| 2026-01 | 19,300 | 11,800 | 6,000 | 37,100 | 5 |
| 2026-02 | 15,600 | 9,900 | 24,500 | 50,000 | 6 |
| 2026-03 | 9,300 | 14,500 | 6,700 | 30,500 | 4 |
| 2026-04 | 14,900 | 26,800 | 20,400 | 62,100 | 5 |
| 2026-05 | 31,800 | 19,200 | 21,900 | 72,900 | 5 |
| 2026-06 | 25,700 | 31,000 | 37,500 | 94,200 | 7 |

Every month sells on all three channels. Row totals are the monthly revenue. Column totals are the channel
revenue. Both directions reconcile to PKR 346,800. The orders column sums to 32.

### 7.8 Technique 8: conditional aggregation

File: `sql/t08_conditional_aggregation_kpis.sql`. It returns 4 rows, one per category, richest first.

One GROUP BY answers several questions at once. Revenue by channel uses SUM with CASE per channel. Premium
lines use SUM with CASE on revenue. A premium line is PKR 10,000 or more. Average line value uses
ROUND(AVG(...), 2). Share of total uses a window over the grouped result. `SUM(SUM(revenue)) OVER ()` is the
grand total. So the denominator needs no second query.

The result is:

| Category | Lines | Orders | Revenue | Avg line | Premium | Share |
|---|---|---|---|---|---|---|
| Kitchen | 14 | 14 | 106,000 | 7,571.43 | 4 | 30.57% |
| Furniture | 10 | 10 | 105,600 | 10,560.00 | 4 | 30.45% |
| Electronics | 19 | 16 | 104,000 | 5,473.68 | 0 | 29.99% |
| Stationery | 9 | 9 | 31,200 | 3,466.67 | 0 | 9.00% |

Kitchen leads on revenue. Furniture has the highest average line. Furniture and Kitchen share the premium
lead, 4 each. All 8 premium lines are Office Chairs or Dinner Sets. Electronics has the most lines, 19, and
no premium lines. It sells volume, not ticket size. The four shares sum to 100.01% after rounding. That is a
rounding artefact, not missing revenue. The four revenues sum to exactly PKR 346,800.

Channel splits inside each category also reconcile. Kitchen splits Online 36,900, In-Store 38,600, Phone
30,500. Furniture splits 16,800, 48,600 and 40,200. Electronics splits 54,500, 14,000 and 35,500. Stationery
splits 8,400, 12,000 and 10,800. Each split sums back to its category revenue.

### 7.9 Technique 9: splitting the composite code

File: `sql/t09_split_order_code.sql`. It returns 32 rows, one per deduped order.

INSTR finds the hyphen in the order code. SUBSTR takes the text before it as the city code. SUBSTR takes the
text after it as the number. CAST turns the number into an integer. So it sorts and compares as a number,
not as text. A CASE then maps the code to a city name. LAH is Lahore, KHI is Karachi, ISB is Islamabad. RWP
is Rawalpindi, PEW is Peshawar, MUX is Multan. FSD is Faisalabad, QUE is Quetta, HYD is Hyderabad. UNK is
Unknown, and anything else is UNMAPPED.

Order 1 splits into LAH, 1 and Lahore. Order 28 splits into UNK, 28 and Unknown. Five orders carry UNK: 12,
13, 23, 24 and 28. Every order number equals its order id. "Unknown" is the honest label for those five
orders. Inventing a city would corrupt any city report. Nobody could trace the invention back later.

### 7.10 Technique 10: the full pipeline

File: `sql/t10_clean_transform_pipeline.sql`. It returns 52 rows and 15 columns. It is the longest file in
the pack, at 157 lines.

Four CTEs do the cleaning, one per source table. `customers_clean` dedups, trims, collapses double spaces,
proper-cases the two-word name, turns a blank city into "Unknown", and converts slash signup dates to ISO.
`products_clean` recodes the category and parses the catalogue price. `orders_clean` dedups, converts dates,
normalises the channel, and splits out the city code. `lines_clean` dedups, parses quantity and price,
applies both NULL rules, and prepares line revenue. The final SELECT joins the four CTEs. It orders by order
id, then line id.

Proper-casing uses SUBSTR and INSTR. The first letter of each word goes upper. The rest of each word goes
lower. "bilal ahmed" becomes "Bilal Ahmed". "SARA MALIK" becomes "Sara Malik". "  rawalpindi " becomes
"Rawalpindi". Blank city becomes "Unknown" through COALESCE. So Zainab Ali and Omar Farooq show city
"Unknown".

The mart reconciles exactly. 52 lines, 32 distinct orders, 10 distinct customers. 8 distinct products, PKR
346,800 total revenue. Zero NULLs in any column. Zero unmapped categories or channels. Five orders from
Unknown city. Every row revenue equals quantity times unit price. Every date is ISO and ten characters long.

City order counts in the mart are Lahore 7, Karachi 4, Islamabad 4, Rawalpindi 3, Peshawar 3, Multan 3,
Faisalabad 3 and Unknown 5. Those counts sum to 32 orders.

## 8. Outputs

All outputs live in `outputs/`. There are ten technique CSVs, one findings document, one summary JSON and
one test-results JSON. That is 13 files in the folder.

| Output | Rows | Columns | What it shows |
|---|---|---|---|
| `technique_01_case_category_price_bands.csv` | 9 | 6 | Raw and clean category, parsed price, price band per product |
| `technique_02_cast_text_to_numbers.csv` | 54 | 8 | Raw and parsed quantity and price per raw line, duplicates included |
| `technique_03_string_cleaning.csv` | 15 | 12 | Raw and cleaned name, city and email per raw customer row |
| `technique_04_date_parsing.csv` | 34 | 6 | Raw date, ISO date, month and validity per raw order row |
| `technique_05_null_handling.csv` | 54 | 11 | Parsed and rule-filled quantity and price, with a NULL flag |
| `technique_06_dedup_row_number.csv` | 12 | 6 | Latest row per customer after dedup |
| `technique_07_pivot_sales_by_channel.csv` | 6 | 6 | Monthly revenue by channel, with row total and order count |
| `technique_08_conditional_aggregation_kpis.csv` | 4 | 10 | Per-category lines, orders, revenue, channel split, average, premium count, share |
| `technique_09_split_order_code.csv` | 32 | 5 | City code, order number and city name per deduped order |
| `technique_10_clean_transform_pipeline.csv` | 52 | 15 | The clean mart, one row per order line |

Row counts exclude the header row in each CSV. Techniques 2, 3, 4 and 5 keep duplicate rows on purpose.
Their row counts are raw counts, not clean counts. Techniques 6, 7, 8, 9 and 10 work on deduped data. That
difference is stated in each SQL header. It is also the most common way to misread this pack. Summing
technique 5 revenue gives PKR 369,700. That is not a finding. It is the stale lines counted twice.

`outputs/findings.md` is the reading deliverable. It is 158 lines. It opens with the headline numbers. It
then explains each technique in one short section. It ends with the two traps and the limits. The two traps
are "a blank is not a zero" and "cleaning that does not reconcile is guessing".

`outputs/summary.json` is the machine-readable summary. It holds raw counts, clean counts and dedup
removals. It holds the NULL-fixed count and clean revenue. It holds monthly, channel and category revenue.
It holds technique row counts. It holds distinct customers and products in the mart. It holds unknown-city
orders, months and orders by channel. `src/build.py` derives every value from query results. No value in it
is typed by hand.

`outputs/test_results.json` records the last check run. It holds checks passed, checks failed, the failed
list and the total. The shipped copy reads 210 passed, 0 failed, total 210. `src/checks.py` rewrites this
file on every run.

There is no chart and no dashboard in the outputs. That is a scope choice, not a gap I forgot. Other minis
in my portfolio cover visualisation. This pack proves the layer underneath the chart. A chart built on
unclean data is decoration. This pack is about earning the right to chart.

## 9. Data-quality checks

The check suite is `src/checks.py`. It is 747 lines of standard-library Python. It uses no pandas and no
third-party package. It runs 210 checks. All 210 pass on the shipped sample. `src/run_tests.py` runs the
same suite. It adds one PASS or FAIL verdict line. Its exit code is 0 only when every check passes.

The checks are independent of the SQL. I re-implemented the cleaning rules in Python. Price parsing, date
parsing, category recode, channel recode, dedup and both NULL rules all exist twice. Once in SQL, once in
Python. The two implementations must agree on every number. That agreement is the real test.

The 210 checks fall into these groups:

| Group | Checks | What it proves |
|---|---|---|
| Required files present | 1 | Every shipped file exists before any read happens |
| Raw file shape | 12 | Row counts, unique keys, duplicate keys, spelling counts |
| Clean lines in Python | 3 | 52 lines, PKR 346,800, 81 units |
| Aggregates in Python | 6 | Monthly, category and channel revenue, orders and shares |
| Database counts | 1 | Bronze tables match the CSV row counts |
| Fresh query comparison | 20 | Each SQL file exists and its fresh output matches the shipped CSV row for row |
| Technique spot checks | 67 | The named examples and totals inside t01 to t10 |
| Reconciliation | 6 | Mart, pivot, category table and Python totals all agree |
| summary.json | 20 | Every summary value equals the recomputed value |
| CSV headers | 10 | Each technique CSV header matches its contract exactly |
| findings.md and README.md | 45 | Headline numbers appear in both documents and neither claims real client work |
| Generator determinism | 5 | Re-generated raw CSVs are byte-identical |
| Build reproducibility | 3 | Rebuilt technique CSVs and summary are byte-identical |
| Repo furniture | 9 | requirements, .gitignore, schema, file counts, licence text |
| Check-count pin | 2 | Channel totals sum to revenue and the README check count equals the real suite size |

The technique spot checks break down as t01 6, t02 7, t03 5, t04 5, t05 6, t06 6, t07 7, t08 8, t09 5 and
t10 12. Those ten numbers sum to 67. The full group table sums to 210.

Three checks deserve a plain explanation. First, the fresh query comparison. The suite rebuilds
`data/demo.db` from the raw CSVs. It re-runs all ten SQL files against that database. It compares each
result with the shipped CSV. So a stale CSV cannot survive a check run. Second, the document checks. The
suite searches findings and README for each headline number as text. So the documents cannot drift from the
data silently. Third, the check-count pin. The README states the suite size as "210 checks". The last check
asserts the suite really ran 210. The claim can never drift from the real suite.

The suite is not read-only, and I say so plainly. It deletes and rebuilds `data/demo.db`. It re-runs
`src/build.py`, which rewrites the technique CSVs and `summary.json`. It rewrites
`outputs/test_results.json`. On the shipped sample every rewritten file is byte-identical to the file it
replaced. I verified that with file hashes before and after a run. Adding this DOCUMENTATION.md does not
break the suite. The required-files list does not name it. The suite still passes 210 of 210 with this file
present.

What the checks do not prove matters too. They pin the sample numbers exactly. So they will fail on
different input data by design. They prove this pack is internally consistent. They do not prove the rules
fit another shop's extract. Section 12 covers that gap.

## 10. How to run / reproduce

Five steps, from a fresh clone:

1. Clone the repo and enter the project folder.
   No dependency install is needed.
   Python 3 with its standard library is enough.
2. Run `python3 src/build.py`.
   This rebuilds `data/demo.db` from the raw CSVs.
   It re-runs all ten techniques.
   It rewrites the ten technique CSVs and `summary.json`.
   Expect the last line to report 52 lines, PKR 346,800
   revenue and 32 orders.
3. Run `python3 src/checks.py`.
   Expect "210 checks passed, 0 failed".
   Or run `python3 src/run_tests.py` for the same suite
   with a PASS verdict line.
4. Read `outputs/findings.md`.
   That is the deliverable a human should read first.
   Then open any technique CSV beside its SQL file.
5. To run one technique by hand, use the SQLite CLI.
   For example:
   `sqlite3 data/demo.db < sql/t07_pivot_sales_by_channel.sql`.
   Expect six monthly rows ending in June at PKR 94,200.

One warning about the generator. `python3 src/generate_data.py` regenerates the sample. It overwrites the
four raw CSVs with identical bytes. Do not run it after replacing the raw files with real data. It would
overwrite the real files with the sample. The README states the same warning.

To practise on other data, replace the raw CSVs. Keep the same file names and the same columns. Then re-run
the build only. Expect the checks to fail on the pinned sample numbers. That failure is correct behaviour
for this pack. The checks guard this sample, not arbitrary data. Read the technique outputs and judge them
by eye instead.

## 11. Results

The result is a clean mart that reconciles exactly. Raw input was 15 customer rows, 9 products, 34 order
rows and 54 line rows. Clean output is 12 customers, 32 orders and 52 lines. Dedup removed 7 stale rows in
total. That is 3 customers, 2 orders and 2 lines. NULL rules fixed 2 lines worth PKR 32,500. That is 9.37%
of clean revenue. Dropping those lines would understate revenue by 9.37%. Zero-filling them would book two
free items. Clean revenue is PKR 346,800 across 81 units.

The evidence is three-way agreement. The Python recomputation gives PKR 346,800. The technique 7 pivot
totals PKR 346,800. The technique 8 category table totals PKR 346,800. The technique 10 mart totals PKR
346,800. Monthly, channel and category splits agree across Python, the pivot, the category table and the
mart. The checks assert each of those equalities by name.

The business reading of the sample is simple. Revenue grows across the half year, with one dip. January is
PKR 37,100 and June is PKR 94,200. March dips to PKR 30,500, the lowest month. June alone is 27.16% of
half-year revenue. No channel dominates. Phone, Online and In-Store sit within PKR 3,800 of each other
across six months. No top category dominates either. Kitchen, Furniture and Electronics sit within PKR 2,000
of each other. Stationery is the small category at 9.00%. Furniture earns the most per line at PKR
10,560.00. Electronics earns the least per premium line, because it has none. Its 19 lines are all under PKR
10,000. The 8 premium lines are 4 Office Chairs and 4 Dinner Sets.

I read those patterns as sample patterns only. The shop is fictional and the channels were hand-assigned.
The value is not the pattern. The value is that every number traces to a rule. Each rule is written in a SQL
header or in the findings. Each number is recomputed by an independent Python path. That traceability is the
deliverable.

## 12. Limitations & honest notes

I list the limits plainly. None of these is fixed in this pack. Fixing them is future work, not hidden work.

The data is SAMPLE data. The store, sales and findings are invented. The mess is planted, not found. Real
mess has more formats and more spellings. Real mess has values that parse to nothing at all. This pack has
no reject table for unparseable rows. A production pipeline needs one. The checks assert 0 unmapped values
only because the planted mess is fully mapped.

Unmapped values are labelled, but not handled evenly. Technique 10 keeps an unmapped channel in the mart.
The build summary counts it in channel revenue. But technique 7 counts it in the row total only. Its channel
columns would not sum to that total. Technique 8 channel splits would miss it the same way. So a new channel
spelling needs a code edit. It does not flow through cleanly on its own.

Inner joins drop orphan rows silently. A line with an unknown product code drops out of techniques 5, 7, 8
and 10. An order with an unknown customer drops out of the mart. A line with an unknown order drops out of
techniques 7, 8 and 10, but stays in techniques 2 and 5. Nothing reports the dropped rows. There are no
foreign keys to catch them at load. The schema turns the foreign-keys pragma on. It declares no foreign
keys, so the pragma enforces nothing. A duplicated product code would multiply join rows. No unique
constraint prevents that either.

Proper-casing in pure SQL is brittle. The pipeline handles two-word names and one-word cities. A three-word
name keeps a space inside its last word. That word then lower-cases past its first letter. A two-word city
like "Dera Ghazi Khan" breaks the same way. A one-word name breaks the split, because INSTR finds no space
and returns 0. In production that step belongs in Python. Or it belongs in a mapping table. It does not
belong in a SUBSTR expression.

Two technique 3 steps are unproven by the sample. No sample name contains a double space. So the REPLACE
collapse never fires. All sample emails already arrive in lower case. So the LOWER step changes nothing.
Both steps are correct standard practice. The dataset simply never exercises them. The double-space REPLACE
also runs only once. A triple space becomes a double space, not a single one.

The price parser assumes one exact shape. It strips the exact text "Rs.", commas and spaces. A lower-case
"rs." would survive the REPLACE chain. CAST would then read it as 0, silently. A decimal price would
truncate to whole rupees. Any other currency marker would also parse toward 0. A blank catalogue price is
worse. In technique 1 it falls through both band tests. NULL is neither under 3,000 nor under 10,000. So a
blank price bands as Premium. That is a real edge-case bug in the band logic. It cannot fire on the sample,
where no catalogue price is blank. I leave it named here rather than hide it.

The date parser assumes zero-padded DD/MM/YYYY. Single-digit days or months would shift every SUBSTR
position. The validity test has a hole too. SQLite `date()` normalises impossible dates.
`date('2026-02-31')` returns 2026-03-03, not NULL. So technique 4 would mark 31 February as "valid". The
month column would quietly move it to March. The test catches unparseable text. It does not catch impossible
calendar dates.

Dedup trusts `updated_at` completely. There is no tiebreaker in the ROW_NUMBER ordering. Two rows with the
same key and same `updated_at` have no defined winner. The Python mirror keeps the last row on a tie. SQL
and Python could disagree on such input. Dropped stale rows are also not reported anywhere. A production
pipeline should log what dedup removed.

The NULL rules are judgement calls. Quantity 1 and catalogue price fit this sample. They may be wrong for a
real shop. The flag that marks fixed lines exists only in technique 5 output. The technique 10 mart has no
flag column. So the two fixed lines are indistinguishable in the mart. A reviewer must go back to technique
5 to find them.

Some cleaned values never reach the mart. The pipeline computes a clean signup date per customer. The final
SELECT does not output it. Email is cleaned in technique 3 and then dropped. There is no clean customer
dimension output. Technique 6 output is deduped but still messy. The summary still calls its count
"clean_customers". That label means deduped count, not cleaned rows.

Hard-coded lists are repeated across files. The category CASE appears in techniques 1, 8 and 10. The channel
CASE appears in techniques 7, 8 and 10. The price parse repeats in almost every file. The city-code CASE
lives only in technique 9. The mart carries city from the customer record. It carries city_code from the
order code. Nothing cross-checks that the two agree. On the sample they agree. On real data they could
disagree silently. Price bands and the PKR 10,000 premium line are fixed numbers in the SQL. A new category,
channel or band means editing SQL.

Two comments in the repo are stale. The schema comment says category holds 5 spellings. The real count is 9
spellings of 4 categories. The data dictionary repeats the same wrong count once. The schema also claims
SQLite 3.8.3 or later is enough. ROW_NUMBER needs SQLite 3.25 or later. The README top says the pack is
published on GitHub. Its last section still says "Not published yet". That last line is stale. I note these
here. I do not rewrite history inside this document. (Resolved 26 Dec 2026 testing cycle: schema/data-dictionary spelling count corrected to 9, SQLite floor corrected to 3.25+, README Published line now gives the GitHub URL.)

Scale and scope are small by design. One shop, six months, 52 clean lines. The patterns scale. The row
counts do not prove performance. There is no cost, margin, tax, discount or returns data. Revenue here is
gross line value only. There is no incremental load. Every build is a full rebuild from the raw files. The
checks pin sample numbers, so they guard this pack. They are not a general data-quality suite for new data.

## 13. File structure

The tree below lists 39 entries. One of them, `data/demo.db`, is generated locally and excluded from
the repo by `.gitignore`. So the repo itself holds 38 files including this document. Every file and
folder is listed below.

```text
mini24-sql-data-transformation/
├── DOCUMENTATION.md          This document: the full project write-up
├── LICENSE                   Proprietary licence notice, all rights reserved
├── README.md                 Project overview, key numbers, techniques, run steps
├── requirements.txt          States standard library only, no dependencies
├── .gitignore                Excludes caches, virtualenvs and *.db files
├── data/
│   ├── README.md             Data dictionary and the full mess inventory
│   ├── schema.sql            Bronze schema: four raw tables, mostly TEXT
│   ├── demo.db               Generated SQLite database, rebuilt by build.py, not in repo
│   └── raw/
│       ├── customers_raw_SAMPLE.csv    15 messy customer rows, 12 unique codes
│       ├── products_raw_SAMPLE.csv     9 products, messy categories and price text
│       ├── orders_raw_SAMPLE.csv       34 messy order rows, 32 unique ids
│       └── order_items_raw_SAMPLE.csv  54 messy line rows, 52 unique ids
├── sql/
│   ├── t01_case_category_price_bands.sql        Technique 1: CASE recode and price bands
│   ├── t02_cast_text_to_numbers.sql             Technique 2: CAST text to numbers
│   ├── t03_string_cleaning.sql                  Technique 3: TRIM, UPPER, REPLACE, SUBSTR
│   ├── t04_date_parsing.sql                     Technique 4: mixed dates to ISO
│   ├── t05_null_handling.sql                    Technique 5: COALESCE and NULLIF rules
│   ├── t06_dedup_row_number.sql                 Technique 6: dedup with ROW_NUMBER()
│   ├── t07_pivot_sales_by_channel.sql           Technique 7: pivot with CASE
│   ├── t08_conditional_aggregation_kpis.sql     Technique 8: conditional aggregation KPIs
│   ├── t09_split_order_code.sql                 Technique 9: split composite order code
│   └── t10_clean_transform_pipeline.sql         Technique 10: bronze-to-silver pipeline
├── src/
│   ├── generate_data.py      Regenerates the four SAMPLE CSVs, deterministic
│   ├── build.py              Builds the DB, runs all 10 queries, writes outputs
│   ├── checks.py             210 independent checks recomputed from raw CSVs
│   └── run_tests.py          Test runner: runs checks.py, prints PASS or FAIL
└── outputs/
    ├── findings.md           Teaching write-up: numbers and per-technique notes
    ├── summary.json          Every headline number, machine-readable
    ├── test_results.json     Last check run: 210 passed, 0 failed
    ├── technique_01_case_category_price_bands.csv       Technique 1 output, 9 rows
    ├── technique_02_cast_text_to_numbers.csv            Technique 2 output, 54 rows
    ├── technique_03_string_cleaning.csv                 Technique 3 output, 15 rows
    ├── technique_04_date_parsing.csv                    Technique 4 output, 34 rows
    ├── technique_05_null_handling.csv                   Technique 5 output, 54 rows
    ├── technique_06_dedup_row_number.csv                Technique 6 output, 12 rows
    ├── technique_07_pivot_sales_by_channel.csv          Technique 7 output, 6 rows
    ├── technique_08_conditional_aggregation_kpis.csv     Technique 8 output, 4 rows
    ├── technique_09_split_order_code.csv                Technique 9 output, 32 rows
    └── technique_10_clean_transform_pipeline.csv        Technique 10 output, the 52-row mart
```

That is the whole project. Ten techniques, one messy extract, one clean mart. Every number in this document
traces to the code. Every rule is written where a reviewer can argue with it.
