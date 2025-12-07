# Data Model

This page describes the core data model for the **HealthBud** mobile application, including:

- How data flows between the mobile app, OpenFoodFacts, and Supabase
- The logical schema of the Supabase Postgres database
- Notes on access control and row-level security (RLS)

---

## 1. High-Level Data Flow

HealthBud’s data model is built around three main components:

- **HealthBud Mobile App (Expo / React Native)** – the client used by end users
- **Supabase (Postgres + Auth + Edge Functions)** – primary backend and persistent storage
- **OpenFoodFacts (OFF)** – external nutrition database used both via REST API and bulk imports

### 1.1 Data Flow Overview

```mermaid
flowchart LR
    subgraph External
        OFF_API["OpenFoodFacts REST API"]
        OFF_BULK["OpenFoodFacts CSV Export (~1.1 GB archive)"]
    end

    subgraph Backend["Supabase Backend"]
        SB_Auth["Supabase Auth.users"]
        SB_DB["Supabase Postgres DB"]
        SB_RLS["Row-Level Security Policies"]
    end

    subgraph Client["HealthBud Mobile App"]
        HB_UI["HealthBud UI (Expo / React Native)"]
        HB_API["Supabase JS Client / HTTP Calls"]
    end

    OFF_API -->|"On-demand search by barcode or text"| HB_UI
    HB_UI -->|"Product selection / prefill"| HB_API
    HB_API -->|"CRUD operations (JSON over HTTP)"| SB_DB

    OFF_BULK -->|"Offline ingestion via Python scripts"| SB_DB

    HB_UI -->|"Login / signup"| SB_Auth
    SB_Auth -->|"JWT / session"| HB_API
    SB_Auth --> SB_RLS
    SB_RLS --> SB_DB
```

### Key points:

#### On-demand lookups:
The app calls the OpenFoodFacts REST API (through helper functions) to search for products by:

- Barcode / UPC

- Text search (name / brand)

#### Bulk import:
A curated subset of the OpenFoodFacts CSV export is processed offline with Python/pandas scripts and imported into a foods table in Supabase.

- Invalid or incomplete products are filtered out.

- Serving sizes and numeric nutrient fields are normalized.

- Duplicates are de-duplicated by product name + brand.

#### Primary source of truth:
Once imported, Supabase is the main source of truth for:

- Foods and their nutrients

- User-created foods

- Logged food items (meals)

- Goals and aggregated statistics

---

## 2. Supabase Schema Overview

HealthBud uses Supabase Postgres with row-level security (RLS) to enforce per-user data isolation. The major tables are:

- auth.users (managed by Supabase)

- profiles – application-specific user profile data

- foods – master table of food items and nutrition facts

- user_food_items – individual food entries logged by users

- meals (optional / logical grouping) – grouping of items into meals (e.g., breakfast, lunch) (Not yet implemented!)

- goals (or similar) – per-user nutrition/target goals

### 2.1 Entity–Relationship Diagram (Logical)

```mermaid
erDiagram
    AUTH_USERS {
        uuid id
        text email
        timestamptz created_at
    }

    PROFILES {
        uuid user_id
        text display_name
        text avatar_url
        timestamptz created_at
    }

    FOODS {
        bigint id
        text name
        text brand
        text serving_size
        numeric calories
        numeric total_carbs
        numeric fiber
        numeric sugar
        numeric added_sugar
        numeric total_fats
        numeric omega_3
        numeric omega_6
        numeric saturated_fats
        numeric trans_fats
        numeric protein
        numeric vitamin_a
        numeric vitamin_b6
        numeric vitamin_b12
        numeric vitamin_c
        numeric vitamin_d
        numeric vitamin_e
        numeric vitamin_k
        numeric thiamin
        numeric riboflavin
        numeric niacin
        numeric folate
        numeric pantothenic_acid
        numeric biotin
        numeric choline
        numeric calcium
        numeric chromium
        numeric copper
        numeric fluoride
        numeric iodine
        numeric iron
        numeric magnesium
        numeric manganese
        numeric molybdenum
        numeric phosphorus
        numeric selenium
        numeric zinc
        numeric potassium
        numeric sodium
        numeric chloride
        boolean is_off_import
        text off_barcode
        numeric completeness_score
        timestamptz created_at
    }

    MEALS {
        bigint id
        uuid user_id
        date date
        text meal_type
        timestamptz created_at
    }

    USER_FOOD_ITEMS {
        bigint id
        uuid user_id
        bigint food_id
        bigint meal_id
        date date
        numeric servings
        text notes
        timestamptz created_at
        timestamptz updated_at
    }

    GOALS {
        bigint id
        uuid user_id
        numeric target_calories
        numeric target_protein
        numeric target_carbs
        numeric target_fats
        jsonb micronutrient_targets
        timestamptz effective_from
        timestamptz effective_to
    }

    AUTH_USERS ||--|| PROFILES : "has one"
    AUTH_USERS ||--o{ MEALS : "owns"
    AUTH_USERS ||--o{ USER_FOOD_ITEMS : "owns"
    AUTH_USERS ||--o{ GOALS : "owns"

    FOODS ||--o{ USER_FOOD_ITEMS : "referenced by"
    MEALS ||--o{ USER_FOOD_ITEMS : "contains"
```
---
# 3. Table Details
## 3.1 auth.users (Supabase Auth)

- Managed by Supabase, not directly modified by the app.

- Contains:

	- id (UUID) – primary key used across the schema

	- email, created_at, and other auth metadata

- Linked to our profiles.user_id.

## 3.2 profiles

Stores app-specific user info that extends auth.users.

### Example columns:

- user_id (UUID, PK, FK → auth.users.id)

- display_name (TEXT)

- avatar_url (TEXT)

