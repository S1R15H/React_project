# React Jobs (Vite + React + Tailwind)

A simple job listings app built with React, Vite, React Router, Tailwind CSS, and a mock REST API powered by `json-server`.

!DEMO:

https://github.com/user-attachments/assets/ffff1691-add7-44bb-821a-c71f44fc9426

## Prerequisites

- Node.js 18+ (recommended) and npm

## Getting Started

1) Install dependencies

```bash
npm install
```

2) Start the mock API server (json-server)

```bash
npm run server
```

This serves the data from `src/jobs.json` at http://localhost:8000.

3) Start the Vite development server

```bash
npm run dev
```

By default, this runs on http://localhost:8080 (customized in Vite config). Keep both servers running in separate terminals.

Optional:

```bash
# Build for production
npm run build

# Preview the production build locally
npm run preview
```

## Vite Configuration (vite.config.js)

This project uses Vite with the official React plugin and a dev-server proxy for API calls:

- React plugin: `@vitejs/plugin-react` for fast refresh and JSX support.
- Dev server port: `8080`.
- API proxy: Requests to `/api` are proxied to the json-server at `http://localhost:8000`.
	- `rewrite: (path) => path.replace(/^\/api/, '')` removes the `/api` prefix before forwarding.

Practical effect: in your React code, call the API like `/api/jobs` or `/api/jobs/:id`. Vite forwards that to `http://localhost:8000/jobs` during development, avoiding CORS issues.

## Mock API (json-server)

Data lives in `src/jobs.json` using the following resource:

- Collection: `jobs`

Common endpoints (via the Vite proxy in the app):

- GET `/api/jobs` — list jobs
- GET `/api/jobs/:id` — get a job by id
- POST `/api/jobs` — create a job
- PUT `/api/jobs/:id` — update a job
- DELETE `/api/jobs/:id` — delete a job

Note: The proxy only applies when the path starts with `/api`. Be sure to include the leading slash (e.g., `/api/jobs/1`).

## Project Structure (high level)

```
src/
	assets/
	components/
		Card.jsx, Hero.jsx, JobsListings.jsx, ...
	layouts/
		MainLayout.jsx
	pages/
		HomePage.jsx, JobsPage.jsx, JobPage.jsx, AddJobPage.jsx, EditJobPage.jsx, NotFoundPage.jsx
	App.jsx
	main.jsx
	jobs.json  # json-server data source
```

## React Basics Used Here

- Components: Reusable UI pieces in `src/components` and `src/pages`.
- Props: Data passed into components (e.g., `deleteJob`, `addJobSubmit`, `updateJobSubmit`).
- State & Effects: Typical React patterns (not all shown in the snippet) for interactive UIs.
- React Router (v7):
	- Routing is configured with `createBrowserRouter` and `createRoutesFromElements` in `App.jsx`.
	- Nested routes under a main layout (`MainLayout.jsx`).
	- Loaders: Data-loading functions (e.g., `jobLoader`) fetch route data before rendering. Components read data using `useLoaderData()`.
	- Navigation: `Link` for declarative links, `useNavigate()` for programmatic redirects.
- Styling: Tailwind CSS is configured via `tailwind.config.js` and `postcss.config.js` and used via utility classes in JSX.
- Notifications: `react-toastify` is used for simple success toasts (e.g., after deletion).

## How the Data Flow Works

- The UI calls endpoints under `/api/...`.
- Vite dev server proxies those to the local json-server on port 8000.
- Example: `fetch('/api/jobs/1')` becomes `http://localhost:8000/jobs/1` at dev time.

## Troubleshooting

- Edit/Job pages not loading data:
	- Ensure json-server is running (`npm run server`).
	- Ensure API calls include the leading slash and `/api` prefix (e.g., `/api/jobs/:id`).
	- Keep dev server and API server running in separate terminals.
- Port conflicts:
	- If port 8080 (Vite) or 8000 (json-server) is busy, stop the other process or change the port in `vite.config.js` / `package.json` script.

## Scripts (summary)

- `npm install` — install dependencies
- `npm run server` — start json-server on http://localhost:8000
- `npm run dev` — start Vite dev server on http://localhost:8080
- `npm run build` — production build
- `npm run preview` — preview production build locally

