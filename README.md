# 🏨 Hotel Booking Management (HBMC)

A console (CLI) hotel booking application in plain Java 25 with PostgreSQL accessed directly over JDBC — no Spring, no ORM. Clients register, search available rooms with dynamic pricing, book, update, and cancel reservations with tiered refunds and VAT invoices; an admin manages rooms and views a KPI report. The codebase is layered (model / DTO / service / repository / policy) with hand-written SQL, explicit transactions, and a Docker Compose setup for the app plus database.

---

## 📋 Table of Contents

-   [Overview](#overview)
-   [Key Features](#key-features)
-   [Technologies Used](#technologies-used)
-   [Project Structure](#project-structure)
-   [Getting Started (How to Run)](#getting-started)
-   [Configuration](#configuration)
-   [Verification](#verification)
-   [Database](#database)
-   [Business Rules](#business-rules)
-   [Testing & CI/CD](#testing)
-   [Troubleshooting & Common Pitfalls](#troubleshooting)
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
-   **Maven 3.9.x** (the Docker build pins `maven:3.9.16-eclipse-temurin-25`; no Maven Wrapper is included): Build tool; `maven-assembly-plugin` 3.8.0 produces a runnable fat jar (`jar-with-dependencies`, main class `org.hbmc.Main`)
-   **Docker / Docker Compose v2**: Multi-stage `Dockerfile` (Maven + Temurin 25 build, `eclipse-temurin:25-jdk-alpine` runtime); Compose runs PostgreSQL with a healthcheck and the app, sharing the DB password via a Docker secret file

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

**Architecture / layers** (manual dependency injection in `Main` — no framework):

| Layer | Packages / classes | Responsibility |
| ----- | ------------------ | -------------- |
| CLI / presentation | `Main`, `util/InputUtils` | Welcome/client/admin menus, prompts, output formatting |
| Service | `service/` — `Auth`, `Room`, `Reservation`, `Payment`, `Invoice`, `Pricing`, `Report` | Business rules, validation, ownership checks, transaction boundaries |
| Policy (Strategy) | `policy/` — `PricingStrategy`, `RefundPolicy` + standard implementations | Dynamic pricing and cancellation-refund rules |
| Repository | `repository/` interfaces + `repository/jdbc/` implementations | All SQL (`PreparedStatement`), row mapping |
| Model / DTO | `model/` (+ `model/enums/`), `dto/` | Entities (`User`/`Client`/`Admin`, `Room`, `Reservation`, `Payment`, `Invoice`, `CanceledReservation`) and view/search DTOs |
| Config / DB | `config/DatabaseConfig`, `config/DatabaseInitializer`, `db/DatabaseConnection` | Settings resolution, DB/table creation + seeding, singleton JDBC connection |

There is no HTTP API or web UI: the "endpoints" of this app are the CLI menu operations listed under [Key Features](#key-features) (client menu 1–6, admin menu 1–6).

---

## <div id="getting-started">🚀 Getting Started (How to Run)</div>

Two supported paths: **Option A — Docker Compose** (recommended; nothing to install besides Docker, database included) and **Option B — local JDK + your own PostgreSQL**. Both need a small amount of pre-configuration first (step 2 in each option) — do not skip it, the app will not start without it. On first start the app itself creates the database (if missing), creates its six tables, and seeds a dev admin account plus five demo rooms, so there is no SQL script to run by hand.

### Prerequisites

| Tool | Option A (Docker) | Option B (local) |
| ---- | ----------------- | ---------------- |
| Git | any recent version | any recent version |
| Docker Engine + Compose **v2** (`docker compose`, not the old `docker-compose`) | **required** | — |
| JDK | — (inside the image: Temurin 25) | **25** or newer (`pom.xml` sets compiler source/target `25`; the jar will not run on an older JVM) |
| Maven | — (inside the image: 3.9.16) | **3.9.x** recommended; no Maven Wrapper is included. First build needs internet for Maven Central. |
| PostgreSQL server | — (Compose runs `postgres:18.6`) | **required**, running and reachable; 18.x recommended to match Compose (the JDBC driver 42.7.13 also supports older servers) |
| `psql` client | optional (can run inside the `db` container) | optional, for the manual DB-creation alternative and verification queries |

For Option B, verify the toolchain first — Maven must report Java 25+:

```bash
java -version    # expect 25 or newer
mvn -version     # expect Maven 3.9.x and "Java version: 25..." (or newer)
```

### Option A — Docker Compose (recommended)

**Step 1 — Clone:**

```bash
git clone "https://github.com/Sami-Regragui-Work/hbmc-postgres.git"
cd hbmc-postgres
```

**Step 2 — Pre-configuration (required before first start).** Create the two local config files from their templates. Both real files are git-ignored; never commit them.

```bash
cp .env.example .env
cp secrets/db_password.txt.example secrets/db_password.txt
```

Then edit them:

1.  **`.env`** — non-secret settings. The template values work as-is for a local demo; change the user/database name only if you want different ones:

    ```dotenv
    POSTGRES_USER=root
    POSTGRES_DB=hbmc_db
    POSTGRES_URL_PREFIX=jdbc:postgresql://db:5432/
    ```

    `POSTGRES_URL_PREFIX` must keep pointing at the Compose service name `db` on port `5432` (container-to-container), **not** `localhost` and not the host port `5433`. Keep the trailing `/` — the app builds its JDBC URL as `prefix + database name`.

2.  **`secrets/db_password.txt`** — replace the template content with **one line: a database password you choose**, e.g. `<choose-a-strong-local-password>`. This single file is mounted as a Docker secret into both containers, so PostgreSQL and the app always agree on the password; it is never passed as a plain environment variable. A trailing newline is fine (the app trims it).

> ⚠️ Decide the user, database name, and password **before** the first `docker compose up`. PostgreSQL only applies `POSTGRES_USER` / `POSTGRES_DB` / the password when it initializes an empty data volume; editing `.env` or the secret file afterwards does **not** change the existing database (see [Troubleshooting](#troubleshooting)).

**Step 3 — Build and start the database, then run the app:**

```bash
docker compose up -d db     # starts PostgreSQL; first run pulls postgres:18.6
docker compose run --rm app # builds the app image on first run, then starts the CLI
```

`docker compose run` (not `up`) is deliberate: this is an interactive CLI that reads from your terminal, and `run` attaches stdin/TTY to it. The app waits for the database healthcheck (`pg_isready`), then initializes the schema and seed data. A healthy first start prints lines like:

```text
Database 'hbmc_db' already exists. Skipping creation   (or: ... created successfully)
Tables verified/created successfully
Seeded admin account: ...        (first run only — see "First login" below)
Seeded 5 demo rooms (303 is under maintenance)         (first run only)
=== Hotel Booking Management System ===
1. Login
2. Register
0. Exit
Choose an option:
```

**Ports (Option A):** PostgreSQL is published on host port **`5433`** → container `5432`, so host tools connect to `localhost:5433`. The app service also maps `8080:8080`, but the CLI opens no HTTP port — that mapping is unused and there is no URL to open.

**Step 4 — First login / register:** see [First login](#first-login) below, then run the [Verification](#verification) walkthrough.

**Stopping / resetting (Option A):**

```bash
# In the CLI: choose 0 (Exit) at the welcome menu — the --rm container is removed automatically.
docker compose down        # stop the database; data survives in the postgres_data volume
docker compose down -v     # ⚠️ also deletes the volume: ALL data (users, rooms, reservations) is lost;
                           #    next start re-initializes and re-seeds from scratch
```

### Option B — Local run against your own PostgreSQL

**Step 1 — Clone** (as in Option A, step 1).

**Step 2 — Make sure PostgreSQL is running and decide the credentials.** The app creates the database itself if it does not exist — but only if the configured user is allowed to: it connects to the server's `postgres` maintenance database and issues `CREATE DATABASE <name>`, so the user needs the `CREATEDB` privilege (a superuser such as the default `postgres` also works). Two ways to prepare this:

-   **Let the app create it (simplest):** use an existing login that has `CREATEDB`, e.g. create one once as a superuser:

    ```sql
    CREATE USER <db_user> WITH PASSWORD '<choose-a-strong-local-password>' CREATEDB;
    ```

-   **Or create the database yourself** and give the app a plain login that owns it:

    ```sql
    CREATE USER <db_user> WITH PASSWORD '<choose-a-strong-local-password>';
    CREATE DATABASE hbmc_db OWNER <db_user>;
    ```

    (Run these with `psql -U postgres` or your usual admin tool. `hbmc_db` is the template's database name — if you pick another name, use it consistently in step 3. Keep the name a plain lowercase identifier with underscores: the app concatenates it unquoted into `CREATE DATABASE`.)

**Step 3 — Pre-configuration (required, and order matters).** Create `db.properties` from the template and fill in your values:

```bash
cp src/main/resources/db.properties.example src/main/resources/db.properties
```

```properties
db.urlPrefix=jdbc:postgresql://localhost:5432/
db.name=hbmc_db
db.user=<db_user>
db.password=<the-password-you-chose-in-step-2>
```

Notes:

-   `db.urlPrefix` is host + port of **your** PostgreSQL (`localhost:5432` is the template default; keep the trailing `/`). If your server is the Compose database from Option A, the host port is `5433`, so the prefix becomes `jdbc:postgresql://localhost:5433/`.
-   `db.properties` is git-ignored — it holds a real password, never commit it.
-   ⚠️ Create/edit this file **before** building: Maven copies it into the jar as a classpath resource, so changing it afterwards has no effect until you rebuild (`mvn package` again). If it is missing at runtime, startup fails with `Failed to resolve DB configuration`.

**Step 4 — Build and run:**

```bash
mvn clean package
java -jar target/Hotel-Booking-Management-1.0-SNAPSHOT-jar-with-dependencies.jar
```

Expect the same startup lines and welcome menu as in Option A. The app creates the database (if missing and permitted), tables, and seed data automatically. There is no port/URL for the app itself — it is a terminal program; only PostgreSQL's port (default `5432`) is involved.

**Alternative to `db.properties` — environment variables:** if **all four** of `DB_URL_PREFIX`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD_FILE` (path to a file containing the password) are set, the app uses them and never reads `db.properties`:

```bash
export DB_URL_PREFIX="jdbc:postgresql://localhost:5432/"
export DB_NAME="hbmc_db"
export DB_USER="<db_user>"
export DB_PASSWORD_FILE="/path/to/a/file/containing/the/password"
java -jar target/Hotel-Booking-Management-1.0-SNAPSHOT-jar-with-dependencies.jar
```

If any one of the four is missing, the app falls back to `db.properties` for the missing values — and fails if that file is not on the classpath.

### <div id="first-login">🔑 First login (seeded dev admin)</div>

On first start (only while no `ADMIN` user exists) the seeder creates a **development-only admin account**: email `admin@hbmc.com`, with its password defined in the seeder — see `seedAdminIfNoAdmin` in `src/main/java/org/hbmc/config/DatabaseInitializer.java` (the app also prints the credentials once, at seed time). This README deliberately does not reproduce the password. Use it to reach the admin menu (rooms, all reservations, KPI report), or simply choose **2. Register** at the welcome menu to create your own client account (full name, unique email, password ≥ 6 characters, phone) — registration logs you straight into the client menu.

> ⚠️ The seeded admin is a known-credential demo account: change/remove it (or delete the seeded row) before using this anywhere beyond a local demo, and never expose the database port publicly with it in place.

---

## <div id="configuration">⚙️ Configuration</div>

All configuration is database connection settings; there are no other settings, feature flags, or external services (no payment gateway, mail, or API keys). **Placeholders only in this README** — real passwords live only in the git-ignored files below.

| Setting | Docker Compose (Option A) | Local (Option B) | Notes |
| ------- | ------------------------- | ---------------- | ----- |
| DB host/port (JDBC prefix) | `POSTGRES_URL_PREFIX=jdbc:postgresql://db:5432/` in `.env` | `db.urlPrefix=jdbc:postgresql://localhost:5432/` in `db.properties`, or `DB_URL_PREFIX` env var | Must end with `/`; app appends the DB name. `db` = Compose service name; from the host use `localhost:5433` for the Compose DB. |
| Database name | `POSTGRES_DB` in `.env` (template: `hbmc_db`) | `db.name` / `DB_NAME` | Plain lowercase identifier. Created automatically if missing (see Getting Started). |
| DB user | `POSTGRES_USER` in `.env` (template: `root`) | `db.user` / `DB_USER` | Needs `CREATEDB` if the app must create the database. |
| DB password | `secrets/db_password.txt` (Docker secret, mounted at `/run/secrets/db_password`) | `db.password` in `db.properties`, or a file pointed to by `DB_PASSWORD_FILE` | You choose it; same value must be what PostgreSQL expects. Never commit the real files (`.env`, `db.properties`, `secrets/db_password.txt` are git-ignored). |
| Host DB port | `5433` → container `5432` (`docker-compose.yml`) | your server's port (default `5432`) | For `psql`/GUI tools from the host. |
| App port / URL | none (CLI; the mapped `8080` is unused) | none (CLI) | Interact through the terminal menus. |

**Resolution order** (`DatabaseConfig.resolve`): environment variables `DB_URL_PREFIX`, `DB_NAME`, `DB_USER`, `DB_PASSWORD_FILE` win; any missing value falls back to `db.properties` on the classpath. Under Compose all four are set for the app container (derived from `.env` + the secret), so `db.properties` is not used there. Note: Compose also sets a `DB_URL` variable, but the current code does not read it — the URL is always `prefix + name`.

> ⚠️ One leak to avoid: `.dockerignore` excludes `.env` and `secrets/db_password.txt`, but **not** `src/main/resources/db.properties`. If you created `db.properties` for a local run, delete it (or add it to `.dockerignore`) before `docker compose build`, otherwise your local DB password is copied into the app image.

---

## <div id="verification">✅ Verification</div>

**1. Startup:** the app reaches the welcome menu (`1. Login / 2. Register / 0. Exit`) after the `Tables verified/created successfully` line. On the very first run you should also see the two `Seeded ...` lines.

**2. Database contents** (Option A shown; for Option B use `psql -h localhost -p 5432 -U <db_user> -d hbmc_db`):

```bash
docker compose ps   # db service should be "healthy"
docker compose exec db psql -U root -d hbmc_db -c '\dt'
docker compose exec db psql -U root -d hbmc_db -c 'SELECT room_number, type, capacity, price_per_night, status FROM rooms ORDER BY room_number;'
docker compose exec db psql -U root -d hbmc_db -c 'SELECT email, role FROM users;'
```

(Replace `root`/`hbmc_db` if you changed them in `.env`.) Expect six tables (`users`, `rooms`, `reservations`, `canceled_reservations`, `payments`, `invoices`), five seeded rooms (`101`, `102`, `201`, `202` available, `303` in `MAINTENANCE`), and the seeded admin user. Never select `password_hash`/`salt` into logs or screenshots.

**3. End-to-end CLI walkthrough:**

1.  Choose **2. Register** and create a client (password ≥ 6 characters). You land in the client menu.
2.  **1. Search available rooms** with a future date range (format `YYYY-MM-DD`, check-out after check-in), filter `0` (none): expect rooms `101`, `102`, `201`, `202` with estimated totals — `303` must **not** appear (maintenance).
3.  **2. Book a room** for the same dates (e.g. room `102`, 2 guests, payment `1`): expect an estimated total, then `Booked! Reservation code: RES-...`. Note the code.
4.  **3. My reservations**: your booking is listed as `CONFIRMED` with its HT total.
5.  **6. View invoice** with the reservation code: HT, TVA (20%), and TTC = HT + TVA are shown.
6.  **5. Cancel a reservation** with the code: cancellation type and refund amount are printed (refund depends on days before check-in — see [Business Rules](#business-rules)).
7.  **0. Logout**, then log in as the seeded admin (see [First login](#first-login)): **4. List all rooms** shows all five rooms including `303`, and **6. View KPI report** prints revenue/occupancy figures.
8.  **0. Logout**, **0. Exit** — expect `Goodbye.`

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

**Relationships:** `reservations.client_id → users.id`, `reservations.room_id → rooms.id`, `canceled_reservations.reservation_id → reservations.id`, `payments.reservation_id → reservations.id`, `invoices.payment_id → payments.id`. Unique constraints: `users.email`, `rooms.room_number`, `reservations.reservation_code`.

**Seed data** (only when the relevant table/role is empty): the dev admin account (see [First login](#first-login) — credentials live in the seeder, `DatabaseInitializer.seedAdminIfNoAdmin`) and five rooms — `101` SINGLE (350/night, capacity 1), `102` DOUBLE (500, capacity 2), `201` SUITE (900, capacity 4), `202` DOUBLE (650, capacity 3), and `303` SINGLE (300, capacity 1, under maintenance).

**Configuration precedence:** environment variables (`DB_URL_PREFIX`, `DB_NAME`, `DB_USER`, `DB_PASSWORD_FILE`) win; anything missing falls back to `db.properties` on the classpath (see [Configuration](#configuration) for the full table, including why the `DB_URL` variable Compose sets is currently unused). Under Compose, the password is read from the mounted secret file, never from a plain environment variable.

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

## <div id="testing">🧪 Testing & CI/CD</div>

-   **Automated tests:** JUnit Jupiter 5.10.0 (API + engine) is declared as a test dependency in `pom.xml`, but **no test sources are included yet** (there is no `src/test`), so `mvn test` currently runs zero tests. The Docker image build also skips tests (`mvn clean package -DskipTests` in the `Dockerfile`). Until tests exist, verify behaviour with the [Verification](#verification) walkthrough.
-   **CI/CD:** no pipeline is configured in this repository (no GitHub Actions workflow or other CI files). Build/run is manual via Maven or Docker Compose as described in [Getting Started](#getting-started).

---

## <div id="troubleshooting">🧯 Troubleshooting & Common Pitfalls</div>

| Symptom | Likely cause & fix |
| ------- | ------------------ |
| `docker compose run --rm app` fails immediately mentioning the secret file / `secrets/db_password.txt` not found | Step 2 of Option A was skipped. Create it from the template (`cp secrets/db_password.txt.example secrets/db_password.txt`) and put your chosen password in it; same for `.env` (`cp .env.example .env`). |
| App cannot log in to PostgreSQL (`password authentication failed`) after you edited `.env` or `secrets/db_password.txt` | PostgreSQL only applies user/password/database settings when initializing an **empty** volume. Either revert to the original values, change the password inside the DB (`ALTER USER ...`), or reset with `docker compose down -v` (⚠️ deletes all data) and start again. |
| `Failed to resolve DB configuration: ...` on a local run | `db.properties` is missing from the classpath (not created, or created **after** `mvn package` so it never got into the jar), or some `DB_*` env vars are set and the rest fall back to the missing file. Create the file, then rebuild; or set all four env vars. |
| `Connection refused` / unknown host on a local run | Wrong prefix: `db.urlPrefix` must match where PostgreSQL actually listens (`localhost:5432` for a local server, `localhost:5433` for the Compose DB from the host). Inside Compose it must be `jdbc:postgresql://db:5432/` — `localhost` there means the app container itself. Also confirm the server is running and keep the trailing `/`. |
| `permission denied to create database` (local run) | The configured user lacks `CREATEDB` and the database does not exist yet. Grant `CREATEDB`, use a superuser, or pre-create the database owned by that user (see Option B, step 2). |
| CLI exits immediately / no menu under Docker | You used `docker compose up app` (no interactive terminal) instead of `docker compose run --rm app`. The app reads stdin; without a TTY it cannot prompt. |
| Host port `5433` already in use | Another PostgreSQL/container holds it. Stop that process or change the left-hand side of `"5433:5432"` in `docker-compose.yml` (and use the new port from host tools). |
| `invalid target release: 25` or `UnsupportedClassVersionError` (local run) | JDK/JVM older than 25. Install JDK 25+ and check `mvn -version` / `java -version`; or just use Option A. |
| Dates rejected / "check-out must be after check-in" | Use `YYYY-MM-DD` with check-out strictly after check-in (at least one night). Past dates are not specially handled — use future dates when testing refunds/pricing. |
| Room `303` never appears in search results | Expected: it is seeded in `MAINTENANCE`. An admin can flip it to `AVAILABLE` (admin menu → 2. Update room status, by room **id**). |
| Search shows no rooms although rooms exist | An overlapping non-cancelled reservation blocks the range, or the single chosen filter excludes everything. Retry with filter `0` and different dates. |
| Data "reset" between runs | You ran `docker compose down -v` (deletes the volume) or pointed the app at a different database name/user. Plain `docker compose down` preserves data. |
| Local DB password ended up in the Docker image | `db.properties` is not in `.dockerignore`. Delete it before `docker compose build` (see the warning in [Configuration](#configuration)) and rebuild the image; treat the old image as compromised if it was shared. |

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
