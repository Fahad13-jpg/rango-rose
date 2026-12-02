# Rango Rose

A product website built with Next.js, React, TypeScript, and Tailwind CSS. The project also includes Django REST API endpoints for product data, contact messages, and newsletter subscriptions.

The CV describes a scroll-driven hero, catalogue preview, mobile navigation, and deployment on Vercel.

- Live website: https://rango-rose-3zz3.vercel.app/
- Repository: https://github.com/Fahad13-jpg/rango-rose

## Project layout

- app/, components/, and public/ contain the Next.js storefront.
- backend/ contains a separate Django REST API.
- BACKEND-SETUP.md and backend/README.md document backend deployment.

## Frontend setup

From the repository root, install the locked dependencies and start the Next.js development server:

~~~bash
npm ci
npm run dev
~~~

The development server uses http://localhost:3000. The verified package scripts also include npm run build, npm start, and npm run lint.

## Configuration

The frontend README documents NEXT_PUBLIC_API_URL for the deployed Django API and API_URL as a server-side override. The backend .env.example lists DEBUG, SECRET_KEY, DATABASE_URL, ALLOWED_HOSTS, CORS_ALLOWED_ORIGINS, and CSRF_TRUSTED_ORIGINS. Keep credential values out of documentation.
