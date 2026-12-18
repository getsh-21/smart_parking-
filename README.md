# Smart Parking

A secure parking reservation and digital payment management system. Drivers find and reserve a parking space, pay online and enter with a QR code. Attendants record sessions and cash payments on site. Supervisors, administrators, finance staff, treasury staff and auditors manage locations, tariffs, approvals, deposits, refunds and reports through a web dashboard.

> Internship project developed at iDATA Technologies. Online payments run in **test mode** only.

## Features

- **Accounts and security:** registration with SMS one-time password, login, refresh tokens, password reset, optional multi-factor authentication, account lockout and rate limiting.
- **Role-based access control:** 8 roles and 38 permissions; attendant and supervisor accounts are bound to registered devices.
- **Parking catalog:** areas, zones, parking locations, bays, opening hours, closures, vehicle categories and nearby search with PostGIS.
- **Tariffs:** proposal and approval workflow; approved tariff versions cannot be changed.
- **Reservations:** booking with payment deadline, expiry and QR code check-in.
- **Parking sessions:** attendant check-in and check-out with fee calculation.
- **Payments:** online payment with the Chapa gateway (verified on the server) and cash payments.
- **Cash control:** shifts, deposits and refunds with approval.
- **Reports and audit:** management reports and an append-only audit log.
- **API documentation:** 138 operations documented with Swagger (OpenAPI).

## Technology Stack

| Part | Technology |
|---|---|
| Back-end | NestJS (TypeScript), REST API under `/api/v1` |
| Database | PostgreSQL 16 with PostGIS and pgcrypto, TypeORM migrations |
| Dashboard | Next.js (React) |
| Mobile app | Flutter (Android, iOS and web testing) |
| Payments | Chapa (test mode) |
| SMS | Africa's Talking, console provider for development |
| Testing | Postman, automated checks, k6 |

## Architecture

```
  Drivers / Attendants            Staff, Finance, Admins, Auditors
          |                                    |
   Flutter mobile app                  Next.js dashboard
          |                                    |
          +----------------+-------------------+
                           |  HTTPS / JSON  (/api/v1)
                 +---------v-----------+
                 |  NestJS REST API    |
                 |  rate limit - JWT - |
                 |  roles - device     |
                 |  Identity | Catalog | Tariffs | Reservations |
                 |  Payments | Reports and Audit               |
                 +----+--------------+--------------+----------+
                      |              |              |
               PostgreSQL 16     Chapa          SMS provider
               + PostGIS        (payments)
```

## Repository Structure

```
smart-parking/
  backend/     NestJS API, migrations, tests and scripts
  dashboard/   Next.js administration dashboard
  mobile/      Flutter application
```

## Getting Started

### Prerequisites

- Node.js (current long-term support version) and npm
- PostgreSQL 16 with the PostGIS and pgcrypto extensions
- Flutter SDK and Android SDK (for the mobile app)
- Optional: Postman and k6

### 1. Database

Create an empty database and enable the extensions:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

### 2. Back-end

```bash
cd backend
npm install
cp .env.example .env      # then edit .env (see Environment Settings)
npm run build
# run the database migrations (check the exact script name in backend/package.json)
npm run start:dev
```

The API listens on `http://localhost:3000/api/v1`. Always start the back-end first.

### 3. Dashboard

```bash
cd dashboard
npm install
# create .env.local with: NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1
npm run dev -- -p 3001
```

Open `http://localhost:3001`.

### 4. Mobile app

```bash
cd mobile
flutter pub get
flutter run -d chrome --web-port=5000     # quick test in a browser
```

To install on a physical Android phone:

```bash
flutter build apk --debug
adb install -r build/app/outputs/flutter-apk/app-debug.apk
adb reverse tcp:3000 tcp:3000             # repeat after each reconnect
```

## Environment Settings

Settings are read from the `.env` file. Never commit this file or its values.

| Group | Settings |
|---|---|
| General | `NODE_ENV`, `SWAGGER_ENABLED` |
| Database | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` |
| Tokens and codes | `JWT_ACCESS_SECRET`, `JWT_MFA_SECRET`, `OTP_HMAC_SECRET`, `OTP_MAX_ATTEMPTS` |
| Login protection | `LOGIN_MAX_FAILED_ATTEMPTS`, `LOGIN_LOCK_MINUTES`, `MFA_REQUIRED` (outside production only) |
| Rate limiting | `THROTTLE_TTL_MS`, `THROTTLE_LIMIT` |
| SMS | `SMS_PROVIDER`, `AT_USERNAME`, `AT_API_KEY`, `AT_SENDER_ID`, `AT_SANDBOX` |
| Payments | `CHAPA_SECRET_KEY` (test key only) |

## API Documentation

When `SWAGGER_ENABLED` is not `false`, the interactive documentation is available at `http://localhost:3000/api/docs` and the OpenAPI file at `http://localhost:3000/api/docs-json`.

## Roles and Permissions

| Role | Permissions | Typical duties |
|---|---|---|
| DRIVER | own data only | Search, reserve, pay, view history |
| ATTENDANT | 6 | Check vehicles in and out, take cash, manage own shift |
| SUPERVISOR | 7 | Oversee attendants and site activity |
| ADMIN | 22 | Manage locations, tariff proposals, users and reports |
| SUPER_ADMIN | 35 | Broadest administration |
| FINANCE_APPROVER | 5 | Approve tariffs, refunds and reviews |
| TREASURY | 5 | Receive and reconcile deposits |
| AUDITOR | 4 | Read-only access to logs and reports |

## Security

- Passwords hashed with Argon2id; no plain-text storage.
- Access tokens last 15 minutes; refresh tokens last 30 days and are stored only as hashes; absolute session limit of 90 days.
- Six-digit one-time passwords that expire after 5 minutes, with attempt and resend limits.
- Account lockout for 15 minutes after 5 failed logins; rate limiting on public routes.
- Role and permission checks on every route; device binding for attendants and supervisors.
- Input validation with DTO classes; one standard error format.
- Database triggers keep the audit log append-only and protect approved tariffs and cash records.
- Payments are verified on the server before any record changes.

## Testing

- **Manual and functional:** Postman collection and automated checks.
- **Load tests (k6):** all requests succeeded; 95th percentile response time was 26.10 ms with 100 users and 23.05 ms with 300 users (read operations, single computer).

## Production Mode (local)

```bash
# .env: NODE_ENV=production, SWAGGER_ENABLED=false, THROTTLE_TTL_MS=60000, THROTTLE_LIMIT=100
npm run build
npm run start:prod
```

## Status and Limitations

- Payments use Chapa test keys only.
- Multi-factor authentication is implemented but not required for any role yet.
- Load tests covered read operations only.
- Not deployed to a public server; HTTPS is required before deployment.

## Documentation

Technical documentation prepared for INSA certification: API request and response collection, software requirements specification, software design document, low-level design and test credentials.

## Author

[Your full name] - [your email or GitHub profile]

## License

[Choose a license, for example MIT, or write "All rights reserved"]
