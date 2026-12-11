# Deployment Guide for TaskFlow

This guide will walk you through deploying the **TaskFlow** application.
- **Backend**: Deployed to [Render.com](https://render.com)
- **Frontend**: Deployed to [Vercel](https://vercel.com)

## Current Deployments

| Service | URL |
| --- | --- |
| Frontend (Vercel) | https://cloudy-wind.vercel.app |
| Backend (Render) | https://taskflow-backend.onrender.com |

> The Vercel project is still named `cloudy-wind`, so its working production domain is `cloudy-wind.vercel.app`. To use a `taskflow-*` URL, rename the project and update the backend's `FRONTEND_URL` — see [Renaming the Vercel project](#renaming-the-vercel-project).

## Prerequisites

1.  **GitHub Repository**: Ensure your project is pushed to a GitHub repository.
2.  **Render Account**: Sign up at [render.com](https://render.com).
3.  **Vercel Account**: Sign up at [vercel.com](https://vercel.com).

---

## Part 1: Deploy Backend to Render

1.  **Log in to Render** and go to your Dashboard.
2.  Click **New +** and select **Web Service**.
3.  **Connect your GitHub repository**:
    - Find your `taskflow` repository and click **Connect**.
4.  **Configure the Service**:
    - **Name**: `taskflow-backend` (or your preferred name)
    - **Region**: Choose a region close to you (e.g., Oregon, Frankfurt).
    - **Branch**: `main` (or your default branch).
    - **Root Directory**: `backend` (Important! This tells Render where the backend code lives).
    - **Runtime**: `Node`
    - **Build Command**: `npm install --production=false && npm run build` (Important! The `--production=false` flag ensures TypeScript and type definitions are installed for the build).
    - **Start Command**: `npm start` (Render might auto-detect this).
5.  **Environment Variables**:
    - Scroll down to the **Environment Variables** section.
    - Add the following keys and values (copy them from your local `backend/.env` file):
        - `MONGODB_URI`: Your MongoDB connection string (must be named exactly `MONGODB_URI`).
        - `JWT_SECRET`: Your secret key for JWT.
        - `JWT_REFRESH_SECRET`: Your refresh-token secret.
        - `JWT_EXPIRE`: Access-token lifetime (e.g., `1h`).
        - `JWT_REFRESH_EXPIRE`: Refresh-token lifetime (e.g., `7d`).
        - `NODE_ENV`: `production`
        - `PORT`: `10000` (Render uses this port by default, but good to be explicit).
        - `FRONTEND_URL`: Your **exact** Vercel production URL, with no trailing slash (currently `https://cloudy-wind.vercel.app`; if you rename the project or use a custom domain, update this to the new URL). Copy it from the Vercel project's **Domains** tab.
6.  **Create Web Service**:
    - Click **Create Web Service**.
    - Wait for the deployment to finish. You should see "Live" in the status.
    - **Copy the Backend URL**: It will look like `https://taskflow-backend.onrender.com`. You will need this for the frontend.

---

## Part 2: Deploy Frontend to Vercel

1.  **Log in to Vercel** and go to your Dashboard.
2.  Click **Add New...** -> **Project**.
3.  **Import Git Repository**:
    - Find your `taskflow` repository and click **Import**.
4.  **Configure Project**:
    - **Project Name**: `cloudy-wind` (existing project) or a new unique name such as `taskflow-zahid` for a fresh import.
    - **Framework Preset**: `Next.js` (Vercel should auto-detect this).
    - **Root Directory**: Click **Edit** and select `frontend`. **This is required** — without it, Vercel tries to build the repo root and the deployment fails.

    > **About the `.vercel.app` domain:** Vercel subdomains are global and first-come, first-served across all accounts. Common names like `taskflow.vercel.app`, `taskflow-frontend.vercel.app`, and `taskflow-platform.vercel.app` are already taken by other projects, so you **cannot** add them to your project. Your current project (`cloudy-wind`) serves `https://cloudy-wind.vercel.app`. If you rename it, confirm the exact new URL in Project → **Domains** — Vercel may append a hash if the name is taken. You can also attach a custom domain you own.
5.  **Environment Variables**:
    - Expand the **Environment Variables** section.
    - Add the following variable:
        - `NEXT_PUBLIC_API_URL`: Paste the **Backend URL** you copied from Render (e.g., `https://taskflow-backend.onrender.com/api`). **Important**: Make sure to append `/api` if your backend routes are prefixed with it (which they are in `server.ts`).
6.  **Deploy**:
    - Click **Deploy**.
    - Vercel will build and deploy your frontend.
7.  **Verify**:
    - Once deployed, visit the exact domain shown in Project → **Domains** (currently `https://cloudy-wind.vercel.app`).
    - Test logging in or signing up to ensure the frontend can talk to the backend.

---

## Renaming the Vercel project

The Vercel project is independent of the GitHub repository name; renaming the repo does **not** change it.

1.  **Vercel → Project → Settings → General → Project Name** → enter a unique slug (e.g. `taskflow-zahid`) → **Save**.
2.  **Deployments → Redeploy** the latest production deployment so the new alias is active.
3.  Open **Settings → Domains** and copy the exact new production URL.
4.  **Render → `taskflow-backend` → Environment → `FRONTEND_URL`** → set it to the new URL (no trailing slash) → save and redeploy the backend. If you skip this, the browser will get CORS errors when calling the API.
5.  **Vercel → Project → Settings → Environment Variables** → confirm `NEXT_PUBLIC_API_URL` is still `https://taskflow-backend.onrender.com/api`.

Vercel may keep the old `cloudy-wind.vercel.app` alias active for a while; once the new domain works, you can remove the old one under **Domains**.

---

## Troubleshooting

-   **"Cannot add `<name>.vercel.app` since it's already assigned to another project"**: This is expected. `*.vercel.app` domains are global across Vercel and can only belong to one project. Don't try to claim a specific one — use the production domain Vercel assigned to your project (Project → **Domains**), or connect a custom domain you own. If the domain belongs to an old project of yours, remove it from that project first; if that project was deleted, contact [Vercel support](https://vercel.com/help) to release it.
-   **`404 DEPLOYMENT_NOT_FOUND` on a `.vercel.app` URL**: The hostname has no deployment attached. Open Project → **Domains** and use the exact domain listed there. If the project has no **Ready** deployment, set **Root Directory** to `frontend` and redeploy.
-   **Wrong environment variable name**: The backend reads `MONGODB_URI` (not `MONGO_URI`). A typo here makes the server fail to connect to the database on startup.
-   **CORS Issues**: If you see CORS errors in the browser console, you might need to update the `cors` configuration in `backend/src/server.ts` to allow your new Vercel domain.
    -   *Quick Fix*: Set `origin: "*"` in your backend `cors` options temporarily, or add your Vercel domain to the allowed origins list and redeploy the backend.
-   **Database Connection**: If the backend fails to start, double-check your `MONGODB_URI` in Render environment variables. Ensure your MongoDB Atlas IP whitelist allows access from anywhere (0.0.0.0/0) or specifically from Render's IPs (which can change).
