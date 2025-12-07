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

On-demand lookups:
The app calls the OpenFoodFacts REST API (through helper functions) to search for products by:

- Barcode / UPC

- Text search (name / brand)

Bulk import:
A curated subset of the OpenFoodFacts CSV export is processed offline with Python/pandas scripts and imported into a foods table in Supabase.

- Invalid or incomplete products are filtered out.

- Serving sizes and numeric nutrient fields are normalized.

- Duplicates are de-duplicated by product name + brand.

Primary source of truth:
Once imported, Supabase is the main source of truth for:

- Foods and their nutrients

- User-created foods

- Logged food items (meals)

- Goals and aggregated statistics

---

## 2. Supabase Schema Overview

HealthBud uses Supabase Postgres with row-level security (RLS) to enforce per-user data isolation. The major tables are:

auth.users (managed by Supabase)

profiles – application-specific user profile data

foods – master table of food items and nutrition facts

user_food_items – individual food entries logged by users

meals (optional / logical grouping) – grouping of items into meals (e.g., breakfast, lunch)

goals (or similar) – per-user nutrition/target goals

2.1 Entity–Relationship Diagram (Logical)
