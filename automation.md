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
  - **Expo EAS Build**: Automates iOS/Android builds in the cloud.  
  - **OTA Updates**: Managed via Expo Updates for shipping patches without full store resubmission.  
- **Backend**:  
  - Supabase Edge Functions built and deployed automatically via Supabase CLI + GitHub Actions.  
  - DB migrations committed in Git and applied via Supabase migration workflow.

---

## Testing
- **Unit & Component Tests**: Jest + React Native Testing Library run in CI.  
- **Integration/API Tests**: Edge Functions tested via Node/Deno runners.  
- **End-to-End (E2E)**: Detox tests for login, food entry, dashboard flows.  
- **Automated Thresholds**: GitHub Actions fail PRs if test coverage drops below defined levels.

---

## Deployment
- **Mobile**:  
  - Expo EAS Submit automates deployment to App Store / Play Store.  
  - OTA hotfixes via Expo Updates pipeline.  
- **Backend**:  
  - Supabase migrations + Edge Functions deployed from GitHub Actions on merges to `main`.  
  - Staging vs Production Supabase projects to validate changes safely.  

---

## Continuous Integration (CI) — GitHub Actions
Preliminary workflow plan:  
1. **On Pull Request**:  
   - Lint, type-check, unit/component tests.  
   - Build Edge Functions.  
2. **On Merge to Main**:  
   - Run full test suite.  
   - Apply Supabase migrations (staging).  
   - Deploy Edge Functions (staging).  
   - Run smoke tests (staging).  
3. **Manual Promote**: GitHub Action dispatch promotes staging → production.  
4. **Mobile Builds**: Trigger Expo EAS Build jobs for release branches; optionally auto-submit to app stores.

---

## Monitoring & Observability
- **Error Reporting**: Sentry integrated into CI/CD for regression checks.  
- **Performance Budgets**: CI jobs can run Lighthouse-style checks (future stretch goal if web client emerges).  
- **Logs & Metrics**: Supabase logs exposed in dashboards; optional alerts via GitHub Actions scheduled jobs.

---

## Why this Automation Approach
- **Consistency**: All environments (dev/staging/prod) follow the same scripted steps → fewer surprises.  
- **Speed**: Developers focus on features; automation handles builds, tests, and deploys.  
- **Safety**: Automated test gates reduce the chance of regressions.  
- **Scalability**: As the team grows, workflows can expand (parallel jobs, caching, conditional deploys).  

---

## Preliminary Plan Summary
- **GitHub Actions** for CI/CD automation.  
- **Expo EAS** for cloud-based builds, OTA updates, and store deploys.  
- **Supabase CLI** for migrations and function deploys.  
- **Testing pipeline**: unit → integration → E2E before deploy.  
- **Observability hooks**: Sentry + PostHog/Amplitude instrumentation validated in CI.  

This setup balances **fast MVP iteration** with the **discipline needed for long-term maintainability**.