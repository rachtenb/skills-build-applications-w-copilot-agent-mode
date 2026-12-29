# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Implement focused React pages in `octofit-tracker/frontend/src/components` for the existing activities, teams, leaderboard, and workout routes. Use `src/api/client.ts` for all relative `/api` requests, keep loading, empty, success, and error states accessible, and use React Router plus Bootstrap for navigation and presentation. Run the frontend contract tests before building the UI.
- Logic tier decision: Add explicit Express route handlers in `src/routes/api.ts` that validate the request shape and delegate to named service functions in `src/services/octofitService.ts`. Keep schema validation in Mongoose models and business behavior in services, and translate invalid input or missing references into deliberate 4xx responses through the shared error middleware rather than allowing cast or validation errors to become 500 responses.
- Data tier decision: Complete the Mongoose schemas in `src/models` with required fields and ObjectId references. Reuse `src/config/database.ts`, keep seed records in `src/scripts/seed.ts`, and make seeding idempotent with stable upserts that preserve unrelated data and reconcile a demo user's team membership.
- Activity tracking approach: Add model-required `user`, `team`, `type`, `minutes`, `points`, and `occurredAt` fields. In the activity service, validate ObjectIds, confirm both referenced records exist, reject malformed or missing input with 400/404 responses, and compute positive `points` from the submitted activity type and minutes. Return and list records in the API contract shape. Test creation, listing, and invalid references first, then connect a loading/success/error activity UI.
- Team management approach: Require team `name` and `mascot`, default `members` to an empty array, and validate submitted member ObjectIds before creation. The team service will create or update team records while preserving submitted names, mascots, and member lists, and list teams through the existing team route. Test missing names and member resolution, then add an accessible team view to the presentation tier.
- Leaderboard approach: Aggregate `Activity.points` by team, return teams ordered by descending total points, and add 1-based ranks. Prefer an explicit MongoDB aggregation or deterministic service-level grouping, with team names sourced from `Team` records and teams with no points omitted or shown as zero only if the contract is extended consistently. Test ties and ordering so the current API returns exactly `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Resolve a user's `fitnessGoal` and recent activities by email, return 404 for an unknown email, and select a workout whose `focus` matches the goal or predominant recent activity. Include a concise reason tied to that goal or activity in the result. Seed at least one matching workout and fallback workout for each demo user. Test Mona/Hubot-style goal matches and unknown-email handling before wiring the workout page to the specific-email endpoint.

## Test plan

Record the commands run and interpret failures here.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — **failed (4 failed, 1 passed).** User, team, activity, and workout schemas are missing required-field validators, as shown by the missing validation errors for user identity/goals, team name/mascot, activity fields, and workout focus/duration/difficulty. The seed-data contract passed, so the existing seed behavior met that test.
- API command: `npm run test:api --prefix octofit-tracker/backend` — **failed (4 failed).** Activity creation and team creation return `501` for invalid input instead of validating it and returning `400`, indicating those service implementations are still placeholders. The leaderboard returns an empty list despite recorded activities, indicating aggregation and ranking are not implemented. Workout suggestions return the first stored workout for Mona rather than one matching her endurance goal/activity, indicating recommendations are not selected for the requested user. The tests stop at those first assertions in each case, so later assertions in those tests were not reached.
- Frontend command: `npm test --prefix octofit-tracker/frontend` — **failed (15 failed).** The activity and team pages do not render API data; the workout page does not request the user-specific suggestions endpoint; and all four routes fail their loading, empty, and API-error state assertions. This means the current capability-card components are placeholders rather than functional API-backed pages.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — **passed.** TypeScript type-checking completed without errors; this confirms compilation, not the failing data or API behavior.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — **passed.** TypeScript checking and Vite production bundling completed successfully; this confirms the frontend compiles, not that its contract tests pass.
