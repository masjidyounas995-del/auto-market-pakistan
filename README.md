# Auto Market Pakistan

A full-stack vehicle marketplace (cars & bikes) for Pakistan — built with Next.js, React, Tailwind CSS, Node.js/Express, MongoDB, and JWT authentication.

## Structure

```
auto-market-pakistan/
  backend/     Express + MongoDB REST API (auth, ads, favorites, admin)
  frontend/    Next.js + Tailwind frontend (pages router)
```

## Features implemented

**Users:** register/login (JWT), post car/bike ad with up to 10 images, full vehicle details (price, city, brand, model, year, mileage, fuel type, transmission, description), WhatsApp contact button, favorites, keyword search, advanced filters (city, brand, price range, year range, fuel type, transmission, sort).

**Admin panel:** dashboard with statistics, manage users (ban/unban/delete), approve/reject/delete ads, feature ads.

**Homepage:** hero with search, trust strip, categories, featured cars, featured bikes, latest ads, CTA banner — fully responsive.

**SEO:** per-page meta tags, dynamic `sitemap.xml`, `robots.txt`, server-side rendering for homepage and ad detail pages.

## Getting started

### 1. Backend

```bash
cd backend
cp .env.example .env      # edit MONGO_URI, JWT_SECRET, ADMIN_EMAIL/PASSWORD
npm install
npm run dev                # starts on http://localhost:5000
npm run seed:admin         # creates the admin account from .env
```

Requires a running MongoDB instance (local or Atlas) — set `MONGO_URI` accordingly.

### 2. Frontend

```bash
cd frontend
cp .env.local.example .env.local   # set NEXT_PUBLIC_API_URL
npm install
npm run dev                 # starts on http://localhost:3000
```

### 3. Login as admin

Use the email/password from `backend/.env` (`ADMIN_EMAIL` / `ADMIN_PASSWORD`) after running `npm run seed:admin`, then visit `/admin`.

## Notes & next steps for production

- Uploaded images are stored on local disk (`backend/uploads`) — swap to S3/Cloudinary for production/multi-server deployments.
- Add email verification and password-reset flows if needed.
- Add pagination/infinite-scroll tuning and a CDN for images for best performance at scale.
- Set strong `JWT_SECRET` and run the API behind HTTPS in production.
- Update `NEXT_PUBLIC_SITE_URL` in the frontend for the sitemap to reflect your real domain.
