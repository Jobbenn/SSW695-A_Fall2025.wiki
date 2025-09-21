# Architecture — Solutions Overview

## Summary
HealthBud is a **cross‑platform mobile application** built with **React Native (Expo)** that helps users log meals, view nutrition breakdowns, and track progress through a daily **Health Score** and goal tracking. The backend is **Supabase (Postgres + Auth + Storage + Realtime + Edge Functions)**. This approach maximizes **speed to MVP**, keeps our **data model SQL‑friendly** for nutrition/time‑series analytics, and enforces **Row‑Level Security (RLS)** for per‑user data isolation.

## Application Type
- **Mobile**: iOS and Android (single codebase with Expo).
- **Online/Offline**: Works online with realtime sync; provides **offline read/write** for recent meal entries with later sync.
- **Event‑driven**: Background jobs (Edge Functions/cron) compute daily summaries and the Health Score.

## Users & Roles
- **End users** (primary): health‑conscious individuals, users with dietary restrictions, and fitness enthusiasts.
- **(Future) Coaches/Researchers/Admins**: read‑only dashboards or aggregated analytics (out of MVP scope).

## Hosting & Deployment
- **Frontend delivery**: Expo EAS builds for iOS/Android; OTA updates via Expo Updates.
- **Backend**: Supabase managed cloud (Postgres DB, Auth, Storage, Edge Functions, Realtime).
- **Media**: Meal photos stored in Supabase Storage buckets (private, signed URLs).
- **CI/CD**: GitHub Actions trigger type‑checks, tests, lint; EAS for build and submit.

## High‑Level Architecture
- **React Native app (Expo)** → calls **Supabase** (JS SDK) over HTTPS.
- **Auth**: Supabase Auth (email/password + email verification); tokens stored with `expo-secure-store`.
- **API/Business logic**: primarily Postgres SQL + RPC and **Supabase Edge Functions** (Node/deno) for:
  - Health Score computation (daily).
  - Aggregations for trends & insights.
  - UPC lookup proxy (keeps API keys off device).
- **Database**: Postgres schemas/tables for `users`, `profiles`, `foods`, `nutrient_facts`, `meals`, `meal_items`, `diary_entries`, `goals`, `daily_summaries`, `health_scores`.
- **Realtime**: channels used to keep the diary and dashboard in sync across devices.
- **Offline cache**: `expo-sqlite` for fast local reads/writes of recent entries; background sync on reconnection.
- **Observability**: Sentry (crash & performance) and product analytics (PostHog/Amplitude).

## How this satisfies our requirements
- **Authentication & onboarding**: email/password with email confirmation before first login (Supabase Auth + triggers).  
- **Food logging & nutrition entry**: tables and RPC to support add/remove items, nutrient summary, and **UPC lookup** via server‑side function.  
- **Dashboard & progress**: precomputed `daily_summaries` and `health_scores` tables drive fast charts and history.  
- **Security**: end‑to‑end TLS, **RLS** to restrict rows to `user_id`, private buckets with signed URLs, rate‑limit + lockout at the Edge Function layer.  
- **Performance**: local cache ensures sub‑second reads for recent entries; indexes + precomputed summaries keep queries under target thresholds.  
- **Availability & durability**: managed Postgres with automated backups; app degrades gracefully offline and resyncs later.

## Why Supabase over alternatives
- **SQL‑first modeling** for nutrients, meals, and time‑series analytics (cleaner than document stores for our use case).
- **Velocity**: Auth, Storage, Realtime, and Edge Functions reduce boilerplate → faster MVP delivery.
- **Security**: RLS gives least‑privilege by default; easy per‑user data isolation.
- **Migration path**: Postgres keeps portability if we later need a HIPAA‑oriented deployment (e.g., VPC or different cloud).

**Alternatives considered**  
- **Firebase**: excellent DX and offline support, but document modeling complicates complex nutrition aggregations.  
- **AWS Amplify**: great for long‑term compliance/enterprise, but heavier setup/slower to MVP.  

## Key Risks & Mitigations
- **Nutrition/UPC data source** TBD → encapsulate behind an Edge Function so providers can be swapped.
- **PHI/Compliance** not in MVP → do not store PHI; if future clinical use is planned, plan for a BAA‑eligible deployment.
- **Offline conflict resolution** → last‑write‑wins with server timestamps; surface conflicts in the UI if needed.

## Data Privacy
- Store **only** what we need (food logs, preferences, goals).  
- Hash PII where possible; avoid storing sensitive medical diagnoses in MVP.  
- Provide a user data export & delete pathway (GDPR/CCPA‑style controls in a later milestone).