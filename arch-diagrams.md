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
    System_Ext(email, "Email/SMTP Service", "Confirmation & reminders")
    
    Rel(user, healthbud, "Uses")
    Rel(healthbud, upc, "Fetches nutrition by UPC")
    Rel(healthbud, email, "Receives confirmations & reminders")
```

**Legend/Key**: Person = human actor; System = HealthBud (black box); System_Ext = external dependency; Rel = interaction label.

---

## C4 Level 2 — Container
```mermaid
C4Container
    title Container Diagram for HealthBud
    Person(user, "End User", "Logs meals, scans UPCs, views dashboard")
    System_Boundary(healthbud, "HealthBud System") {
        Container(mobile, "Mobile App", "React Native + Expo", "UI, meal logging, dashboard, offline cache (SQLite), outbox sync")
        Container(auth, "Supabase Auth", "JWT, Email/Password", "Authentication, email confirmation")
        ContainerDb(db, "Supabase Database", "Postgres", "Users, meals, meal_items, daily_summaries, health_scores, goals")
        Container(storage, "Supabase Storage", "Object Storage", "Meal photos/attachments (private, signed URLs)")
        Container(functions, "Supabase Edge Functions", "Node/Deno", "Health score calc, UPC proxy, reminders, rate limiting & lockout")
        Container(scheduler, "Supabase Scheduler", "Cron", "Nightly recompute of summaries/scores, reminder triggers")
        Container(realtime, "Supabase Realtime", "Channels", "Sync diary/dashboard updates across devices")
    }
    System_Ext(upc, "Nutrition/UPC API", "Food nutrient data provider (TBD)")
    System_Ext(email, "Email/SMTP Service", "Confirmation & reminders")

    Rel(user, mobile, "Uses via UI")
    Rel(mobile, auth, "Signup/Login (email+password)")
    Rel(mobile, functions, "UPC lookup, score fetch, mutations via RPC/HTTP")
    Rel(functions, db, "Read/Write meals, items, summaries, scores")
    Rel(mobile, db, "Realtime subscriptions (diary, goals)")
    Rel(mobile, storage, "Upload/View meal photos (signed URLs)")
    Rel(functions, upc, "Query by UPC → nutrients")
    Rel(functions, email, "Send confirmation & reminder emails")
    Rel(scheduler, functions, "Trigger nightly recompute jobs")
```

**Legend/Key**: See annotations below.  

### Annotations
- **Arrow semantics**: labels describe the interaction (API call, realtime stream, scheduled trigger).
- **Security**: TLS everywhere; RLS; short‑lived JWTs; lockout after 10 failed attempts.
- **Performance**: launch ≤3s; major screens ≤2s; local reads ≤500ms; UPC lookup ≤2s.
- **Availability**: 99.5% backend; 99.99% durability; offline-first with resync.
