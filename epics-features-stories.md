# Functional Requirements
The software shall present a user interface consisting of a series of application pages or forms.  These forms are the primary method of interacting with the mobile application, and in turn the database and backend software powering the technology.

## Epic 1: User Authentication & Onboarding
Deliver a secure login and registration system so users can access HealthBud safely.

### Features:
Login Form – Users can log in with email & password.

Registration Form – Users can register with email & password.

Email Confirmation – Verify accounts with a confirmation email.

### User Stories:
Story 1.1 (Login): As a user, I want to enter my email and password so that I can securely log in.
Acceptance Criteria: Login succeeds only with correct credentials; failed attempts return clear errors.

Story 1.2 (Registration): As a new user, I want to register with my email and password so that I can create an account.
Acceptance Criteria: Registration form validates email format and strong password rules.

Story 1.3 (Confirmation): As a new user, I want to receive a confirmation email within 10 minutes so that I can activate my account.
Acceptance Criteria: User cannot log in until confirmation link is clicked.

## Epic 2: Food Logging & Nutrition Entry
Enable users to track their daily meals and view nutrition breakdowns.

### Features:
Food Entry Form – Daily log of food eaten.

Add/Remove Items – Manage food items in the log.

Nutrient Summary – Calorie + nutrient breakdown.

UPC Lookup – Scan or enter UPC codes to cross-reference with the nutrition database.

### User Stories:
Story 2.1 (Daily Log): As a user, I want to see a daily log of foods I’ve eaten so that I can track my diet.
Acceptance Criteria: Food items are timestamped and displayed in a daily view.

Story 2.2 (Add Food): As a user, I want to add food items manually so that I can log meals that aren’t packaged.
Acceptance Criteria: User can enter food name, portion size, and serving units.

Story 2.3 (Remove Food): As a user, I want to remove food items from my log so that I can correct mistakes.
Acceptance Criteria: Removed item no longer contributes to totals.

Story 2.4 (Summary): As a user, I want a calorie and nutrient summary of my logged foods so that I can see my intake.
Acceptance Criteria: Summary includes calories, macros (protein, fat, carbs), and key micros.

Story 2.5 (UPC Scan): As a user, I want to scan or enter a UPC code so that I can quickly log packaged foods.
Acceptance Criteria: UPCs cross-reference a nutrition database and autofill details.

## Epic 3: Health Dashboard & Progress
Provide users with a centralized dashboard to view health metrics and goals.

### Features:
Daily Calorie Tracking – Display calorie intake for the day and history.

Health Score – Show score based on FDA guidelines and weighted percentages.

Goal Tracking – User-specific goals displayed in the dashboard.

### User Stories:
Story 3.1 (Calories): As a user, I want to view my total calorie intake for the day so that I know if I’m on track.
Acceptance Criteria: Dashboard displays today’s total and historical view (weekly/monthly).

Story 3.2 (Health Score): As a user, I want a health score for the day so that I can measure the quality of my eating.
Acceptance Criteria: Score is calculated using FDA guidelines and weighted nutrition values.

Story 3.3 (Goals): As a user, I want to see my personal nutrition goals so that I can track progress toward them.
Acceptance Criteria: Dashboard displays target vs. actual intake for user-defined goals.

# Non-Functional Requirements

## 1. Security 
The HealthBud application SHALL:

- Utilize encryption on all traffic to and from the backend database

- Enforce session protections by having a rate limit of 10 attempts after which the account it locked out 

- Only the login and register forms shall be available before the user is authorized to login

## 2. Performance & Responsiveness 
The HealthBud application SHALL:

- App launch time of ≤ 3 seconds on mid-tier iOS devices

- Render major screens (Login, Food Entry, Dashboard) in ≤ 2 seconds

- Retrieve locally cached meal entries in ≤ 500 ms even without internet connectivity

- For foods with UPC codes, the system SHALL return results within ≤ 2 seconds (including network request)

## 3. Availability & Reliability 
The HealthBud application SHALL:

- Keep the backend running at least 99.5% of the time

- have an error rate below 0.5% per day

- Store user data with 99.99% durability, so it is not lost

## 4. Database
The HealthBud application SHALL:

- Respond to queries (such as meal lookups) in ≤ 2 seconds under normal use

- Be able to store at least 10,000 food entries and 1,000 user profiles without slowing down

- Support 99.9% data availability, so users can always access their information

- Have information in the database that is encrypted at rest and in transit
