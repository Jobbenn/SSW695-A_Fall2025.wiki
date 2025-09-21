# Architecture — Technology Stack

This page enumerates the tools, languages, frameworks, and cloud services we plan to use. Versions are **targets** and may be pinned during project initialization.

## Mobile App (React Native + Expo)
- **Language**: TypeScript (>= 5.x)
- **Framework**: React Native (target current stable), Expo SDK (target current)
- **Navigation**: `expo-router`
- **State & Data**: React Query (TanStack) for server cache; React Context/Zustand for local UI state
- **Forms & Validation**: `react-hook-form` + `zod`
- **UI**: NativeWind or Tamagui (NativeWind preferrerd); `react-native-svg` for charts (e.g., Victory Native/Recharts RN)
- **Storage (secure)**: `expo-secure-store` for tokens/secrets
- **Offline cache**: `expo-sqlite` (recent entries, pending writes)
- **Media**: `expo-image-picker` for meal photos; `expo-image` for rendering
- **Sensors & camera (future)**: `expo-camera` (for barcode/UPC scanning)
- **Notifications**: `expo-notifications` (client) with Expo Push service

## Backend (Supabase)
- **Platform**: Supabase Cloud
- **Database**: Postgres (target 15+), schemas/tables for users, profiles, foods, nutrient_facts, meals, meal_items, diary_entries, goals, daily_summaries, health_scores
- **Auth**: Supabase Auth (email/password + email verification)
- **Security**: Row‑Level Security (RLS), policies per table; Storage policies for private buckets; signed URLs for media
- **API**: Supabase JS client + Postgres RPC; **Edge Functions** (TypeScript/Node or Deno) for:
  - Health Score compute job (cron scheduled)
  - Trend/insight aggregations
  - UPC lookup proxy
  - Rate‑limiting & lockout logic around auth‑adjacent endpoints
- **Realtime**: Supabase Realtime channels for diary updates
- **Storage**: Supabase Storage (meal photos, optional exports)

## External & Integrations
- **UPC/Nutrition Provider**: TBD (wrapped behind an Edge Function to allow swapping providers)
- **Email**: Supabase email templates for confirmation; (future) transactional provider if needed
- **Analytics**: PostHog or Amplitude SDK (PostHog preferred)
- **Crash & Performance**: Sentry for RN + backend functions

## Dev Experience & Quality
- **Type Checking**: TypeScript strict mode
- **Lint/Format**: ESLint + Prettier
- **Unit/Component Tests**: Jest + React Native Testing Library
- **E2E Tests**: Detox (Android/iOS)
- **API Tests**: Deno/Node test runners for Edge Functions
- **Commit Hooks**: Husky + lint-staged
- **Env/Secrets**: Expo EAS Secrets + Supabase project secrets

## Build, Release, and CI/CD
- **Build & Distribution**: Expo EAS Build/Submit, OTA via Expo Updates
- **CI**: GitHub Actions (lint, typecheck, tests, function deploys)
- **Versioning**: Conventional Commits + semantic release (optional)

## Observability & Ops
- **Monitoring/Logs**: Supabase logs & metrics
- **Error Tracking**: Sentry dashboards
- **Backups**: Automated Postgres backups (Supabase)
- **Availability Target**: Meet/exceed app and DB availability goals via managed cloud + offline‑first UX
- **Performance Targets**: Precompute `daily_summaries`; indexes on time/user columns; local cache for sub‑second reads

## Security Posture
- **Transport**: HTTPS everywhere
- **Data at Rest**: Managed encryption (Postgres & Storage)
- **Access**: JWT‑based access with short‑lived tokens; RLS policies
- **Rate‑Limiting**: Implemented in Edge Functions for login‑adjacent routes
- **Privacy**: Minimal PII; user‑controlled data export/delete in future milestone

## Open Questions / To Pin at Project Init
- Choose UI kit (NativeWind vs Tamagui) after design spike
- Pick analytics vendor (PostHog vs Amplitude)
- UPC/nutrition data provider and SDK
- Exact React Native/Expo/Supabase versions to pin
