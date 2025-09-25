
# Architecture — Solutions Overview

## Summary
HealthBud is a **cross‑platform mobile application** built with **React Native (Expo)** that helps users log meals, view nutrition breakdowns, and track progress through a daily **Health Score** and goal tracking. The backend is **Supabase (Postgres + Auth)** with **Row‑Level Security (RLS)** for per‑user data isolation. This approach maximizes **speed to MVP**, keeps our **data model SQL‑friendly** for nutrition/time‑series analytics, and keeps the operational footprint small for a class project.

## Application Type
- **Mobile**: iOS and Android (single codebase with Expo).
- **Online**: Operates against Supabase over HTTPS.

## Users & Roles
- **End users** (primary): health‑conscious individuals, users with dietary restrictions, and fitness enthusiasts.

## Hosting & Deployment
- **Frontend delivery**: Development via `expo start` in **Expo Go**; **EAS Build** for demos for some epics/sprints.
- **Backend**: Supabase managed cloud (Postgres DB and Auth).
- **CI**: **GitHub Actions** run type‑checks, lint, and unit/component tests on PRs and `main`.

## High‑Level Architecture
- **React Native app (Expo)** → calls **Supabase** (JS SDK) over HTTPS.
- **Auth**: Supabase Auth (email/password + email verification); tokens stored with `expo-secure-store`.
- **API/Business logic**: Primarily SQL (tables/views) and optional lightweight **Postgres RPC** for derived results (e.g., daily totals).  
  - **Edge Function (if needed for 3rd parties)**: UPC lookup or AI prompting proxy **only if** we adopt a third‑party API that requires a secret key.
- **Database**: Postgres schemas/tables for `users`, `profiles`, `foods`, `nutrient_facts`, `meals`, `meal_items`, `diary_entries`, `goals`, `daily_summaries`, `health_scores`.

## How this satisfies our requirements
- **Authentication & onboarding**: email/password with email confirmation before first login (Supabase Auth).  
- **Food logging & nutrition entry**: tables support add/remove items and nutrient summaries; **UPC lookup** via client call or via the **Edge Function** if needed.  
- **Dashboard & progress**: daily summaries/Health Score available via on‑demand SQL aggregates or small RPC functions (no background jobs required for MVP).  
- **Security**: end‑to‑end TLS and **RLS** to restrict rows to `user_id`.  
- **Performance**: pragmatic indexing on user/time columns; compute derived totals on demand to keep the system simple.  
- **Availability & durability**: managed Postgres with automated backups.

## Why Supabase over alternatives
- **SQL‑first modeling** for nutrients, meals, and time‑series analytics (cleaner than document stores for our use case).
- **Velocity**: Auth and Postgres reduce boilerplate → faster MVP delivery.
- **Security**: RLS gives least‑privilege by default; easy per‑user data isolation.
- **Migration path**: Postgres keeps portability if we later need a HIPAA‑oriented deployment.

**Alternatives considered**  
- **Firebase**: excellent DX and client tooling, but document modeling complicates complex nutrition aggregations.  
- **AWS Amplify**: great for long‑term compliance/enterprise, but heavier setup/slower to MVP.  

## Key Risks & Mitigations
- **Nutrition/UPC data source** likely OFF + USDA → encapsulate behind a thin adapter; if a paid API is chosen, use a **single** Edge Function to keep API keys off device.  
- **PHI/Compliance** not in MVP → do not store PHI; if future clinical use is planned, plan for a BAA‑eligible deployment.

## Data Privacy
- Store **only** what we need (food logs, preferences, goals).  
- Avoid storing sensitive medical diagnoses in MVP.  
- Provide a user data export & delete pathway in a later milestone.