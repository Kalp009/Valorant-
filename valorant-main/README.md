# Valorant Hub

Valorant Hub is a full-stack fan application for exploring VALORANT agents, maps, weapons and weapon skins. Registered users can use a server-managed VP balance, claim a daily reward, browse a daily store rotation, purchase skins and player cards, save favourite agents and view their collection.

![Valorant Hub banner](client/public/assets/brand/agents-lineup.webp)

> This is an unofficial fan project and is not affiliated with or endorsed by Riot Games. VALORANT and related assets are the property of Riot Games, Inc.

## Features

- Agent catalogue with role filtering, origins, biographies and interactive ability details.
- Map catalogue with map details and images.
- Arsenal browser with weapon categories, stats, wall penetration, skin collections and on-demand skin videos.
- Daily player-card and weapon-skin store with a UTC refresh time.
- 5,000 starting VP for new accounts and a server-enforced 500 VP daily reward.
- Atomic purchases with server-side prices and balance, rotation and inventory checks.
- Registration and login using bcrypt password hashes and JWT-backed HTTP-only cookies.
- User profile with VP balance, purchase statistics, owned items and favourite agents.
- Dark and light themes, responsive navigation, reduced-motion support and accessible dialogs and controls.

## Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, React Router 8, Vite 8, Tailwind CSS 4, Motion, Lucide React |
| Backend | Node.js 22, Express 5, Mongoose 9, MongoDB |
| Authentication | JSON Web Tokens, bcryptjs, HTTP-only cookies |
| Validation and security | Joi 18, Helmet, CORS, express-rate-limit |
| Testing | Vitest, Testing Library, Supertest, mongodb-memory-server |
| Deployment | Vercel serverless functions and static output |
| Package management | npm workspaces |

## How It Works

The repository is an npm workspace containing separate `client` and `server` packages.

- `client/src/main.jsx` is the browser entry point. It mounts React inside `index.html`, configures the router and wraps the application with theme, toast and authentication providers.
- `client/src/App.jsx` defines the routes and lazily loads each page.
- `client/src/lib/api.js` sends requests to `/api` and includes cookies for authenticated sessions.
- `server/src/server.js` is the local API entry point. It loads environment variables, connects to MongoDB and starts Express.
- `server/src/app.js` creates the Express application and registers JSON parsing, cookies, CORS, Helmet, logging and the API routes.
- `server/src/routes/index.js` defines the health, content, authentication, store and user routes.
- `api/index.js` exports the same Express app for Vercel serverless hosting.
- Static game content comes from server-side JavaScript data modules. Account, VP and inventory data are stored in MongoDB.

The store rotation is generated deterministically for the current UTC day. The API derives the refresh time at midnight UTC, selects four skins and four player cards, and returns the result through `/api/store`.

## Project Structure

```text
.
├── api/
│   └── index.js                 # Vercel serverless Express entry
├── client/
│   ├── public/
│   │   ├── assets/              # Agent, map, weapon, skin and card images
│   │   └── cursors/             # Custom cursor SVG files
│   └── src/
│       ├── components/          # Layout, UI and shared feature components
│       ├── context/             # Authentication, theme and toast providers
│       ├── hooks/               # API resource, countdown and title hooks
│       ├── lib/                 # API client and validation helpers
│       ├── pages/               # Route-level React components
│       ├── App.jsx              # Route definitions
│       ├── main.jsx             # Browser entry point
│       └── index.css            # Tailwind and custom application styles
├── server/
│   ├── src/
│   │   ├── config/              # Environment and MongoDB configuration
│   │   ├── controllers/         # Request handlers
│   │   ├── data/                # Static game catalog data
│   │   ├── middleware/          # Authentication, validation and errors
│   │   ├── models/              # Mongoose user model
│   │   ├── routes/              # Express route definitions
│   │   ├── services/            # Daily store catalog logic
│   │   ├── app.js               # Express app factory
│   │   └── server.js            # Local server entry point
│   └── tests/                   # API integration tests
├── scripts/
│   └── sync-skin-media.mjs      # Refreshes skin video URLs
├── .github/workflows/ci.yml     # CI lint, test and build workflow
├── vercel.json                  # Vercel build and routing configuration
└── package.json                 # Workspaces and root commands
```

## Prerequisites

- Node.js 22 or newer
- npm
- MongoDB, either:
  - A local MongoDB server; or
  - A MongoDB Atlas connection string

The Node.js version is declared in `.nvmrc` and the root `package.json`.

## Local Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-directory>
```

If the project was provided as a folder containing this `README.md`, open that project folder instead of cloning.

### 2. Install dependencies

```bash
npm install
```

This installs dependencies for both npm workspaces.

### 3. Configure the server

Copy the server example environment file:

```bash
cp server/.env.example server/.env
```

On Windows PowerShell, use:

```powershell
Copy-Item server/.env.example server/.env
```

Configure `server/.env`:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/valorant-hub
JWT_SECRET=replace-with-a-long-random-string
JWT_EXPIRES_IN=7d
PORT=5000
CLIENT_ORIGIN=http://localhost:5173
```

Environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | No; default is used | MongoDB connection string |
| `JWT_SECRET` | Yes in production | Signs and verifies JWT session tokens |
| `JWT_EXPIRES_IN` | No; defaults to `7d` | Session lifetime |
| `PORT` | No; defaults to `5000` | Local API port |
| `CLIENT_ORIGIN` | Only for a separate client origin | Comma-separated allowed CORS origins |

Generate a local JWT secret with Node.js:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Use a secret generated for your own environment. Never commit `.env` or real credentials.

The server also provides a development-only fallback JWT secret, but it must not be used in production.

### 4. Configure the client, if needed

The default setup uses Vite's `/api` proxy. No client environment file is required for local development.

The optional `client/.env.example` variables are:

```dotenv
# Leave unset when the API is served from the same origin.
VITE_API_URL=

# Vite proxy target for /api requests.
API_PROXY_TARGET=http://localhost:5000
```

If `VITE_API_URL` is set, it is added before `/api`. For example, use `VITE_API_URL=https://api.example.com` only when the API is hosted on another origin.

### 5. Start the application

```bash
npm run dev
```

This starts the API and Vite client together:

- Client: `http://localhost:5173`
- API: `http://localhost:5000/api`
- Health check: `http://localhost:5000/api/health`

MongoDB is required for authentication and account features. Static game content routes can still respond if the database is unavailable.

## Available Commands

Run commands from the repository root:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the API and client in development mode |
| `npm run build` | Build the React application into `client/dist` |
| `npm start` | Start the API in normal Node.js mode |
| `npm test` | Run client and server test workspaces |
| `npm run lint` | Run configured client lint checks |
| `npm run sync:media` | Refresh skin showcase video URLs from valorant-api.com |

## API Overview

All API routes are prefixed with `/api`. Protected routes require the `vh_session` HTTP-only cookie or, as supported by the authentication middleware, a bearer token.

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | API and MongoDB status |
| `GET` | `/agents` | Roles and agents |
| `GET` | `/agents/:id` | One agent |
| `GET` | `/maps` | Map catalogue |
| `GET` | `/maps/:id` | One map |
| `GET` | `/weapons` | Weapon categories and arsenal data |
| `GET` | `/weapons/:id` | One weapon |
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Sign in |
| `POST` | `/auth/logout` | Sign out |
| `GET` | `/auth/me` | Return the current user or `null` |
| `GET` | `/store` | Current UTC-daily rotation |
| `POST` | `/store/purchases` | Purchase a rotating item |
| `GET` | `/users/me/collection` | Inventory and total VP spent |
| `POST` | `/users/me/daily-reward` | Claim the 500 VP reward |
| `PUT` | `/users/me/favorites/:agentId` | Add an agent to favourites |
| `DELETE` | `/users/me/favorites/:agentId` | Remove an agent from favourites |

API errors use a JSON shape similar to:

```json
{
  "message": "Field-level or human-readable error",
  "code": "VALIDATION_ERROR",
  "details": {}
}
```

## Screenshots

Screenshots are not included in the repository. Suggested captures for documentation are:

1. The landing page and navigation.
2. Agent filtering and ability details.
3. The arsenal and weapon detail modal.
4. The UTC-daily store and wallet.
5. The account profile, favourites and collection.

## Deployment

The included `vercel.json` configures the React build and rewrites:

- `/api/*` to `api/index.js`
- All other routes to `client/dist/index.html`

For Vercel deployment:

1. Import the repository into Vercel.
2. Set `MONGODB_URI` to the production MongoDB connection string.
3. Set `JWT_SECRET` to a unique long random secret.
4. Set `JWT_EXPIRES_IN` if a value other than `7d` is desired.
5. Set `CLIENT_ORIGIN` only if the frontend and API use separate origins.
6. Deploy and check `/api/health`.

The production Vercel configuration requires `JWT_SECRET` to be set; `NODE_ENV=production` triggers this validation in `server/src/config/env.js`.

## Testing and Quality

The repository includes:

- Server integration tests for authentication, content routes, store purchases and rewards.
- Frontend component and utility tests.
- ESLint configuration for the React workspace.
- GitHub Actions CI for linting, tests and a production build.

Run all local checks with:

```bash
npm run lint
npm test
npm run build
```

## Contributing

Contributions are welcome. For a focused change:

1. Fork the repository and create a descriptive branch.
2. Keep changes limited to the relevant client or server area.
3. Add or update tests for behaviour that is being changed.
4. Run lint, tests and the production build before opening a pull request.
5. Describe the problem, implementation and verification steps in the pull request.

Do not commit credentials, local `.env` files or unrelated generated assets.

## License

No license file or license declaration was found in the project. A license should be added before third-party reuse or redistribution is permitted.

## Disclaimer

Valorant Hub is an unofficial educational fan project. It is not endorsed by or affiliated with Riot Games. VALORANT and associated names and assets belong to Riot Games, Inc.
