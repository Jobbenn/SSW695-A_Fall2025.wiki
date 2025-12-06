<html><body>
<!--StartFragment--><h1 data-start="273" data-end="301"><strong data-start="275" data-end="301">HealthBud Data Sources</strong></h1>
<p data-start="303" data-end="572">HealthBud relies on a combination of <strong data-start="340" data-end="378">public open-data nutrition sources</strong> and <strong data-start="383" data-end="429">custom application data stored in Supabase</strong>.<br data-start="430" data-end="433">
This page documents each major data source, how it is consumed by the application, how it is processed, and the licenses governing its use.</p>
<hr data-start="574" data-end="577">
<h2 data-start="579" data-end="597"><strong data-start="582" data-end="597">1. Overview</strong></h2>
<p data-start="599" data-end="667">HealthBud sources authoritative nutrition and product metadata from:</p>
<ol data-start="669" data-end="1199">
<li data-start="669" data-end="899">
<p data-start="672" data-end="697"><strong data-start="672" data-end="695">OpenFoodFacts (OFF)</strong></p>
<ul data-start="701" data-end="899">
<li data-start="701" data-end="784">
<p data-start="703" data-end="784">Used via the <strong data-start="716" data-end="738">RESTful Search API</strong> for real-time barcode and ingredient queries.</p>
</li>
<li data-start="788" data-end="899">
<p data-start="790" data-end="899">Also used via the <strong data-start="808" data-end="824">bulk dataset</strong> for internal population of HealthBud’s normalized food tables in Supabase.</p>
</li>
</ul>
</li>
<li data-start="901" data-end="1199">
<p data-start="904" data-end="931"><strong data-start="904" data-end="929">Supabase (PostgreSQL)</strong></p>
<ul data-start="935" data-end="1199">
<li data-start="935" data-end="995">
<p data-start="937" data-end="995">Stores all normalized food item records imported from OFF.</p>
</li>
<li data-start="999" data-end="1106">
<p data-start="1001" data-end="1106">Stores all user-created food entries, meal logs, serving sizes, preferences, and app-generated analytics.</p>
</li>
<li data-start="1110" data-end="1199">
<p data-start="1112" data-end="1199">OFF data is transformed, cleaned, deduplicated, and ingested into custom schema tables.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="1201" data-end="1204">
<h2 data-start="1206" data-end="1241"><strong data-start="1209" data-end="1241">2. OpenFoodFacts Data Source</strong></h2>
<h3 data-start="1243" data-end="1284"><strong data-start="1247" data-end="1284">2.1 OFF Search + Product REST API</strong></h3>
<p data-start="1286" data-end="1344">HealthBud integrates the OpenFoodFacts REST interface for:</p>
<ul data-start="1346" data-end="1575">
<li data-start="1346" data-end="1384">
<p data-start="1348" data-end="1384"><strong data-start="1348" data-end="1368">Barcode scanning</strong> (via UPC/EAN)</p>
</li>
<li data-start="1385" data-end="1424">
<p data-start="1387" data-end="1424"><strong data-start="1387" data-end="1405">Product search</strong> by name or brand</p>
</li>
<li data-start="1425" data-end="1496">
<p data-start="1427" data-end="1496"><strong data-start="1427" data-end="1470">Incremental data enrichment and prefill</strong> in “Add Food” workflows</p>
</li>
<li data-start="1497" data-end="1575">
<p data-start="1499" data-end="1575"><strong data-start="1499" data-end="1523">Real-time validation</strong> when user scans a food item not already in local DB</p>
</li>
</ul>
<p data-start="1577" data-end="1634"><strong data-start="1577" data-end="1595">Documentation:</strong><br data-start="1595" data-end="1598">
<a data-start="1598" data-end="1634" rel="noopener" target="_new" class="decorated-link" href="https://world.openfoodfacts.org/data">https://world.openfoodfacts.org/data<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p>
<p data-start="1636" data-end="1659">Typical endpoints used:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Purpose | Endpoint Example
-- | --
Product lookup by barcode | /api/v0/product/{barcode}.json
Product search | /cgi/search.pl?...&json=1

</div></div>HealthBud’s data model is built around blending <strong data-start="5963" data-end="5994">trusted open nutrition data</strong> with <strong data-start="6000" data-end="6031">custom, user-driven records</strong> in a consistent and scalable way.<!--EndFragment-->
</body>
</html>HealthBud Data Sources

HealthBud relies on a combination of public open-data nutrition sources and custom application data stored in Supabase.
This page documents each major data source, how it is consumed by the application, how it is processed, and the licenses governing its use.

