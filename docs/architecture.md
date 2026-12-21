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

- Presentation tier decision: React components will own route-level loading, empty, success, and error presentation. All HTTP requests will use `octofit-tracker/frontend/src/api/client.ts`, with relative `/api` paths so Vite's proxy keeps the Express API private.
- Logic tier decision: Express routes will translate HTTP requests and responses, while `octofitService.ts` will validate input, enforce business behavior, and return deliberate 4xx errors for invalid references or unknown resources.
- Data tier decision: Mongoose schemas will enforce required identities and records, ObjectId references will connect users, teams, and activities, and `seed.ts` will use stable upserts without clearing existing application data.
- Activity tracking approach: Validate both ObjectIds and their existing user/team records, require a valid activity type and positive minutes, compute `points` from the submitted minutes, and set `occurredAt` to creation time.
- Team management approach: Reject teams without a `name`, require a meaningful `mascot`, default `members` to an empty array, and preserve submitted team names and mascots in create/list responses.
- Leaderboard approach: Aggregate `Activity.points` by team, sort totals in descending order, and add a sequential 1-based `rank` to each `{ teamName, totalPoints, rank }` entry.
- Workout suggestions approach: Find the user by email, prefer workouts matching the user's `fitnessGoal` or recent activity type, include a reason that explains the match, and return 404 for an unknown email.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`. Failures mean a Mongoose schema validation or idempotent seed contract is incomplete; success verifies required fields and preserves sentinel records across repeated seeds.
- API command: `npm run test:api --prefix octofit-tracker/backend`. Failures mean routes or services do not yet satisfy activity/team validation, leaderboard aggregation, or personalized workout behavior, including deliberate 4xx responses.
- Frontend command: `npm test --prefix octofit-tracker/frontend`. Failures mean route components do not render API data or do not implement accessible loading, empty, and error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`. Failures indicate Express, Mongoose, or TypeScript type/build issues in the logic and data tiers.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`. Failures indicate React, router, shared API client, or TypeScript/Vite issues in the presentation tier.
