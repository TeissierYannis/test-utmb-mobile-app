# UTMB Companion Mobile App

## Vision
UTMB Companion is a React Native mobile application designed for UTMB runners and supporters. It connects to the UTMB ecosystem to deliver a personal dashboard, live race tracking, predictive analytics based on the UTMB Index, and configurable push notifications. The project targets both iOS and Android with a single TypeScript codebase.

## Target Users
- **UTMB Runner** – syncs their My UTMB account to monitor the UTMB Index, Running Stones, past performances, and receives tailored projections.
- **Supporter / Friend** – follows one or multiple athletes during races, receives live updates, and manages favorites (optional for the initial MVP).

## Core Features

### Authentication & Account
1. **My UTMB Sign-in** – email/password or OAuth if available, token refresh, secure storage (Keychain/Encrypted Storage).
2. **Account Overview** – name, nationality, age category, profile picture (if provided), and logout flow.

### Dashboard & Profile
3. **My UTMB Dashboard** – global UTMB Index, category indexes (20K/50K/100K/100M), validity status, Running Stones, global ranking, card-based layout, and optional index evolution chart.
4. **Race History** – chronological list of races contributing to the index with filters (category, year, event type) and detailed metrics (distance, elevation, result, ranking, UTMB score earned).

### Races & Live Tracking
5. **Event Discovery** – search and filter UTMB events by name, country, date, category, and World Series/Majors/Qualifiers status; event detail pages with course info and official links.
6. **Live Race Tracking** – integrate with UTMB Live (API or WebView fallback) to follow runners via bib/name, display checkpoints, times, rankings, and estimated arrival times with auto refresh.
7. **Favorites** – manage favorite races and runners with local persistence and optional cross-device sync.

### Notifications & Alerts
8. **Push Notifications** – reminders, index updates, new race results, and live alerts using Expo Notifications or Firebase Cloud Messaging.
9. **In-App Notification Center** – list of recent notifications with read/unread state.

### Predictions & Analytics
10. **Performance Estimator** – predict finish times and pacing using UTMB Index, for predefined UTMB races or custom distance/elevation inputs, plus optional projected UTMB score.
11. **Progress Insights** – charts displaying index evolution and contextual tips (e.g., strengths/weaknesses per distance category).

### Settings & Miscellaneous
12. **Preferences** – language (FR/EN), unit selection, notification toggles, and account management.
13. **Appearance** – light/dark themes with automatic system detection.
14. **Offline Mode** – cache key data (profile, race lists, predictions) and surface offline status.

## Technical Foundations
- **Stack**: React Native (Expo or bare CLI), TypeScript, React Navigation, Zustand or Jotai for lightweight state, React Query for server state caching.
- **Data Layer**: `src/api/` for UTMB clients, feature-based directories (`src/features/profile`, `events`, `live`, `notifications`, `predictions`), shared utilities in `src/core`.
- **UTMB Integration**: recommended proxy backend (Node.js/NestJS or similar) for token management, rate limiting, and response normalization; respect UTMB terms of service.
- **Fallback Strategy**: if official endpoints are unavailable, rely on WebView/deep links for live tracking and compute predictions locally.

## Non-Functional Requirements
- **Performance**: caching, pagination for large race histories, minimized API calls.
- **Security**: HTTPS everywhere, secure storage, minimal personal data retention.
- **Quality**: strict TypeScript, linting, automated tests (Jest, React Native Testing Library, Detox for E2E).
- **Monitoring**: crash reporting (Sentry), usage analytics (Amplitude/Mixpanel), CI/CD via GitHub Actions with automated lint, test, and build pipelines.

## Roadmap
1. **MVP**
   - Authentication (or stub while awaiting API access).
   - My UTMB dashboard with core metrics and recent races.
   - Event list & details.
   - Basic performance estimation tool.
2. **Live & Favorites**
   - Integrate UTMB Live tracking.
   - Favorites for runners/courses.
   - Baseline push notifications (new results, race reminders).
3. **Analytics & Community**
   - Advanced progression analytics and visualizations.
   - Rich live notifications and supporter mode.
   - Social sharing, badges, and personalization enhancements.

## Next Steps
- Confirm availability and terms of the UTMB API.
- Decide on Expo vs bare React Native for build and notifications.
- Draft navigation architecture (tab/stack structure) and start scaffolding the project structure.

## Initial Implementation Tasks

### 1. Project Setup & Tooling
- [ ] Initialize the React Native app (Expo preferred for faster iteration) with TypeScript template.
- [ ] Configure linting/formatting (ESLint, Prettier) and Husky pre-commit hook.
- [ ] Install core dependencies: React Navigation, React Query, Zustand/Jotai, AsyncStorage/SecureStore.
- [ ] Set up base directory structure (`src/api`, `src/features`, `src/core`).

### 2. Design System & Theming
- [ ] Create theme provider with light/dark palettes and typography scale.
- [ ] Implement foundational UI primitives (Button, Card, Typography, Screen container).
- [ ] Wire up appearance detection and manual override in app settings context.

### 3. Authentication Flow (Stub)
- [ ] Scaffold screens: Welcome, Sign In, Forgot Password (placeholder actions while API access pending).
- [ ] Implement navigation stacks (unauthenticated vs authenticated shell).
- [ ] Create auth context/store with mocked login/logout to unblock downstream development.

### 4. Dashboard Foundations
- [ ] Build placeholder components for UTMB Index summary and category cards.
- [ ] Integrate mock data fetching via React Query to demonstrate API layer contract.
- [ ] Lay out race history list with static sample entries and filtering controls (non-functional yet).

### 5. Continuous Integration
- [ ] Configure GitHub Actions workflow for linting and tests.
- [ ] Add Jest + React Native Testing Library with an example test for a shared component.
- [ ] Document development scripts and environment setup in the README.