1. Overview

HealthBud sources authoritative nutrition and product metadata from:

OpenFoodFacts (OFF)

Used via the RESTful Search API for real-time barcode and ingredient queries.

Also used via the bulk dataset for internal population of HealthBud’s normalized food tables in Supabase.

Supabase (PostgreSQL)

Stores all normalized food item records imported from OFF.

Stores all user-created food entries, meal logs, serving sizes, preferences, and app-generated analytics.

OFF data is transformed, cleaned, deduplicated, and ingested into custom schema tables.

2. OpenFoodFacts Data Source
2.1 OFF Search + Product REST API

HealthBud integrates the OpenFoodFacts REST interface for:

Barcode scanning (via UPC/EAN)

Product search by name or brand

Incremental data enrichment and prefill in “Add Food” workflows

Real-time validation when user scans a food item not already in local DB

Documentation:
https://world.openfoodfacts.org/data

Typical endpoints used:

Purpose	Endpoint Example
Product lookup by barcode	/api/v0/product/{barcode}.json
Product search	/cgi/search.pl?...&json=1

The REST API allows rapid prefill of product name, nutrient values, serving sizes, and other metadata before adding them to HealthBud.

2.2 Bulk OFF Dataset Import

HealthBud also imports the large, periodically updated dataset:

Dataset:
https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv.gz

Because the uncompressed dataset is ~1.1 GB, HealthBud uses a custom Python ingestion pipeline to extract relevant fields, apply validation and cleaning (e.g., numeric conversion, completeness filtering), deduplicate product entries, and reduce the dataset to a size compatible with the Supabase free tier.

Key processing steps include:

Filtering out invalid or incomplete records

Dropping products missing names or with low completeness scores

Normalizing serving sizes (defaulting to 100g when absent)

Deduplication based on name + brand (case-insensitive)

Converting all nutrient fields to numeric form

Excluding products where all nutrient values are zero

Removing quotes and formatting inconsistencies

Chunked TSV/CSV parsing to efficiently handle large files

The final curated dataset is then uploaded to HealthBud’s Supabase foods table.

3. Supabase Data Storage

Supabase serves as the system-of-record for all data within HealthBud.
This includes:

3.1 Imported OFF Data

Stored in custom normalized tables such as:

foods – Master nutrition/products table

nutrient_values – Macronutrients and micronutrients

brand_index – Optional brand lookups

Additional tables depending on your schema

Once imported, OFF-derived records are treated as local curated data, enabling:

Fast search across millions of items

Stable subsets of OFF data

Efficient lookup during UPC scanning

Predictable nutrient formats for client-side calculations

3.2 All User-Generated Data

Supabase also stores:

User-created custom foods

Meal logs (e.g., user_food_items)

Daily summaries

Analytics results

User preferences, settings, profile data

Any additional features implemented in SSW 695

No user data is stored at OpenFoodFacts or sent outside HealthBud’s controlled infrastructure.

4. Licensing

HealthBud’s use of OpenFoodFacts is governed by these open licenses:

4.1 Open Database License (ODbL 1.0)

OFF content (product data) is released under the ODbL 1.0 license.
License: https://opendatacommons.org/licenses/odbl/1.0/

This requires:

Attribution to OpenFoodFacts

Keeping derivative databases open under similar terms

Continuing to share improvements or corrections

Non-restriction on downstream sharing of the improved database

HealthBud complies by:

Citing OFF as the original data source

Maintaining a non-proprietary derived dataset for academic use

Not restricting users from exporting their own aggregated results

Clearly distinguishing OFF data from user-generated content

4.2 Database Contents License (DbCL 1.0)

Parts of the OFF database contents are also covered by the DbCL license.
License: https://opendatacommons.org/licenses/dbcl/1-0/

This license further clarifies obligations regarding individual facts within the dataset.

5. Attribution

OpenFoodFacts contributors and the Open Food Facts project:
Data source © OpenFoodFacts, used under the Open Database License (ODbL) 1.0
https://world.openfoodfacts.org/

HealthBud incorporates modified subsets of this dataset according to ODbL share-alike requirements.

6. Summary
Source	Purpose	Method	Stored In
OpenFoodFacts REST API	Live barcode/product lookups	HTTPS GET	Used at runtime only
OpenFoodFacts bulk dataset	Populate & refresh nutrition database	Offline CSV ingestion pipeline	Supabase foods + custom tables
Supabase	All application and user data	Normalized relational schema	PostgreSQL in Supabase
HealthBud’s data model is built around blending trusted open nutrition data with custom, user-driven records in a consistent and scalable way.