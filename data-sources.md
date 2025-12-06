HealthBud Data Sources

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