Data Model

This page describes the data flow and database schema for the HealthBud mobile application.

HealthBud combines:

External nutrition data from OpenFoodFacts (OFF)

Curated, imported OFF data stored in Supabase

User-generated data (meals, foods, preferences) stored only in Supabase

1. High-Level Data Flow

The HealthBud data flow has two main paths:

Offline ingestion pipeline (bulk OpenFoodFacts → Supabase)

Runtime interaction (mobile app ↔ Supabase, with optional live OFF API calls)

                          (Offline Ingestion)
   ┌───────────────────────────────────────────┐
   │           OpenFoodFacts Bulk CSV         │
   │   en.openfoodfacts.org.products.csv.gz   │
   └───────────────────────────────────────────┘
                          │
                          ▼
   ┌───────────────────────────────────────────┐
   │   Python Ingestion & Cleaning Scripts    │
   │   - Filter invalid/incomplete rows       │
   │   - Deduplicate by name + brand          │
   │   - Normalize serving sizes (default 100g)│
   │   - Convert nutrients to numeric         │
   │   - Drop all-zero nutrient rows          │
   └───────────────────────────────────────────┘
                          │
                          ▼
   ┌───────────────────────────────────────────┐
   │           Supabase (PostgreSQL)          │
   │           foods (curated OFF data)       │
   └───────────────────────────────────────────┘


                    (Runtime / Mobile App)
   ┌───────────────────────────────────────────┐
   │             OpenFoodFacts REST API       │
   │   - /api/v0/product/{barcode}.json       │
   │   - /cgi/search.pl?…&json=1              │
   └───────────────────────────────────────────┘
                          ▲
                          │ (optional: when local data missing)
                          │
   ┌───────────────────────────────────────────┐
   │          HealthBud Mobile App            │
   │   - Barcode scanning (UPC/EAN)           │
   │   - Food search & selection              │
   │   - Meal logging                         │
   │   - History & analytics                  │
   └───────────────────────────────────────────┘
                          │
                          ▼
   ┌───────────────────────────────────────────┐
   │           Supabase (PostgreSQL)          │
   │   - foods (normalized product data)      │
   │   - user_food_items (meal logs)          │
   │   - other app tables (goals, profiles)   │
   └───────────────────────────────────────────┘



Key ideas:

HealthBud never writes user data back to OpenFoodFacts.

OFF provides seed data (via CSV) and live lookups (via REST).

All user-facing, persistent state lives in Supabase.

2. Supabase Schema Overview

Below is an overview of the core tables and how they relate.
(The exact column names may vary slightly depending on your implementation; this page describes the conceptual model.)

2.1 Core Tables
foods

Curated nutrition/product data derived from the OpenFoodFacts bulk CSV.

Typical fields:

id (PK, integer)

off_product_id (text, nullable) – OFF internal product ID, if available

barcode (text, nullable) – UPC/EAN from OFF

product_name (text)

brand (text, nullable)

serving_size (text) – e.g., "100g", "30g", "1 bar"

serving_size_grams (numeric, nullable) – normalized grams, when available

Macronutrients (per serving or per 100g, depending on your convention):

calories

total_carbs

fiber

sugar

added_sugar

total_fats

omega_3

omega_6

saturated_fats

trans_fats

protein

Micronutrients (subset, extend as needed):

vitamin_a

vitamin_b6

vitamin_b12

vitamin_c

vitamin_d

vitamin_e

vitamin_k

thiamin

riboflavin

niacin

folate

pantothenic_acid

biotin

choline

calcium

chromium

copper

fluoride

iodine

iron

magnesium

manganese

molybdenum

phosphorus

selenium

zinc

potassium

sodium

chloride

Other:

created_at (timestamp with time zone, default now())

Note: In your ingestion scripts, these nutrient columns are converted to numeric and rows with all-zero nutrient values are dropped.

user_food_items

Represents a single instance of a user consuming a food (i.e., a logged entry in a meal).

Typical fields:

id (PK, integer)

user_id (uuid) – FK → auth.users.id (Supabase built-in auth)

food_id (integer) – FK → foods.id

consumed_at (date or timestamp) – the day/time the food was eaten

meal_type (text) – e.g., "breakfast", "lunch", "dinner", "snack"

servings (numeric) – how many servings consumed

notes (text, nullable) – optional user notes

created_at (timestamp with time zone, default now())

At query time, nutrient totals are calculated as:

per entry: servings × food.nutrient_value

per day: sum of all entries for that user_id and date

per meal: sum of entries grouped by meal_type

profiles (optional but common)

If you created a separate profile table for user metadata beyond auth.users:

id (uuid, PK) – FK → auth.users.id

display_name (text)

avatar_url (text)

height_cm, weight_kg, birthdate, etc.

created_at (timestamp)

goals or daily_targets (optional, if implemented)

Holds per-user targets for calories/macros/micros:

id (PK)

user_id (uuid) – FK → auth.users.id

goal_type (text) – e.g., "calories", "protein", "fiber"

target_value (numeric)

unit (text) – e.g., "kcal", "g", "mg"

active (boolean)

created_at (timestamp)

These goals are used when rendering progress bars and daily summaries in the app.

2.2 Views / Functions

HealthBud can use views and SQL functions to simplify app queries, for example:

get_user_daily_n (example function / view)

A function or view that returns daily nutrient summaries for a user over a time range.

Parameter examples:

user_id (uuid)

start_date (date)

end_date (date)

Returned fields might include:

day (date)

calories_total

protein_total

carbs_total

fats_total

Key micronutrients of interest

This is what the History screen uses to plot trends (7 days, 30 days, 365 days, etc).

3. Relationships (ER Diagram)

Conceptually, the main relationships look like this:

          ┌───────────────────────┐
          │      auth.users       │   (Supabase Auth)
          │  id (uuid, PK)        │
          └─────────┬─────────────┘
                    │ 1
                    │
                    │ *
          ┌─────────▼─────────────┐
          │    user_food_items    │
          │  id (PK)              │
          │  user_id  (FK)        │───┐
          │  food_id  (FK)        │   │
          │  consumed_at          │   │
          │  meal_type            │   │
          │  servings             │   │
          └─────────┬─────────────┘   │
                    │ *               │
                    │                 │
                    │ 1               │
          ┌─────────▼─────────────┐   │
          │        foods          │   │
          │  id (PK)              │   │
          │  product_name         │   │
          │  brand                │   │
          │  nutrients…           │   │
          └───────────────────────┘   │
                                      │
         (optional extra relationship)│
                                      │
          ┌───────────────────────┐   │
          │       profiles        │◄──┘
          │  id (uuid, PK = user) │
          │  display_name         │
          │  avatar_url           │
          └───────────────────────┘


Summary:

Each user can have many user_food_items.

Each user_food_item references exactly one food.

foods is populated mostly from the curated subset of OpenFoodFacts plus any custom foods you allow users to create.

4. How This Connects to the Data Sources

This Data Model page pairs with the Data Sources wiki page:

Data Sources explains where data comes from (OpenFoodFacts, ingestion scripts, Supabase).

Data Model (this page) explains how that data is structured once inside Supabase and how the application uses it.