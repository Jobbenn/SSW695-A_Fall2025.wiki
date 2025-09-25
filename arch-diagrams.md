# HealthBud Architecture (C4)

This page embeds both **C4 Level 1 (Context)** and **C4 Level 2 (Container)** views, rendered with Mermaid.

## C4 Level 1 — System Context
```mermaid
C4Context
    title System Context Diagram for HealthBud
    Person(user, "End User", "Logs meals, views dashboard, tracks goals")
    System_Boundary(sys, "HealthBud System") {
        System(healthbud, "HealthBud Mobile App", "Cross‑platform iOS/Android app")
    }
    System_Ext(upc, "Nutrition/UPC API", "External food nutrient data")
    
    Rel(user, healthbud, "Uses")
    Rel(healthbud, upc, "Fetches nutrition by UPC")
```

**Legend/Key**: Person = human actor; System = HealthBud (black box); System_Ext = external dependency; Rel = interaction label.

---

## C4 Level 2 — Container
```mermaid
C4Container
    title Container Diagram for HealthBud (Updated)
    Person(user, "End User", "Logs meals, scans UPCs, views dashboard")

    System_Boundary(healthbud, "HealthBud System") {

        Boundary(client, "Mobile Client (Expo / Device)") {
            Container(mobile, "Mobile App", "React Native + Expo", "UI, meal logging, dashboard")
        }

        Container(auth, "Supabase Auth & Email", "JWT, Email/Password", "Authentication; built-in email confirmation")
        ContainerDb(db, "Supabase Database", "Postgres", "Users, meals, meal_items, diary_entries, goals, daily_summaries, health_scores")

        Container(functions, "Supabase Edge Function (optional)", "Node/Deno", "UPC proxy if API requires a secret key")
    }

    System_Ext(upc, "Nutrition/UPC API (External)", "Open Food Facts / USDA FDC / Edamam (paid)")

    Rel(user, mobile, "Uses via UI")
    Rel(mobile, auth, "Signup/Login, email confirmation")
    Rel(mobile, db, "CRUD via Supabase")
    Rel(mobile, functions, "Invoke for UPC lookup")
    Rel(functions, upc, "Query by UPC")

```

**Legend/Key**: Person = human actor; System_Boundary = HealthBud scope; Boundary = client/device sub-scope; Container = app/service; ContainerDb = database; System_Ext = external dependency; Rel = interaction label.

