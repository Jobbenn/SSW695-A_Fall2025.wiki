# Data Model

This page describes the **data flow** and **database schema** for the HealthBud mobile application.

HealthBud uses:

- External nutrition data from **OpenFoodFacts (OFF)**
- Curated, processed OFF data stored in **Supabase**
- **All user-generated data** stored exclusively in Supabase


------------------------------------------------------------
# 1. Data Flow Diagram
------------------------------------------------------------

                    DATA FLOW OVERVIEW

               (Offline Bulk Import Path)
----------------------------------------------------------------
OpenFoodFacts Bulk CSV
(en.openfoodfacts.org.products.csv.gz)
        |
        v
Python Ingestion Scripts
- filter invalid rows
- dedupe by name+brand
- fix serving size
- convert nutrients to numeric
- drop all-zero rows
        |
        v
Supabase (PostgreSQL)
foods table (curated OFF data)
----------------------------------------------------------------


                 (Runtime App Interaction)
----------------------------------------------------------------
HealthBud Mobile App
- barcode scanning
- food search
- meal logging
- history & analytics
        |
        v
Supabase (PostgreSQL)
foods, user_food_items, profiles, goals, etc.

(Optional fallback when local data missing)
        |
        v
OpenFoodFacts REST API
/api/v0/product/{barcode}.json
/cgi/search.pl?json=1
----------------------------------------------------------------


------------------------------------------------------------
# 2. Supabase Schema (ER Diagram)
------------------------------------------------------------

                  SUPABASE SCHEMA (OVERVIEW)

auth.users
-----------
id (uuid, PK)
email, metadata, etc.


profiles  (optional)
-----------
id (uuid, PK, FK -> auth.users.id)
display_name
avatar_url
...
Relationship:
auth.users 1 --- 0/1 profiles


foods
-----------
id (PK)
product_name
brand
barcode
serving_size
nutrient columns...
(derived from OpenFoodFacts bulk import)


user_food_items
-----------
id (PK)
user_id (FK -> auth.users.id)
food_id (FK -> foods.id)
consumed_at
meal_type
servings
notes
Relationship:
auth.users 1 --- * user_food_items
foods      1 --- * user_food_items


(goals or daily_targets)  (optional)
-----------
id (PK)
user_id (FK -> auth.users.id)
goal_type
target_value
unit
active
Relationship:
auth.users 1 --- * goals


------------------------------------------------------------
# 3. Table Descriptions
------------------------------------------------------------

## foods
Curated OFF data after CSV ingestion and cleaning.

Fields include:
- id
- product_name
- brand
- barcode
- serving_size (raw)
- serving_size_grams (normalized)
- Macronutrients: calories, total_carbs, sugar, fiber, protein, fats, etc.
- Micronutrients: vitamins and minerals
- created_at timestamp

This table is populated by the offline Python processing pipeline.


## user_food_items
Represents a logged eating event.

Fields:
- id
- user_id (FK)
- food_id (FK)
- consumed_at (date or timestamp)
- meal_type ("breakfast", "lunch", etc.)
- servings (numeric)
- notes
- created_at timestamp

Nutrient totals are calculated by:
(servings) × (nutrient values of the referenced food)


## profiles (optional)
Holds additional metadata beyond auth.users.

Fields:
- id (PK → auth.users)
- display_name
- avatar_url
- optional stats (height, weight, birthdate)


## goals / daily_targets (optional)
User-specific nutritional targets (used for charts and progress indicators).

Fields:
- id
- user_id (FK)
- goal_type
- target_value
- unit
- active


------------------------------------------------------------
# 4. Summary
------------------------------------------------------------

- **OpenFoodFacts Bulk CSV → Python ETL → Supabase (foods)**  
  This creates the local nutrition database.

- **Mobile App ↔ Supabase**  
  Core source for all food data and user logs.

- **OpenFoodFacts REST API (fallback)**  
  Used for live lookup when a scanned food isn't found locally.

- **User data never leaves Supabase**.


------------------------------------------------------------
# End of Page
------------------------------------------------------------
