# 🏨 Hotel Booking Management (HBMC)

A console (CLI) hotel booking application in plain Java 25 with PostgreSQL accessed directly over JDBC — no Spring, no ORM. Clients register, search available rooms with dynamic pricing, book, update, and cancel reservations with tiered refunds and VAT invoices; an admin manages rooms and views a KPI report. The codebase is layered (model / DTO / service / repository / policy) with hand-written SQL, explicit transactions, and a Docker Compose setup for the app plus database.

---

## 📋 Table of Contents

-   [Overview](#overview)
-   [Key Features](#key-features)
-   [Technologies Used](#technologies-used)
-   [Project Structure](#project-structure)
-   [Installation](#installation)
-   [Database](#database)
-   [Business Rules](#business-rules)
-   [Performance Criteria](#performance-criteria)
-   [Scope & Limitations](#scope--limitations)
-   [Author](#author)
-   [License](#license)

---

## <div id="overview">🎯 Overview</div>

HBMC is a **terminal application**: after login, the user gets a role-based menu (client or admin) and every operation runs against a real PostgreSQL database. On first start the app creates the database (if missing), creates its tables, and seeds an admin account plus five demo rooms, so it is usable immediately.

**Main objectives:**

-   Practice layered architecture in plain Java: CLI (`Main`) → services → repository interfaces → JDBC implementations.
-   Implement real booking logic — availability with date-overlap checks, capacity and maintenance rules, ownership checks on reservations.
-   Keep money correct with `BigDecimal`: dynamic pricing, 20% TVA (VAT) invoices, and tiered cancellation refunds.
-   Make multi-table writes atomic with explicit JDBC transactions (commit/rollback) for booking, update, and cancellation.
-   Run the whole stack reproducibly with Docker Compose, with the database password passed as a Docker secret rather than a plain environment variable.

---

## <div id="key-features">🛠 Key Features</div>

**1. Authentication & Roles**

-   Register as a client (full name, email, password ≥ 6 characters, phone) with input validation and duplicate-email rejection.
-   Login with email/password; passwords are stored as a salted SHA-256 hash (per-user random salt via `SecureRandom`, hashed with Apache Commons Codec).
-   Role-based menus: `ADMIN` gets the admin menu, everyone else the client menu; admin-only report/reservation views re-check the role in code.

**2. Client Menu**

-   Search available rooms for a date range — rooms under maintenance and rooms with an overlapping non-cancelled reservation are excluded — with one optional filter at a time: room type, minimum capacity, or maximum price per night. Each match shows its estimated total price (HT, before tax).
-   Book a room by room number: quote shown first, then payment method (`CREDIT_CARD` or `CASH`), then a generated reservation code (`RES-yyyyMMdd-HHmmssSS`).
-   List my reservations (newest first) with status and total.
-   Update a reservation's dates and guest count by reservation code; price, payment, and invoice are recalculated.
-   Cancel a reservation and see the cancellation type and refund amount.
-   View the invoice for a reservation: HT, TVA (20%), and TTC, with payment method/status/date.

**3. Admin Menu**

-   Create rooms (unique room number, type `SINGLE`/`DOUBLE`/`SUITE`, capacity, price per night).
-   Update a room's status (`AVAILABLE`/`MAINTENANCE`) or price per night.
-   List all rooms and all reservations (with client and room details).
-   KPI report: total revenue, average booking value, occupancy rate, total/cancelled reservation counts, and the top 5 most-booked rooms.

**4. Booking Integrity**

-   Validation on every write: check-in before check-out, positive guest count, guests within room capacity, room not under maintenance, no overlapping reservation (excluding itself when updating).
-   Clients can only view, update, or cancel their own reservations; cancelled reservations cannot be modified again.
-   Booking, update, and cancellation each run in a single transaction across `reservations`, `payments`, `invoices` (and `canceled_reservations`), rolling back on failure so partial records are not left behind.
-   Domain failures use dedicated exceptions (`RoomNotAvailableException`, `RoomCapacityExceededException`, `UnauthorizedReservationAccessException`, …) and are reported in the CLI without crashing it.

**5. Pricing & Refund Policies (Strategy Pattern)**

-   `PricingStrategy`/`StandardPricingStrategy`: per-night seasonal and weekend multipliers, long-stay discounts, and early-bird/last-minute adjustments (see [Business Rules](#business-rules)).
-   `RefundPolicy`/`StandardRefundPolicy`: refund percentage depends on how many days before check-in the cancellation happens.
-   Both are interfaces injected into the services, so a different policy can replace the standard one without touching booking logic.

---

## <div id="technologies-used">💻 Technologies Used</div>

-   **Java 25**: Language level set in `pom.xml`; records, switch expressions, streams, `java.time`
-   **PostgreSQL 18.6** (Docker image): Relational storage; schema created by the app itself
-   **JDBC** (PostgreSQL driver 42.7.13): Hand-written SQL with `PreparedStatement`s behind repository interfaces — no ORM
-   **Apache Commons Codec 1.22.1**: SHA-256 password hashing (`DigestUtils`)
-   **JetBrains Annotations 26.0.2**: Compile-time nullability annotations
-   **JUnit Jupiter 5.10.0**: Declared as a test dependency (see [Scope & Limitations](#scope--limitations))
-   **Maven**: Build tool; `maven-assembly-plugin` produces a runnable fat jar (`jar-with-dependencies`, main class `org.hbmc.Main`)
-   **Docker / Docker Compose**: Multi-stage `Dockerfile` (Maven + Temurin 25 build, Temurin 25 Alpine runtime); Compose runs PostgreSQL with a healthcheck and the app, sharing the DB password via a Docker secret file

---

## <div id="project-structure">📁 Project Structure</div>

```
📦 hbmc-postgres
├── Dockerfile                  # Multi-stage build → runnable fat jar
├── docker-compose.yml          # PostgreSQL (host port 5433) + app, DB password as secret
├── .env.example                # Template for the Compose variables (.env is git-ignored)
├── pom.xml
├── secrets/
│   └── db_password.txt.example # Template; the real db_password.txt is git-ignored
└── src/main/
    ├── java/org/hbmc/
    │   ├── Main.java           # CLI: welcome, client, and admin menus; wires everything
    │   ├── config/
    │   │   ├── DatabaseConfig.java       # Resolves settings from env vars or db.properties
    │   │   └── DatabaseInitializer.java  # Creates DB/tables if needed, seeds admin + rooms
    │   ├── db/
    │   │   └── DatabaseConnection.java   # Singleton JDBC connection (double-checked locking)
    │   ├── dto/                # AvailableRoomDTO, ReservationSummaryDTO, RoomSearchCriteria
    │   ├── exception/          # 11 domain/data-access exception types
    │   ├── model/              # User, Client, Admin, Room, Reservation, Payment, Invoice, …
    │   │   └── enums/          # RoomType, RoomStatus, ReservationStatus, PaymentMethod, …
    │   ├── policy/             # PricingStrategy / RefundPolicy + standard implementations
    │   ├── repository/         # Repository interfaces (+ RowMapper)
    │   │   └── jdbc/           # JDBC implementations + JdbcHelper
    │   ├── service/            # Auth, Room, Reservation, Payment, Invoice, Pricing, Report
    │   └── util/               # InputUtils, ValidationUtils, DateUtils, MoneyUtils
    └── resources/
        └── db.properties.example  # Template for local (non-Docker) runs
```

**Descriptions:**

-   **Main.java**: The only entry point — an interactive menu loop; it constructs the repositories, policies, and services by hand (manual dependency injection, no framework).
-   **service/**: Business rules live here; `ReservationService` owns the transactional booking/update/cancel flows.
-   **repository/jdbc/**: All SQL is isolated in this package behind interfaces, so the storage technology could change without touching services.
-   **policy/**: Pricing and refund rules as interchangeable strategies.

---

## <div id="installation">📥 Installation</div>

**Requirements:**

-   Option A (Docker): Docker with Compose
-   Option B (local): JDK 25, Maven, and a running PostgreSQL server

**Option A — Docker Compose (recommended):**

1. Clone the repository
    ```bash
    git clone "https://github.com/Sami-Regragui-Work/hbmc-postgres.git"
    cd hbmc-postgres
    ```
2. Create your local config from the templates (both real files are git-ignored):
    ```bash
    cp .env.example .env
    cp secrets/db_password.txt.example secrets/db_password.txt
    ```
    Edit `.env` if needed (database name/user and the JDBC URL prefix — inside Compose the prefix must point at the `db` service), and put your chosen database password in `secrets/db_password.txt`.
3. Build and start the database, then run the app interactively (it is a CLI, so it needs a terminal):
    ```bash
    docker compose up -d db
    docker compose run --rm app
    ```
    The app waits for the database healthcheck, creates the schema, and seeds the demo data on first run. PostgreSQL is also reachable from the host on port `5433`.

**Option B — Local run against your own PostgreSQL:**

1. Clone the repository (as above).
2. Create the local config from the template and fill in your PostgreSQL credentials:
    ```bash
    cp src/main/resources/db.properties.example src/main/resources/db.properties
    ```
    (`db.urlPrefix`, `db.name`, `db.user`, `db.password` — the example targets `jdbc:postgresql://localhost:5432/`.)
3. Build and run:
    ```bash
    mvn package
    java -jar target/Hotel-Booking-Management-1.0-SNAPSHOT-jar-with-dependencies.jar
    ```
    The configured database is created automatically if it does not exist yet.

**First login:** the seeded admin account is `admin@hbmc.com` / `Admin1234` (also printed at startup when seeded). Clients can self-register from the welcome menu. Change or remove the seeded admin before using this anywhere beyond a local demo.

---

## <div id="database">🗄 Database</div>

Six tables, created with `CREATE TABLE IF NOT EXISTS` by `DatabaseInitializer` (no migration tool):

| Table                   | Contents                                                                 |
| ----------------------- | ------------------------------------------------------------------------ |
| `users`                 | Clients and admins: name, unique email, password hash + salt, role, phone |
| `rooms`                 | Unique room number, type, capacity, price per night, status              |
| `reservations`          | Client, room, unique reservation code, check-in/out, guests, status, created-at |
| `canceled_reservations` | Cancellation record: timestamp, refund amount, cancellation type         |
| `payments`              | Reservation, total (HT), payment date, method, status                    |
| `invoices`              | Payment, off-tax amount (HT), tax amount (TVA)                           |

**Seed data** (only when the relevant table/role is empty): the admin account above and five rooms — `101` SINGLE (350/night), `102` DOUBLE (500), `201` SUITE (900), `202` DOUBLE (650), and `303` SINGLE (300, under maintenance).

**Configuration precedence:** environment variables (`DB_URL_PREFIX`, `DB_NAME`, `DB_USER`, `DB_PASSWORD_FILE`, and `DB_URL` for the connection) win; anything missing falls back to `db.properties` on the classpath. Under Compose, the password is read from the mounted secret file, never from a plain environment variable.

---

## <div id="business-rules">🧮 Business Rules</div>

**Pricing** (`StandardPricingStrategy`, amounts are HT — before tax):

| Rule                                   | Adjustment        |
| -------------------------------------- | ----------------- |
| High season night (July, August)       | × 1.30            |
| Low season night (Nov, Dec, Jan, Feb)  | × 0.85            |
| Weekend night (Friday, Saturday)       | × 1.15            |
| Long stay ≥ 7 nights                   | × 0.90 on total   |
| Long stay ≥ 14 nights                  | × 0.85 on total   |
| Early booking (check-in ≥ 30 days away)| × 0.95 on total   |
| Last minute (check-in ≤ 3 days away)   | × 1.10 on total   |

Seasonal/weekend multipliers apply per night and stack; long-stay and lead-time adjustments then apply to the total. The invoice adds TVA at 20% on top of the HT total (TTC = HT + TVA).

**Cancellation refunds** (`StandardRefundPolicy`, based on days before check-in):

| When cancelled        | Refund |
| --------------------- | ------ |
| More than 14 days     | 100%   |
| 8–14 days             | 70%    |
| 3–7 days              | 50%    |
| 2 days or less        | 0%     |

**Availability:** a room is unavailable for a date range if it is under maintenance or has a non-cancelled reservation overlapping the range (`check_in < requested check-out AND check_out > requested check-in`, so back-to-back stays are allowed).

**KPI definitions** (`ReportService`): revenue and average booking value are computed from `COMPLETED` payments; occupancy rate is the share of rooms having at least one `CONFIRMED` reservation (not date-based); most-booked rooms counts all reservations per room, top 5.

---

## <div id="performance-criteria">⚙️ Performance Criteria</div>

-   No double-booking: overlap, capacity, maintenance, and date-order checks run before every booking and update.
-   Atomic writes: booking/update/cancel commit or roll back as one transaction across all affected tables.
-   Money handled exclusively with `BigDecimal`, rounded half-up to 2 decimals; tax stored separately from the off-tax amount.
-   Passwords never stored in plain text (salted SHA-256); database password supplied via secret file under Docker and kept out of git.
-   Prepared statements for all user-influenced SQL; repository interfaces keep SQL out of the service layer.
-   Idempotent startup: database, tables, and seed data are created only when missing, so restarts preserve existing data (Compose keeps it in the `postgres_data` volume).

---

## <div id="scope--limitations">🚧 Scope & Limitations</div>

-   **CLI only:** there is no web UI or HTTP API. The `8080` port exposed/mapped in the `Dockerfile` and Compose file is unused by the application itself.
-   **Payments are records, not transactions:** choosing `CREDIT_CARD`/`CASH` just stores the method with status `COMPLETED`; no payment gateway is involved, and cancelling records the refund amount without changing the payment's status.
-   **Single shared JDBC connection** (singleton) for the whole process — fine for a single-user CLI, not a connection pool for concurrent users.
-   **Password hashing is salted SHA-256**, a fast hash; a production system should use a slow password hash such as bcrypt or Argon2.
-   **No automated tests** are included yet, although JUnit Jupiter is declared in `pom.xml`.
-   **Search applies one filter at a time** (type, capacity, or max price), and the occupancy KPI is a simple confirmed-reservations ratio rather than a per-date occupancy calculation.

---

## <div id="author">👤 Author</div>

Sami Regragui

---

## <div id="license">📄 License</div>

Educational and open for internal/professional/commercial adaptation with this README attached.

---

**Tech stack:** Java 25 | PostgreSQL 18 | JDBC | Maven | Docker Compose  
**Goal:** A complete hotel booking flow — search, dynamic pricing, transactional booking, refunds, invoices, and admin KPIs — in plain Java with hand-written SQL.
