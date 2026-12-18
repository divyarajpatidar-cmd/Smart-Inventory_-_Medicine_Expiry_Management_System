# Smart Inventory – Medicine Expiry Management System (MediStock)

An inventory system for small pharmacies and medical stores. It tracks medicines and their batches, reduces stock automatically on every sale, warns about low stock and upcoming expiry, and refuses to sell expired medicines. Staff log in with role-based access, and the owner can approve new accounts and review every sale.

The backend is a Spring Boot REST API secured with JWT. The frontend is a React (Vite) dashboard that talks to it.

## Features

**Authentication and users**
- Login with JWT (stateless, 60-minute tokens), passwords stored as BCrypt hashes.
- Three roles: `ADMIN`, `PHARMACIST`, `CASHIER`.
- Self-registration with a requested role (Pharmacist or Cashier). New accounts stay **disabled** until an admin approves them. `ADMIN` can never be self-selected.
- Admin user management: list users, create users with any role, change a role, enable or disable an account. An admin cannot change their own role or disable themselves.

**Medicines and batches**
- Add a medicine together with its first batch (batch number, quantity, expiry date).
- Update medicine details (name, manufacturer, category, price, reorder level).
- Add new batches when stock arrives, and correct existing batches.
- Search with pagination. Duplicate medicines and duplicate batch numbers are rejected.
- Available quantity counts only unexpired batches.

**Sales**
- Record a multi-medicine sale in one request.
- Stock is deducted automatically, **earliest expiry first (FEFO)**, and a sale can span several batches.
- Expired stock cannot be sold, and selling more than the usable stock is blocked. The whole sale rolls back on any failure.
- Batch rows are locked during a sale, so two simultaneous sales cannot use the same stock.
- The price at the time of sale is stored on each sale line.
- Sales history with date filter and pagination. It shows the medicines in each sale and who sold it (name and role). Admins and pharmacists see all sales, cashiers see only their own.

**Alerts and reports**
- Low-stock list: usable quantity at or below the reorder level.
- Expiring list: batches with stock expiring within a chosen number of days.
- Daily sales report: number of sales, units sold, revenue and a medicine-wise breakdown.

**Engineering**
- Global exception handling with one JSON error format and meaningful status codes.
- Bean Validation on all request bodies.
- Layered structure: controller, service, repository, DTOs and mappers.
- Configurable business time zone for "today" and daily reports.
- Optional Docker Compose setup (nginx + Spring Boot).

## Roles and permissions

| Capability | ADMIN | PHARMACIST | CASHIER |
|---|:---:|:---:|:---:|
| View medicines, low-stock and expiring lists | ✔ | ✔ | ✔ |
| Add / update medicines and batches | ✔ | ✔ | ✖ |
| Record sales | ✔ | ✔ | ✔ |
| View sales history | All sales | All sales | Own sales only |
| Daily sales report | ✔ | ✔ | ✖ |
| Manage users (create, approve, change roles) | ✔ | ✖ | ✖ |

Permissions are enforced on the backend. The frontend also hides what a role cannot use, but that is only a convenience.

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4.2, Spring Data JPA / Hibernate, Spring Security (OAuth2 Resource Server for JWT), Bean Validation, Lombok, Maven |
| Database | PostgreSQL (Supabase or local) |
| Frontend | React 19, Vite, React Router, Axios, lucide-react |
| Deployment (optional) | Docker, Docker Compose, nginx |

## Project structure

```text
.
├── backend/Smart-Inventory-Management/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/Smart_Inventory_Management/
│       │   ├── config/        Security, JWT, CORS, clock, admin seeder
│       │   ├── controller/    Auth, Medicine, Sale, Report, User
│       │   ├── dto/           Request and response records
│       │   ├── entity/        Admin, Medicine, Batch, Sale, SaleDetail, Role
│       │   ├── exception/     Global handler and custom exceptions
│       │   ├── mapper/        Entity to DTO mapping
│       │   ├── repository/    Spring Data JPA repositories
│       │   └── service/       Business logic
│       └── resources/application.properties
├── frontend/
│   └── src/
│       ├── components/        Modals, Sidebar, Header, route guards ...
│       ├── layouts/           AppLayout
│       ├── pages/             Dashboard, Medicines, Inventory, Sales, Alerts,
│       │                      Reports, Users, Login, Register ...
│       └── services/          api.js (Axios client), session.js
└── README.md
```

## Database

Five tables: `admin` (users and roles), `medicine`, `batch`, `sale` and `sale_detail`.

- A medicine has many batches, because each delivery has its own expiry date.
- A sale has many sale lines, and each line points to the batch it was taken from.
- `batch` is unique on `(medicine_id, batch_number)`, and quantities cannot be negative.

## Running locally

### Prerequisites
JDK 21, Maven (or the included wrapper), Node.js and npm, and a PostgreSQL database.

### Backend

Set the configuration as environment variables. Never commit real credentials.

| Variable | Purpose |
|---|---|
| `DB_URL` | JDBC URL, for example `jdbc:postgresql://localhost:5432/pharmacy_db` |
| `DB_USERNAME` / `DB_PASSWORD` | Database login |
| `JWT_SECRET` | Signing key, at least 32 characters |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | First admin, created on startup if missing |
| `APP_TIME_ZONE` | Business time zone, default `Asia/Kolkata` |
| `APP_CORS_ALLOWED_ORIGIN` | Frontend address, default `http://localhost:5173` |

