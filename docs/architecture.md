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

- Presentation tier decision: Use React 19, Vite, React Router, and the shared API client under `octofit-tracker/frontend/src/api`. Render loading, empty, success, and accessible error states for each capability route.
- Logic tier decision: Keep Express routes under `/api/` in `octofit-tracker/backend/src/routes` and business behavior in explicit services. Return deliberate 4xx responses for invalid input and use port `8000`.
- Data tier decision: Define required relationships and validation in Mongoose models, and use stable-key upserts in the seed script without clearing unrelated records.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds that exist, then create the activity with submitted references and values plus computed positive `points` and `occurredAt`.
- Team management approach: Require a team name and mascot, default members to an empty array, and expose submitted team and member data through create/list behavior.
- Leaderboard approach: Aggregate activity `points` by team, sort totals highest first, and assign a 1-based rank to each team entry.
- Workout suggestions approach: Find the seeded user by normalized email, derive the first suggestion from the user's fitness goal or recent activity pattern, explain the match in `reason`, and return `404` for unknown users.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` - Failures identify missing Mongoose validation or non-idempotent/non-preserving seed behavior.
- API command: `npm run test:api --prefix octofit-tracker/backend` - Failures identify missing routes, invalid status/input handling, aggregation, or workout-matching behavior.
- Frontend command: `npm test --prefix octofit-tracker/frontend` - Failures identify missing API integration or loading, empty, success, and accessible error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend` - A failure identifies a TypeScript or build issue that must be fixed before API work is considered complete.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` - A failure identifies TypeScript, React, Vite, or asset integration issues that must be resolved before presentation work is complete.
