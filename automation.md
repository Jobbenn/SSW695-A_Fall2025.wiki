# Architecture — Automation

## Overview
Automation is central to ensuring **reliability, repeatability, and developer velocity** for HealthBud’s mobile app and backend. The team will leverage **platform services (GitHub Actions, Expo EAS, Supabase deploy hooks)** and a minimal set of custom scripts to cover the full lifecycle: code quality, builds, testing, deployment, and monitoring.

---

## Code Quality & Generation
- **Linting & Formatting**: Automated with ESLint and Prettier on each commit.  
- **Type Checking**: TypeScript in strict mode; GitHub Actions enforces type safety.  
- **Commit Hooks**: Husky + lint-staged ensure code is formatted and linted before entering the repository.  
- **Schema/Types Sync**: Supabase `gen types typescript` auto-generates strongly-typed DB interfaces so client queries are safe.

---

## Builds
- **Mobile App**:  
  - **Expo EAS Build**: Automates iOS/Android builds in the cloud, for some epics / sprints.  
- **Backend**:  
  - Supabase Edge Functions built and deployed automatically via Supabase CLI + GitHub Actions (only if third party is used and it is needed).  

---

## Testing
- **Unit & Component Tests**: Jest + React Native Testing Library run in CI on PRs and main.

---

## Continuous Integration (CI) — GitHub Actions
Preliminary workflow plan:  
1. **On Pull Request**:  
   - Lint, type-check, unit/component tests.  
2. **On Merge to Main**:  
   - Run full test suite.  
   - Run smoke tests.  
3. **Mobile Builds**: Trigger Expo EAS Build jobs for some epics / sprints

---

## Monitoring & Observability
- **Logs & Metrics**: Supabase logs exposed in dashboards; optional alerts via GitHub Actions scheduled jobs.
- **App Errors**: Use Expo error overlay + console logs.