```bash
cd backend/Smart-Inventory-Management

# Windows
mvnw.cmd spring-boot:run

# macOS / Linux
./mvnw spring-boot:run
```

The API starts on **http://localhost:8085**. Hibernate creates and updates the tables (`spring.jpa.hibernate.ddl-auto=update`). If you manage the schema with Flyway instead, add the Flyway dependencies and set `ddl-auto=validate`.

**Supabase note:** use the *session pooler* connection details from the dashboard, and keep the pool small (`spring.datasource.hikari.maximum-pool-size=5`). Only one copy of the app should run at a time on the free tier.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Opens on **http://localhost:5173**. The API address defaults to `http://localhost:8085`. Override it with `VITE_API_BASE_URL` if needed.

### First login
Log in with the admin credentials from `ADMIN_USERNAME` and `ADMIN_PASSWORD` (defaults for development only: `admin` / `admin123`). Change them before any real use.

## API reference

All endpoints except login and register need the header `Authorization: Bearer <token>`.

| Method | Endpoint | Roles | Purpose |
|---|---|---|---|
| POST | `/api/auth/login` | Public | Log in, returns token, name and role |
| POST | `/api/auth/register` | Public | Sign up with a requested role, pending approval |
| GET | `/api/users` | Admin | List users |
| POST | `/api/users` | Admin | Create a user with a role |
| PUT | `/api/users/{id}` | Admin | Change role, enable or disable |
| POST | `/api/medicines` | Admin, Pharmacist | Add a medicine with its first batch |
| GET | `/api/medicines` | All | List and search (paginated) |
| GET | `/api/medicines/{id}` | All | Medicine with its batches |
| PUT | `/api/medicines/{id}` | Admin, Pharmacist | Update medicine details |
| POST | `/api/medicines/{id}/batches` | Admin, Pharmacist | Add a batch |
| PUT | `/api/medicines/{id}/batches/{batchId}` | Admin, Pharmacist | Correct a batch |
| GET | `/api/medicines/low-stock` | All | Medicines at or below reorder level |
| GET | `/api/medicines/expiring?days=30` | All | Batches expiring soon |
| POST | `/api/sales` | All | Record a sale |
| GET | `/api/sales?from=&to=&page=&size=` | All | Sales history (cashiers see their own) |
| GET | `/api/reports/daily-sales?date=YYYY-MM-DD` | Admin, Pharmacist | Daily sales report |

### How a sale works
1. The request lists medicines and quantities. Repeated medicines are merged.
2. For each medicine, the usable batches (unexpired, with stock) are locked, earliest expiry first.
3. If only expired stock exists, the API returns 422. If usable stock is short, it returns 409.
4. Stock is deducted batch by batch. Each batch used becomes a sale line with the current unit price.
5. Everything happens in one transaction, so a failure leaves stock unchanged.

### Error format

```json
{
  "timestamp": "2026-12-18T07:30:00Z",
  "status": 409,
  "error": "INSUFFICIENT_STOCK",
  "message": "Only 5 units of Paracetamol 500 mg available",
  "path": "/api/sales",
  "fieldErrors": {}
}
```

| Status | Meaning |
|---|---|
| 400 | Validation failed or bad input |
| 401 | Missing, invalid or expired token, or wrong login |
| 403 | Role not allowed, or account not yet approved |
| 404 | Record not found |
| 409 | Duplicate record, insufficient stock or a blocked operation |
| 422 | Only expired stock available, or an expired batch was entered |
| 500 | Unexpected error (details are logged, not returned) |

## Docker (optional)

The repository can run as two containers: nginx serving the React build and forwarding `/api` to Spring Boot. The database stays on Supabase or any external PostgreSQL.

1. Copy `.env.example` to `.env` and fill in the values from the table above. `.env` must stay out of Git.
2. Set `SERVER_PORT=8080` for the backend container, and set `PUBLIC_URL` to the address you open in the browser.
3. Build the frontend with `VITE_API_BASE_URL=/` so requests go through nginx.
4. Start everything:

```bash
docker compose up -d --build
```

Then open **http://localhost**. Add HTTPS in front before exposing it to the internet.

## Testing
A Postman collection covering the API (login, medicines, alerts, sales, reports and expired-stock blocking) can be imported and run with the Collection Runner. Set `baseUrl` to `http://localhost:8085`. It was written for the admin user, so role-specific checks should be added for pharmacist and cashier accounts.

## Security notes
- Rotate any password that was ever committed or shared, and keep secrets in environment variables.
- Use a strong random `JWT_SECRET` and replace the default admin password.
- Tokens carry the role, so a role change or account disable takes effect when the user's current token expires (up to 60 minutes).
- Self-registration has no email verification or rate limiting. Admin approval is the only gate.
- Set `APP_CORS_ALLOWED_ORIGIN` to the real frontend address in production.

## Known limitations
- No endpoints to delete medicines, batches or users. Medicines are deactivated, not removed.
- No purchase orders, suppliers, returns or invoice printing yet.
- No refresh tokens, so users log in again after the token expires.

## Planned improvements
- Supplier purchase orders and goods received notes.
- Barcode scanning at billing and printable invoices.
- Email or WhatsApp alerts for low stock and near-expiry medicines.
- AI-assisted features with Spring AI: an inventory question-and-answer assistant, supplier bill scanning and reorder suggestions.

## License
No license file is included. Unless one is added, reuse and redistribution are not granted.
