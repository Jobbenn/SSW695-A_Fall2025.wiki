HealthBud Data Sources

HealthBud uses a combination of public open nutrition data and custom Supabase tables.
This page documents the origins of that data, how it is processed, and the licenses that apply.

1. Overview

HealthBud collects data from two primary sources:

OpenFoodFacts (OFF)

Accessed through the REST Search API.

Also imported in bulk from their large dataset for offline processing.

Supabase (PostgreSQL)

Stores the curated OpenFoodFacts dataset.

Stores all user-generated meal logs, custom foods, preferences, and analytics.

All data used by the mobile app ultimately lives inside Supabase.

2. OpenFoodFacts Data
2.1 REST Search API

HealthBud calls the OpenFoodFacts REST API for:

Real-time barcode scanning (UPC/EAN)

Product name/brand search

Prefilling fields when creating a new food item

Getting nutrient data not yet stored locally

Documentation:
https://world.openfoodfacts.org/data

Common REST endpoints include:

https://world.openfoodfacts.org/api/v0/product/{barcode}.json

https://world.openfoodfacts.org/cgi/search.pl?search_terms=...&json=1

These API calls allow HealthBud to supplement its local dataset and enrich user entries.

2.2 Bulk Dataset Import

HealthBud also uses the large OpenFoodFacts product archive:

Dataset link:
https://static.openfoodfacts.org/data/en.openfoodfacts.org.products.csv.gz

This dataset is approximately 1.1 GB uncompressed. Because of its size, we process it offline using a custom Python pipeline. The goal is to create a reduced, normalized subset suitable for Supabase’s free-tier storage.

Processing steps include:

Removing products with missing or empty names

Deduplicating entries based on name + brand (case-insensitive)

Applying a completeness filter to skip low-quality records

Defaulting missing serving sizes to "100g"

Converting nutrient fields to numeric form

Removing entries with all nutrients equal to zero

Cleaning quotes and malformed rows

Reading the dataset in large CSV chunks for memory efficiency

After processing, the cleaned dataset is imported into HealthBud’s foods table in Supabase.

3. Supabase Storage

Supabase is the system-of-record for all HealthBud data.

3.1 Imported OFF Data (Curated)

The processed subset of OpenFoodFacts is stored in custom schema tables such as:

foods

nutrient_values

brand_index

(Exact table names depend on your project schema.)

This allows:

Fast, indexed search

Consistent nutrient units and formats

Local lookup during barcode scanning

Reliable calculations for servings and daily totals

Once imported, these records become part of HealthBud’s normalized local database.

3.2 User-Generated HealthBud Data

Stored exclusively in Supabase:

Custom foods created by users

Meal logs (user_food_items)

Day-by-day nutrient totals

User profile metadata

App configuration and preferences

No user data is sent to OpenFoodFacts.

4. Licensing

HealthBud uses OpenFoodFacts data under the terms of the following licenses:

4.1 Open Database License (ODbL 1.0)

License:
https://opendatacommons.org/licenses/odbl/1.0/

This license requires:

Attribution to OpenFoodFacts

Share-alike for derivative databases

Transparent indication of modifications

HealthBud complies with these terms by maintaining attribution and using the dataset for academic/noncommercial use.

4.2 Database Contents License (DbCL 1.0)

License:
https://opendatacommons.org/licenses/dbcl/1-0/

This clarifies rights over individual data records contained in the OFF dataset.

5. Attribution

OpenFoodFacts contributors and the Open Food Facts project
Data © OpenFoodFacts – used under the Open Database License (ODbL) 1.0
https://world.openfoodfacts.org/

HealthBud uses a modified, curated subset of the OFF dataset according to ODbL share-alike requirements.

6. Summary

Data Sources:

OpenFoodFacts REST API (runtime lookups)

OpenFoodFacts bulk CSV dataset (offline ingestion)

All final data stored in Supabase

Why this approach?

OFF provides a large, high-quality, open dataset

Supabase provides fast, reliable, structured storage

Combining both creates an efficient, user-friendly nutrition tracking workflow