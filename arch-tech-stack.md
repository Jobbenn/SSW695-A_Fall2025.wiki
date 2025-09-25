# Architecture — Technology Stack

This page enumerates the tools, languages, frameworks, and cloud services we plan to use. Versions are **targets** and may be pinned during project initialization.

## Mobile App (React Native + Expo)
- **Language**: TypeScript (>= 5.x)
- **Framework**: React Native (target current stable), Expo SDK (target current)
- **Navigation**: `expo-router`
- **State & Data**: React Query (TanStack) for server cache; React Context for local UI state
- **Forms & Validation**: `react-hook-form` + `zod`
- **UI**: NativeWind; `react-native-svg` for charts
- **Storage (secure)**: `expo-secure-store` for tokens/secrets
- **Sensors & camera (future)**: `expo-camera` (for barcode/UPC scanning)

## Backend (Supabase)
- **Platform**: Supabase Cloud
- **Database**: Postgres (target 15+), schemas/tables for users, profiles, foods, nutrient_facts, meals, meal_items, diary_entries, goals, daily_summaries, health_scores
- **Auth**: Supabase Auth (email/password + email verification)
- **Security**: Row‑Level Security (RLS), policies per table; Storage policies for private buckets
- **API**: Supabase JS client; **Edge Functions** (TypeScript/Node or Deno) for 3rd parties only:
  - Health Score compute job (cron scheduled)
  - Trend/insight aggregations
  - UPC lookup proxy

## External & Integrations
- **UPC/Nutrition Provider**: Open Food Facts + USDA FoodData Central, or Edamam if choosing paid API
- **Email**: Supabase email templates for confirmation

## Dev Experience & Quality
- **Type Checking**: TypeScript strict mode
- **Lint/Format**: ESLint + Prettier
- **Unit/Component Tests**: Jest + React Native Testing Library
- **Commit Hooks**: Husky + lint-staged
- **Env/Secrets**: Expo EAS Secrets + Supabase project secrets

## Build and CI/CD
- **Build & Dev**: Expo EAS Build; `expo start` + Expo Go for dev
- **CI**: GitHub Actions (lint, typecheck, tests, function deploys)
- **Versioning**: Conventional Commits

## Observability & Ops
- **Monitoring/Logs**: Supabase logs & metrics
- **Backups**: Automated Postgres backups (Supabase)

## Security Posture
- **Transport**: HTTPS everywhere
- **Data at Rest**: Managed encryption (Postgres & Storage)
- **Access**: JWT‑based access with short‑lived tokens; RLS policies
- **Rate‑Limiting**: Implemented in Edge Functions for login‑adjacent routes
- **Privacy**: Minimal PII

## Open Questions / To Pin at Project Init
- Exact React Native/Expo/Supabase versions to pin
