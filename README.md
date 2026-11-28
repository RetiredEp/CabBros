# CabBros

CabBros follows a cab ride from a rider's booking request to a driver's acceptance, trip completion, simulated payment and rating. It pairs a React map interface with a Java 21 Spring Boot API and MySQL. Separate rider and driver dashboards show the same trip from each side.

## Try a ride locally

1. Install JDK 21, Maven, MySQL 8 and Node.js with npm (Node 22.12+ supports the Vite 7 client).
2. Create a local MySQL database named `cabbros` and a development user with schema and data permissions on that database. Hibernate updates tables on startup.
3. In the backend terminal, set `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` and `JWT_SECRET` in the environment. Generate a fresh random signing secret of at least 32 bytes. Override `SPRING_DATASOURCE_URL` if MySQL is outside `localhost:3306`.
4. From the repository root, start the API:

```sh
cd backend
mvn spring-boot:run
```

In a second terminal, from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

Open the Vite URL (normally `http://localhost:5173`). The client services call `http://localhost:8081/api`. When changing ports or hosts, update both the frontend service URLs and the backend CORS origins.

Register a rider in one browser profile and a driver in another. Put the driver online, book a ride as the rider, then open available rides as the driver. Follow the ride through acceptance, start and completion. The payment service records a simulated receipt in MySQL. No money changes hands.

The booking screen looks up locations with OpenStreetMap Nominatim and estimates straight-line distance from their coordinates. It estimates duration at three minutes per kilometre and fare at ₹25 per kilometre. These are estimates rather than road-routing or live-traffic measurements.

## How the pieces fit

```mermaid
sequenceDiagram
    participant R as Rider browser
    participant A as Spring Boot API
    participant DB as MySQL
    participant D as Driver browser
    R->>A: POST /api/users/book
    A->>DB: Save requested ride
    D->>A: GET /api/drivers/rides/requests
    D->>A: POST /api/drivers/rides/accept
    A->>DB: Associate driver and update ride
    D->>A: POST /api/drivers/rides/status
    R->>A: GET /api/users/ride/current
```

To trace the booking in code, start with [Booking.jsx](frontend/src/pages/User/Booking.jsx), where choosing coordinates triggers the estimate. [rideService.js](frontend/src/services/rideService.js) attaches the bearer token and sends the booking. [UserController](backend/src/main/java/com/cabbookingsystem/controller/UserController.java) passes it to the user service. The driver dashboard uses a separate set of calls in that same client service for availability, acceptance and trip status.

| Component | Where to look |
| --- | --- |
| Rider and driver screens, protected routes | [Frontend router](frontend/src/routes/AppRouter.jsx) |
| Requests, authentication and receipt handling | [Client services](frontend/src/services) |
| REST endpoints and service logic | [Spring application](backend/src/main/java/com/cabbookingsystem) |
| Local ports, persistence and JWT lifetime | [Spring configuration](backend/src/main/resources/application.properties) |
| API examples by module | [Endpoint guides](backend/API%20documentation) and [Postman files](backend/DOCS) |

The backend represents a ride as requested, accepted, in progress, completed or cancelled. Spring Security checks bearer tokens, and JPA repositories persist riders, drivers, rides, ratings and payments. Use the controller mappings as the reference when an older example differs.

## Development checks

Run `mvn test` in `backend` with the development database configured. Run `npm run lint` and `npm run build` in `frontend`. Before hosting, replace the checked-in credential defaults, enforce ride ownership on payment operations and restrict API responses to the profile fields the client needs.
