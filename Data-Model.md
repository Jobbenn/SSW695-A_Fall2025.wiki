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

