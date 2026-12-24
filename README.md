# Laptop Store Full-Stack

Full-stack laptop e-commerce demo built with Next.js, Express, and MySQL.

## Project structure

- `frontend/` — Next.js application
- `backend/` — Express API and MySQL schema

## Run locally

1. Create a MySQL database and import `backend/shop_laptop.sql`.
2. Copy `backend/.env.example` to `backend/.env` and set your database values.
3. In `backend/`, run `npm ci` and then `npm run dev`.
4. Copy `frontend/.env.example` to `frontend/.env.local`.
5. In `frontend/`, run `npm ci` and then `npm run dev`.
6. Open `http://localhost:3000`.

The backend runs at `http://localhost:5000` by default. Email verification and password reset need SMTP settings; they are optional for a basic local preview.

## Deployment configuration

Deploy the backend and frontend as separate services and provision a MySQL database. Import `backend/shop_laptop.sql` into that database.

Set the backend environment variables from `backend/.env.example` in the backend hosting dashboard, including `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and a unique `JWT_SECRET`.

Set `FRONTEND_URL` to the public frontend URL after it has been created. Additional frontend origins may be comma-separated.

Set `NEXT_PUBLIC_API_URL` in the frontend hosting dashboard to the public backend URL (for example, `https://your-backend.example.com`). The frontend proxies `/api/*` and `/uploads/*` to that backend. Set it before building the frontend.

Never commit real `.env` files or put database credentials in frontend environment variables. The email features remain unavailable until SMTP settings are configured.
