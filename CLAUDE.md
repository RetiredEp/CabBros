# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

CabBros is a cab-booking demo: a React 19 + Vite 7 SPA (`frontend/`) talking to a Java 21 / Spring Boot 3.5 REST API (`backend/`) backed by MySQL 8. A rider books a ride, a driver accepts/starts/completes it, then a simulated payment and a rating are recorded.

## Commands

Backend (run from `backend/`; requires a running MySQL with a `cabbros` database — Hibernate `ddl-auto=update` creates tables):

```sh
mvn spring-boot:run                       # API on http://localhost:8081
mvn test                                  # needs the DB reachable (only a context-load test exists)
mvn test -Dtest=CabBookingSystemApplicationTests   # single test class
```

There is no `mvnw` script checked in (only `.mvn/wrapper` properties), so use a system `mvn`. Credentials can be overridden via env vars `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `JWT_SECRET` (Spring relaxed binding over `application.properties` defaults).

Frontend (run from `frontend/`; Node 22.12+):

```sh
npm ci
npm run dev      # Vite on http://localhost:5173
npm run lint
npm run build
```

There is no frontend test runner configured (CONTRIBUTING.md's `npm run test` does not exist).

## Architecture

### Backend (`com.cabbookingsystem`)
Layered: `controller` → `service` (interfaces) → `service/impl` → `repository` (Spring Data JPA) → `entity`. Request bodies are DTOs in `dto/`; Lombok is used throughout.

- Controllers are grouped by actor/module: `/api/users` (rider actions incl. booking and current ride), `/api/drivers` (availability, ride requests, accept, status updates), `/api/rides`, `/api/payment`, `/api/ratings`, plus a health endpoint under `/api`. The controller mappings are the source of truth; docs in `backend/API documentation/` and `backend/DOCS/` (Postman collection) may lag.
- Ride lifecycle is `RideStatus`: `REQUESTED → ACCEPTED → IN_PROGRESS → COMPLETED` (or `CANCELLED`).
- **Auth**: stateless JWT (jjwt 0.11). Riders (`User`) and drivers (`Driver`) are separate entities/tables but share one login identity space: `CustomUserDetailsService` looks up the email in users first, then drivers, granting `ROLE_<role>`. `JwtUtil` puts a `role` claim in the token; `JwtAuthenticationFilter` validates bearer tokens. Public endpoints are whitelisted in `config/SecurityConfig.java`; everything else requires authentication. Method security (`@PreAuthorize`) is enabled.
- CORS origins/methods come from `cors.*` keys in `application.properties`.

### Frontend (`frontend/src`)
- Routing lives in `routes/AppRouter.jsx` (the `router.jsx` file is not the active router). Routes are split into `/user/*` and `/driver/*`, each wrapped in `ProtectedRoute` with `allowedRoles` (`USER` / `DRIVER`).
- Auth state is just `token` and `role` in `localStorage` (`utils/auth.js`). Each file in `services/` creates its own axios instance with a hardcoded `API_BASE_URL = 'http://localhost:8081/api'`, a request interceptor adding the bearer token, and (in some) a 401 interceptor that clears storage and redirects to `/login`. Changing the API host/port means editing every service file **and** the backend CORS origins.
- Booking (`pages/User/Booking.jsx`) uses Leaflet/react-leaflet and OpenStreetMap Nominatim for geocoding; distance is straight-line, duration ≈ 3 min/km, fare = ₹25/km, computed client-side.
- Rider and driver `CurrentRide` pages are intentionally structured the same way. Files suffixed `_backup.jsx` / `_new.jsx` in `pages/` are not routed; edit the unsuffixed file.

## Conventions

- Commit messages follow `type(scope): description` (`feat`, `fix`, `docs`, `refactor`, `chore`, …).
- Known gaps noted in the README: checked-in credential defaults, payment endpoints don't enforce ride ownership, and API responses expose more profile fields than needed.