- created_at (TIMESTAMPTZ DEFAULT now())

### Usage:

- Populated when a user signs up / first logs in.

- Referenced when displaying user avatars and names inside the app.

## 3.3 foods

Central reference table for food items and nutrients. Contains both:

- Imported OFF items (via CSV processing)

- Custom user-created foods (if you support that path)

### Key columns (example):

- Identity & metadata:

	- id (BIGINT, PK)

	- name (TEXT, NOT NULL)

	- brand (TEXT)

	- serving_size (TEXT, normalized; defaults to "100g" when missing during import)

	- is_off_import (BOOLEAN; TRUE for OFF-derived)

	- off_barcode (TEXT; nullable)

	- completeness_score (NUMERIC; used to filter low-quality OFF entries)

	- created_at (TIMESTAMPTZ DEFAULT now())

- Macronutrients (NUMERIC):

	- calories, total_carbs, fiber, sugar, added_sugar

	- total_fats, omega_3, omega_6, saturated_fats, trans_fats

	protein

- Micronutrients (NUMERIC):

	- vitamin_a, vitamin_b6, vitamin_b12, vitamin_c, vitamin_d, vitamin_e, vitamin_k

	- thiamin, riboflavin, niacin, folate, pantothenic_acid, biotin, choline

	- calcium, chromium, copper, fluoride, iodine, iron

	- magnesium, manganese, molybdenum, phosphorus, selenium, zinc

	- potassium, sodium, chloride

### Import pipeline notes:

- Rows with:

	- Empty or null name

	- Duplicate (name, brand) pairs

	- All-zero nutrients

	- Low completeness_score
	  are filtered out before import.

- Missing serving size is standardized as "100g".

## 3.4 meals (Logical Grouping) (NOT YET IMPLEMENTED)

Groups user food entries by date and meal type (optional, depending on your final schema).

### Example columns:

- id (BIGINT, PK)

- user_id (UUID, FK → auth.users.id)

- date (DATE)

- meal_type (TEXT, e.g., "breakfast", "lunch", "dinner", "snack")

- created_at (TIMESTAMPTZ DEFAULT now())

### Usage:

- Allows the UI to easily query “all items for this meal on this date”.

- user_food_items.meal_id references this table.

---
## 3.5 user_food_items

Records each instance of a user logging a food item for a specific date (and optionally meal).

### Key columns:

- id (BIGINT, PK)

- user_id (UUID, FK → auth.users.id)

- food_id (BIGINT, FK → foods.id)

- meal_id (BIGINT, FK → meals.id, nullable if not using meals)

- date (DATE) – the date the food was consumed

- servings (NUMERIC) – number of servings consumed

- notes (TEXT, optional)

- created_at (TIMESTAMPTZ DEFAULT now())

- updated_at (TIMESTAMPTZ DEFAULT now())

### Behavior:

- When a user selects a food from OFF search or from local foods, a user_food_items row is created.

- Nutrient totals for a given day are computed by:

	- Joining user_food_items → foods

	- Scaling each nutrient column by servings

	- Aggregating per user + date
	
---

## 3.6 goals (Targets / Daily Limits)

Stores per-user nutrition targets and limits.

### Example columns:

- id (BIGINT, PK)

- user_id (UUID, FK → auth.users.id)

- target_calories (NUMERIC)

- target_protein, target_carbs, target_fats (NUMERIC)

- micronutrient_targets (JSONB) – structured info for specific micronutrients

- effective_from (TIMESTAMPTZ)

- effective_to (TIMESTAMPTZ, nullable for “current” goals)

### Usage:

- UI can fetch the current active goal based on effective_from / effective_to.

- Aggregated daily nutrients (from user_food_items + foods) are compared with these targets.

---

# 4. Row-Level Security (RLS) and Policies

Row-level security ensures that each authenticated user can only see and modify their own rows.

## 4.1 Example RLS Policies for user_food_items

### Policies (conceptual):

- INSERT – user can insert rows where user_id = auth.uid()

- UPDATE – user can update rows where user_id = auth.uid()

- DELETE – user can delete rows where user_id = auth.uid()

- SELECT – user can only select rows where user_id = auth.uid()


This is enforced using Supabase’s policy expressions like:
```SQL
CREATE POLICY "Users can insert their own food items"
ON public.user_food_items
FOR INSERT
TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own food items"
ON public.user_food_items
FOR UPDATE
TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own food items"
ON public.user_food_items
FOR DELETE
TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users can view their own food items"
ON public.user_food_items
FOR SELECT
TO authenticated
USING (auth.uid() = user_id);
```


Similar patterns apply to other user-owned tables, such as meals and goals.

---

# 5. Aggregated Daily Nutrients

To support history charts and progress views, HealthBud uses database-side aggregation (e.g., views or RPC functions) to compute per-day totals.

### Typical logic:

1. Join user_food_items with foods on food_id.

2. Multiply each nutrient column by user_food_items.servings.

3. Group by user_id and date.

4. Return summarized macros and micros for each day.

This offloads heavy calculations from the client and ensures consistent results for all devices.

---

# 6. Summary

- OpenFoodFacts provides raw nutrition data via:

	- REST API (on-demand searches)

	- Bulk CSV export (offline ingestion into foods)

- Supabase is the main backend, handling:

	- Authentication (auth.users)

	- Structured nutrition data (foods)

	- Logged entries (user_food_items, meals)

	- Targets (goals)

	- Row-level security (RLS)

- HealthBud Mobile App talks to Supabase to:

	- Authenticate users

	- Search and log foods

	- Display aggregated daily nutrients vs. goals

#### This architecture keeps external data ingestion separate from runtime user operations, while ensuring a clean, secure relational model centered on Supabase.