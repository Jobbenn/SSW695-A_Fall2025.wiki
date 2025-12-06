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
<a data-start="1598" data-end="1634" rel="noopener" target="_new" class="decorated-link" href="https://world.openfoodfacts.org/data">https://world.openfoodfacts.org/data<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p><p data-start="1636" data-end="1659">Typical endpoints used:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Purpose | Endpoint Example
-- | --
Product lookup by barcode | /api/v0/product/{barcode}.json
Product search | /cgi/search.pl?...&json=1

</div></div><p data-start="1837" data-end="1971">The REST API allows rapid prefill of product name, nutrient values, serving sizes, and other metadata before adding them to HealthBud.</p>
<hr data-start="1973" data-end="1976">
<h3 data-start="1978" data-end="2013"><strong data-start="1982" data-end="2013">2.2 Bulk OFF Dataset Import</strong></h3>
<p data-start="2015" data-end="2078">HealthBud also imports the large, periodically updated dataset:</p>
<p data-start="2080" data-end="2169"><strong data-start="2080" data-end="2092">Dataset:</strong><br data-start="2092" data-end="2095">
<a data-start="2095" data-end="2169" rel="noopener" target="_new" class="decorated-link" href="https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv.gz">https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv.gz<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p><p data-start="2171" data-end="2481">Because the uncompressed dataset is <strong data-start="2207" data-end="2218">~1.1 GB</strong>, HealthBud uses a custom Python ingestion pipeline to extract relevant fields, apply validation and cleaning (e.g., numeric conversion, completeness filtering), deduplicate product entries, and reduce the dataset to a size compatible with the Supabase free tier.</p>
<p data-start="2483" data-end="2512">Key processing steps include:</p>
<ul data-start="2514" data-end="3007">
<li data-start="2514" data-end="2565">
<p data-start="2516" data-end="2565"><strong data-start="2516" data-end="2563">Filtering out invalid or incomplete records</strong></p>
</li>
<li data-start="2566" data-end="2637">
<p data-start="2568" data-end="2637"><strong data-start="2568" data-end="2635">Dropping products missing names or with low completeness scores</strong></p>
</li>
<li data-start="2638" data-end="2706">
<p data-start="2640" data-end="2706"><strong data-start="2640" data-end="2669">Normalizing serving sizes</strong> (defaulting to <em data-start="2685" data-end="2691">100g</em> when absent)</p>
</li>
<li data-start="2707" data-end="2771">
<p data-start="2709" data-end="2771"><strong data-start="2709" data-end="2726">Deduplication</strong> based on <em data-start="2736" data-end="2750">name + brand</em> (case-insensitive)</p>
</li>
<li data-start="2772" data-end="2826">
<p data-start="2774" data-end="2826"><strong data-start="2774" data-end="2824">Converting all nutrient fields to numeric form</strong></p>
</li>
<li data-start="2827" data-end="2888">
<p data-start="2829" data-end="2888"><strong data-start="2829" data-end="2886">Excluding products where all nutrient values are zero</strong></p>
</li>
<li data-start="2889" data-end="2943">
<p data-start="2891" data-end="2943"><strong data-start="2891" data-end="2941">Removing quotes and formatting inconsistencies</strong></p>
</li>
<li data-start="2944" data-end="3007">
<p data-start="2946" data-end="3007"><strong data-start="2946" data-end="2973">Chunked TSV/CSV parsing</strong> to efficiently handle large files</p>
</li>
</ul>
<p data-start="3009" data-end="3090">The final curated dataset is then uploaded to HealthBud’s Supabase <code data-start="3076" data-end="3083">foods</code> table.</p>
<hr data-start="3092" data-end="3095">
<h2 data-start="3097" data-end="3128"><strong data-start="3100" data-end="3128">3. Supabase Data Storage</strong></h2>
<p data-start="3130" data-end="3217">Supabase serves as the system-of-record for all data within HealthBud.<br data-start="3200" data-end="3203">
This includes:</p>
<h3 data-start="3219" data-end="3248"><strong data-start="3223" data-end="3248">3.1 Imported OFF Data</strong></h3>
<p data-start="3250" data-end="3293">Stored in custom normalized tables such as:</p>
<ul data-start="3295" data-end="3486">
<li data-start="3295" data-end="3340">
<p data-start="3297" data-end="3340"><code data-start="3297" data-end="3304">foods</code> – Master nutrition/products table</p>
</li>
<li data-start="3341" data-end="3398">
<p data-start="3343" data-end="3398"><code data-start="3343" data-end="3360">nutrient_values</code> – Macronutrients and micronutrients</p>
</li>
<li data-start="3399" data-end="3441">
<p data-start="3401" data-end="3441"><code data-start="3401" data-end="3414">brand_index</code> – Optional brand lookups</p>
</li>
<li data-start="3442" data-end="3486">
<p data-start="3444" data-end="3486">Additional tables depending on your schema</p>
</li>
</ul>
<p data-start="3488" data-end="3571">Once imported, OFF-derived records are treated as <strong data-start="3538" data-end="3560">local curated data</strong>, enabling:</p>
<ul data-start="3573" data-end="3745">
<li data-start="3573" data-end="3613">
<p data-start="3575" data-end="3613">Fast search across millions of items</p>
</li>
<li data-start="3614" data-end="3644">
<p data-start="3616" data-end="3644">Stable subsets of OFF data</p>
</li>
<li data-start="3645" data-end="3685">
<p data-start="3647" data-end="3685">Efficient lookup during UPC scanning</p>
</li>
<li data-start="3686" data-end="3745">
<p data-start="3688" data-end="3745">Predictable nutrient formats for client-side calculations</p>
</li>
</ul>
<h3 data-start="3747" data-end="3782"><strong data-start="3751" data-end="3782">3.2 All User-Generated Data</strong></h3>
<p data-start="3784" data-end="3805">Supabase also stores:</p>
<ul data-start="3807" data-end="4012">
<li data-start="3807" data-end="3836">
<p data-start="3809" data-end="3836">User-created custom foods</p>
</li>
<li data-start="3837" data-end="3876">
<p data-start="3839" data-end="3876">Meal logs (e.g., <code data-start="3856" data-end="3873">user_food_items</code>)</p>
</li>
<li data-start="3877" data-end="3896">
<p data-start="3879" data-end="3896">Daily summaries</p>
</li>
<li data-start="3897" data-end="3918">
<p data-start="3899" data-end="3918">Analytics results</p>
</li>
<li data-start="3919" data-end="3963">
<p data-start="3921" data-end="3963">User preferences, settings, profile data</p>
</li>
<li data-start="3964" data-end="4012">
<p data-start="3966" data-end="4012">Any additional features implemented in SSW 695</p>
</li>
</ul>
<p data-start="4014" data-end="4108">No user data is stored at OpenFoodFacts or sent outside HealthBud’s controlled infrastructure.</p>
<hr data-start="4110" data-end="4113">
<h2 data-start="4115" data-end="4134"><strong data-start="4118" data-end="4134">4. Licensing</strong></h2>
<p data-start="4136" data-end="4204">HealthBud’s use of OpenFoodFacts is governed by these open licenses:</p>
<h3 data-start="4206" data-end="4252"><strong data-start="4210" data-end="4250">4.1 Open Database License (ODbL 1.0)</strong></h3>
<p data-start="4253" data-end="4381">OFF content (product data) is released under the <strong data-start="4302" data-end="4314">ODbL 1.0</strong> license.<br data-start="4323" data-end="4326">
License: <a data-start="4335" data-end="4381" rel="noopener" target="_new" class="decorated-link" href="https://opendatacommons.org/licenses/odbl/1.0/">https://opendatacommons.org/licenses/odbl/1.0/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p><p data-start="4383" data-end="4397">This requires:</p>
<ul data-start="4399" data-end="4606">
<li data-start="4399" data-end="4431">
<p data-start="4401" data-end="4431">Attribution to OpenFoodFacts</p>
</li>
<li data-start="4432" data-end="4489">
<p data-start="4434" data-end="4489">Keeping derivative databases open under similar terms</p>
</li>
<li data-start="4490" data-end="4541">
<p data-start="4492" data-end="4541">Continuing to share improvements or corrections</p>
</li>
<li data-start="4542" data-end="4606">
<p data-start="4544" data-end="4606">Non-restriction on downstream sharing of the improved database</p>
</li>
</ul>
<p data-start="4608" data-end="4630">HealthBud complies by:</p>
<ul data-start="4632" data-end="4873">
<li data-start="4632" data-end="4674">
<p data-start="4634" data-end="4674">Citing OFF as the original data source</p>
</li>
<li data-start="4675" data-end="4741">
<p data-start="4677" data-end="4741">Maintaining a non-proprietary derived dataset for academic use</p>
</li>
<li data-start="4742" data-end="4811">
<p data-start="4744" data-end="4811">Not restricting users from exporting their own aggregated results</p>
</li>
<li data-start="4812" data-end="4873">
<p data-start="4814" data-end="4873">Clearly distinguishing OFF data from user-generated content</p>
</li>
</ul>
<hr data-start="4875" data-end="4878">
<h3 data-start="4880" data-end="4930"><strong data-start="4884" data-end="4928">4.2 Database Contents License (DbCL 1.0)</strong></h3>
<p data-start="4931" data-end="5061">Parts of the OFF database contents are also covered by the DbCL license.<br data-start="5003" data-end="5006">
License: <a data-start="5015" data-end="5061" rel="noopener" target="_new" class="decorated-link" href="https://opendatacommons.org/licenses/dbcl/1-0/">https://opendatacommons.org/licenses/dbcl/1-0/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p><p data-start="5063" data-end="5152">This license further clarifies obligations regarding individual facts within the dataset.</p>
<hr data-start="5154" data-end="5157">
<h2 data-start="5159" data-end="5180"><strong data-start="5162" data-end="5180">5. Attribution</strong></h2>
<p data-start="5182" data-end="5358"><strong data-start="5182" data-end="5245">OpenFoodFacts contributors and the Open Food Facts project:</strong><br data-start="5245" data-end="5248">
Data source © OpenFoodFacts, used under the Open Database License (ODbL) 1.0<br data-start="5324" data-end="5327">
<a data-start="5327" data-end="5358" rel="noopener" target="_new" class="decorated-link" href="https://world.openfoodfacts.org">https://world.openfoodfacts.org<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"></svg></span></a></p>HealthBud incorporates modified subsets of this dataset according to ODbL share-alike requirements.<!--EndFragment-->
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