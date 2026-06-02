# Bank Statement Processing — MuleSoft API-Led Connectivity

A production-style **3-layer MuleSoft application** that automates end-to-end bank statement processing: it picks up CSV statement files from a watched folder, validates and bulk-inserts the transactions into MySQL, archives the source file, captures rejected records to a separate folder, and emails the account holder a daily summary report — all triggered by a single HTTP call (or a daily 3 AM cron).

Built following the **Anypoint API-led connectivity pattern**: Experience → Process → System.

---

## Table of Contents

1. [Suggested Repository Name](#suggested-repository-name)
2. [Architecture Overview](#architecture-overview)
3. [End-to-End Workflow](#end-to-end-workflow)
4. [Layer-by-Layer Explanation](#layer-by-layer-explanation)
5. [Required Software & Prerequisites](#required-software--prerequisites)
6. [Project Structure](#project-structure)
7. [Database Setup](#database-setup)
8. [Required Folders & Input File Format](#required-folders--input-file-format)
9. [Configuration — IMPORTANT (Security)](#configuration--important-security)
10. [How to Start the Project](#how-to-start-the-project)
11. [How to Trigger and Use the Flow](#how-to-trigger-and-use-the-flow)
12. [API Endpoints Reference](#api-endpoints-reference)
13. [Test Cases (MUnit)](#test-cases-munit)
14. [Error Handling](#error-handling)
15. [Logging](#logging)
16. [Troubleshooting](#troubleshooting)
17. [Recommended `.gitignore`](#recommended-gitignore)
18. [License](#license)

---

## Suggested Repository Name

**Primary:** `mulesoft-bank-statement-processing`

Alternatives:
- `bank-statement-api-led-mulesoft`
- `mulesoft-3layer-bank-statement`
- `bank-statement-automation-mule4`

Use whichever matches your portfolio naming convention. The first option is descriptive, GitHub-friendly (lowercase + hyphens), and immediately tells a viewer the stack and the domain.

---

## Architecture Overview

```
                          ┌─────────────────────────────────┐
                          │  CSV files dropped into          │
                          │  Transactions/ folder            │
                          └────────────────┬─────────────────┘
                                           │
       Manual HTTP call OR daily 3 AM cron │
                                           ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  EXPERIENCE API  (port 8081)                                  │
   │  bank_statement_experience_api                                │
   │  • Lists all CSVs in Transactions/                            │
   │  • For each file (parallel, max 5) → calls Process API        │
   └────────────────────────────────┬──────────────────────────────┘
                                    │ POST /api/insert
                                    ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  PROCESS API  (port 8082)                                     │
   │  bank_statement_process_api  (APIKit + RAML)                  │
   │  • Reads CSV                                                  │
   │  • Batch Job: validates each record                           │
   │  • Bulk INSERT into MySQL banking.transactions (aggr. of 20)  │
   │  • Bad records → Failed Records/ as CSV                       │
   │  • On complete → calls System API + moves file to Archieved/  │
   └────────────────────────────────┬──────────────────────────────┘
                                    │ GET /api/send?account_number=…
                                    ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  SYSTEM API  (port 8083)                                      │
   │  bank_statement_system_api  (APIKit + RAML)                   │
   │  • SELECT * FROM transactions WHERE account_number = ?        │
   │  • Computes total debit / credit / closing balance            │
   │  • Sends formatted email summary via Gmail SMTP               │
   └───────────────────────────────────────────────────────────────┘
```

---

## End-to-End Workflow

1. A bank statement CSV is placed in the `Transactions/` folder (filename convention: `bank_statement_<account_number>.csv`).
2. The **Experience API** is triggered — either manually via `GET http://localhost:8081/trigger-automation` or automatically by the (currently commented-out) scheduler at 3 AM every day (`0 0 3 * * ?`).
3. The Experience API lists all CSV files in the folder. If none are found, the flow logs *"No files Found So Flow Ended"* and exits gracefully.
4. For each file, the Experience API fires a parallel `POST` request (max concurrency 5) to the **Process API** at `/api/insert`, passing the filename as the payload.
5. The Process API reads the CSV from disk, then enters a **Mule Batch Job** (block size 5, max concurrency 2, max failed records 100):
   - **Validation step:** rejects any record missing `Transaction_ID`, `Account_Number`, or `Transaction_Date` by raising `RECORD_VALIDATION:INVALID_RECORD_FOUND`.
   - **Aggregator (size 20):** bulk-inserts valid records into MySQL `banking.transactions`.
   - **Failure step (ONLY_FAILURES):** all rejected records are streamed back to CSV and written to `Failed Records/error_records_<filename>_<date>.csv`.
6. On batch completion, the Process API:
   - Calls the **System API** at `GET /api/send?account_number=<derived from filename>` (90 s timeout).
   - Moves the processed source file from `Transactions/` to `Archieved/`.
7. The System API selects all transactions for that account, computes the totals, formats a plain-text summary, and emails it to the configured recipient via Gmail SMTP.

---

## Layer-by-Layer Explanation

### Layer 1 — Experience API (`bank_statement_experience_api`)

**Role:** the consumer-facing entry point. It orchestrates the run but contains no business logic.

| Item | Value |
|---|---|
| HTTP listener | `0.0.0.0:8081`, path `/trigger-automation` |
| Outbound | `POST http://0.0.0.0:8082/api/insert` (one call per file, parallel) |
| Scheduler | `0 0 3 * * ?` — currently commented out in source. Uncomment to enable nightly runs. |
| Source flow file | `src/main/mule/bank_statement_experience_api.xml` |
| File-listing path | `<transactions_folder_path>` *(must be changed per environment — see Configuration)* |

**Key processors:** HTTP Listener → Logger → `file:list` → Transform (extract filenames) → Choice (sizeOf > 0 ?) → Parallel-Foreach (HTTP Request) → Transform (build success JSON).

### Layer 2 — Process API (`bank_statement_process_api`)

**Role:** the orchestration / business-rules layer. RAML-driven via APIKit.

| Item | Value |
|---|---|
| HTTP listener | `0.0.0.0:8082`, path `/api/*` (APIKit router), `/console/*` |
| RAML spec | `bank-statement-process-api 2.0.0` (Exchange asset id `5b29fadd-25f9-4b49-b156-0a934b3f2a0d`) |
| Database | MySQL `127.0.0.1:3306`, schema `banking` |
| Failed Records folder | `<failed_records_folder_path>` |
| Outbound | `http://0.0.0.0:8083/api/send` |
| Source flow file | `src/main/mule/bank-statement-process-api.xml` |

**Batch job settings:** `maxFailedRecords=100`, `blockSize=5`, `maxConcurrency=2`, aggregator size `20`.

**Validation rule:** a record is invalid if `Transaction_ID`, `Account_Number`, or `Transaction_Date` is null or empty. The `failReason` variable captures which field failed first.

**SQL bulk-insert template:**
```sql
INSERT INTO transactions (
  transaction_id, account_number, transaction_date, value_date,
  description, debit, credit, currency, balance, reference_id
) VALUES (
  :transaction_id, :account_number, :transaction_date, :value_date,
  :description, :debit, :credit, :currency, :balance, :reference_id
);
```

### Layer 3 — System API (`bank_statement_system_api`)

**Role:** the system-of-record layer. Direct database access and the email channel live here only.

| Item | Value |
|---|---|
| HTTP listener | `0.0.0.0:8083`, paths `/api/*`, `/console/*` |
| RAML spec | `bank-statement-system-api 2.0.0` |
| Database | MySQL `127.0.0.1:3306`, schema `banking` |
| SMTP | `smtp.gmail.com:587` (STARTTLS) |
| Source flow file | `src/main/mule/bank-statement-system-api.xml` |

**Endpoint:** `GET /api/send?account_number=<acc>` selects every transaction for the account, computes:
- `total_transactions` = row count
- `total_debit` = sum of debit (nulls/empties treated as 0)
- `total_credit` = sum of credit
- `closing_balance` = balance of the last row

Then formats a multi-line plain-text email and sends it to the recipient via `email:send`.

---

## Required Software & Prerequisites

| Software | Version | Purpose |
|---|---|---|
| **Anypoint Studio** | 7.x (latest) | IDE — import and run the three projects |
| **Mule Runtime** | **4.11.0** (declared in `mule-artifact.json`) | Runtime engine |
| **Java JDK** | **17** | Required by Mule 4.11 |
| **Apache Maven** | 3.8+ | Build, dependency resolution, MUnit execution |
| **MySQL Server** | 8.x | Backing database (port 3306) |
| **MySQL Workbench** *(optional)* | latest | Easier DB inspection |
| **Postman** *(optional)* | latest | Trigger and test endpoints |
| **Gmail account with App Password** | — | Required for SMTP sending |
| **Git** | latest | Version control |

The Process API also depends on these Mule connectors (resolved automatically by Maven from `pom.xml`):

- `mule-http-connector` 1.11.1
- `mule-apikit-module` 1.11.11
- `mule-file-connector` 1.5.5
- `mule-db-connector` 1.15.0
- `mule-email-connector` 1.8.0 (System API)
- `mule-sockets-connector` 1.2.7
- `mysql-connector-java` 8.0.30 (shared library)

---

## Project Structure

```
Project/
├── bank_statement_experience_api/        ← Layer 1
│   ├── src/main/mule/bank_statement_experience_api.xml
│   ├── src/main/resources/
│   │   ├── application-types.xml
│   │   └── log4j2.xml
│   ├── src/test/munit/bank_statement_experience_api-test-suite.xml
│   ├── mule-artifact.json
│   └── pom.xml
│
├── bank_statement_process_api/           ← Layer 2
│   ├── src/main/mule/bank-statement-process-api.xml
│   ├── src/main/resources/log4j2.xml
│   ├── src/test/munit/bank-statement-process-api-test-suite.xml
│   ├── mule-artifact.json
│   └── pom.xml
│
├── bank_statement_system_api/            ← Layer 3
│   ├── src/main/mule/bank-statement-system-api.xml
│   ├── src/main/resources/log4j2.xml
│   ├── src/test/munit/bank-statement-system-api-test-suite.xml
│   ├── mule-artifact.json
│   └── pom.xml
│
├── Transactions/                         ← drop input CSVs here
│   ├── bank_statement_16107107737.csv    (sample)
│   └── bank_statement_18717912686.csv    (sample)
├── Archieved/                            ← processed files land here
└── Failed Records/                       ← rejected rows land here as CSV
```

> Note: `Archieved` is spelled as in the original project (sic). If you prefer `Archived`, rename the folder **and** update the path in `bank-statement-process-api.xml` (the `file:move` target path).

---

## Database Setup

Create the database and table before running the project:

```sql
CREATE DATABASE IF NOT EXISTS banking;
USE banking;

CREATE TABLE IF NOT EXISTS transactions (
    transaction_id   VARCHAR(50)  PRIMARY KEY,
    account_number   VARCHAR(50)  NOT NULL,
    transaction_date DATE,
    value_date       DATE,
    description      VARCHAR(255),
    debit            DECIMAL(15,2),
    credit           DECIMAL(15,2),
    currency         VARCHAR(10),
    balance          DECIMAL(15,2),
    reference_id     VARCHAR(50),
    INDEX idx_account_number (account_number),
    INDEX idx_transaction_date (transaction_date)
);
```

> Adjust column types to match your data if your statements contain longer descriptions, multi-currency precision, etc.

---

## Required Folders & Input File Format

Create these three folders on the machine where Mule runs (or wherever you point the connectors):

1. `Transactions/` — drop input CSVs here
2. `Archieved/` — processed files are moved here
3. `Failed Records/` — invalid rows are written here

**Filename convention:** `bank_statement_<account_number>.csv`
*Example:* `bank_statement_16107107737.csv`

The account number is parsed out of the filename to pass to the System API.

**CSV header (must match exactly, case-sensitive):**

```csv
Transaction_ID,Account_Number,Transaction_Date,Value_Date,Description,Debit,Credit,Currency,Balance,Reference
```

**Sample row:**

```csv
TXN070001,16107107737,2026-04-16,2026-04-16,Dividend Credit,,54451.51,INR,117512.68,TXN752483
```

Rules:
- `Transaction_ID`, `Account_Number`, `Transaction_Date` are required.
- `Debit` and `Credit` are mutually exclusive in practice (one is blank).
- `Transaction_Date` and `Value_Date` are `YYYY-MM-DD`.

---

## Configuration — IMPORTANT (Security)

> ⚠️ **READ THIS BEFORE PUSHING TO GITHUB.**
>
> The source XML files currently contain **hardcoded sensitive values** that must NOT live in a public repository:
>
> 1. **MySQL root password** in `bank-statement-process-api.xml` and `bank-statement-system-api.xml`
> 2. **Gmail SMTP user + app password** in `bank-statement-system-api.xml`
> 3. **Recipient email address** hardcoded in `email:send` (`to-address`)
> 4. **Windows absolute paths** (`<project_folder_path>`) hardcoded for the Transactions and Failed Records folders
>
> Before the first `git push`, do the following:

### Step 1 — Externalize properties

Create `src/main/resources/config.yaml` in each project (or a single `config-dev.yaml`, `config-prod.yaml` set):

```yaml
# config-dev.yaml
db:
  host: "127.0.0.1"
  port: "3306"
  user: "root"
  password: "CHANGE_ME"
  name:   "banking"

email:
  host: "smtp.gmail.com"
  port: "587"
  user: "your.address@gmail.com"
  password: "YOUR_APP_PASSWORD"
  from: "your.address@gmail.com"
  recipient: "destination@example.com"

paths:
  transactions:  "/var/data/Transactions"
  archived:      "/var/data/Archieved"
  failedRecords: "/var/data/FailedRecords"
```

Reference values in the XML as `${db.password}`, `${email.password}`, `${paths.transactions}`, etc.

For production, wrap these in **Secure Properties** (Mule's `secure-properties-config`) so the file on disk contains only encrypted values.

### Step 2 — Rotate the leaked credentials

If you have already committed or otherwise exposed the values currently in the file:
- Change your MySQL root password.
- Revoke the existing Gmail app password and generate a new one ([Google App Passwords](https://myaccount.google.com/apppasswords)).
- Rewrite Git history with `git filter-repo` or `BFG Repo-Cleaner` before pushing, or start with a fresh repo.

### Step 3 — Add `config.yaml` to `.gitignore`

See the [Recommended `.gitignore`](#recommended-gitignore) section below.

---

## How to Start the Project

### Option A — From Anypoint Studio

1. Open Anypoint Studio.
2. **File → Import → Anypoint Studio → Anypoint Studio Project from File System** — import each of the three project folders one at a time.
3. Wait for Maven to resolve dependencies (first import can take several minutes).
4. Make sure MySQL is running and the `banking.transactions` table exists.
5. Right-click each project → **Run As → Mule Application**, in this order:
   1. `bank_statement_system_api` (port 8083) — start first so callers find it
   2. `bank_statement_process_api` (port 8082)
   3. `bank_statement_experience_api` (port 8081)
6. Confirm in the console that each app started successfully (look for `**** APPLICATION ... started ****`).

### Option B — From the Command Line (Maven)

Each project can be packaged and deployed independently:

```bash
# Build the deployable JAR
cd bank_statement_process_api
mvn clean package -DskipMunitTests

# Run locally with the Mule standalone runtime
mvn mule:run
```

Or deploy the produced `target/*-mule-application.jar` to a standalone Mule runtime or CloudHub.

### Recommended startup order

Because the Experience API calls the Process API, which in turn calls the System API, start them in **reverse** order: **System → Process → Experience**. Otherwise the first request will fail with a connectivity error.

---

## How to Trigger and Use the Flow

### Trigger the full pipeline manually

Place one or more CSV files in `Transactions/`, then:

```bash
curl http://localhost:8081/trigger-automation
```

or open the URL in a browser. The response will be:

```json
{ "status": "SUCCESS", "message": "Flow completed successfully", "time": "2026-06-02" }
```

### Trigger automatically on a schedule

In `bank_statement_experience_api.xml`, uncomment the scheduler block:

```xml
<scheduler doc:name="Scheduler" doc:id="3244e9ce-a29e-4f2c-aea4-afae8081618b">
    <scheduling-strategy>
        <cron expression="0 0 3 * * ?" />
    </scheduling-strategy>
</scheduler>
```

This runs every day at 03:00 server time. Replace the cron with any valid Quartz expression you need.

### Trigger only the Process API for one file (skip the Experience layer)

```bash
curl -X POST http://localhost:8082/api/insert \
     -H "Content-Type: application/json" \
     -d '"bank_statement_16107107737.csv"'
```

### Trigger only the System API (email summary for an account)

```bash
curl "http://localhost:8083/api/send?account_number=16107107737"
```

---

## API Endpoints Reference

| Layer | Method | URL | Purpose |
|---|---|---|---|
| Experience | `GET` | `http://localhost:8081/trigger-automation` | Kicks off the full pipeline for every file in `Transactions/` |
| Process | `POST` | `http://localhost:8082/api/insert` | Body is the CSV filename (string); inserts that file's contents |
| Process | `GET` | `http://localhost:8082/console/` | APIKit console (RAML UI) |
| System | `GET` | `http://localhost:8083/api/send?account_number=<acc>` | Computes summary and emails it |
| System | `GET` | `http://localhost:8083/console/` | APIKit console |

---

## Test Cases (MUnit)

Each layer ships with an MUnit suite covering happy paths, error paths, and edge cases. Run them per project with:

```bash
mvn clean test
```

An HTML coverage report is generated under `target/site/munit/coverage/`.

### Experience API — `bank_statement_experience_api-test-suite.xml` (6 tests)

| # | Test | What it verifies |
|---|---|---|
| 1 | `flow-success-with-files-test` | When `file:list` returns two files, the parallel-foreach issues exactly 2 HTTP calls and the final payload is `{status: SUCCESS, message: "Flow completed successfully"}` |
| 2 | `flow-no-files-test` | When `file:list` returns an empty array, HTTP is never called and the flow still ends with `SUCCESS` |
| 3 | `flow-file-connectivity-error-test` | Mocks a `FILE:CONNECTIVITY` error on `file:list`; the on-error-propagate fires and the correct error is bubbled up |
| 4–6 | Additional positive / negative paths covering single-file processing, payload shape, and logger invocation |

### Process API — `bank-statement-process-api-test-suite.xml` (10 tests)

Covers:
- `POST /api/insert` happy path — valid CSV → batch job runs, DB bulk-insert called, file moved to `Archieved/`, System API called once.
- Invalid record detection (each of the three required fields missing).
- `RECORD_VALIDATION:INVALID_RECORD_FOUND` error gets caught and routed to the ONLY_FAILURES step.
- Failed records written to the right file path with the right naming pattern (`error_records_<file>_<date>.csv`).
- `FILE:ACCESS_DENIED`, `FILE:FILE_LOCK`, `FILE:CONNECTIVITY`, and `FILE:ILLEGAL_PATH` handlers return the correct JSON payloads.
- APIKit 400 / 404 / 405 / 406 / 415 / 501 error handlers.
- Source file is moved on `batch:on-complete`.

### System API — `bank-statement-system-api-test-suite.xml` (11 tests)

Covers:
- `GET /api/send?account_number=...` happy path — DB select returns rows, totals computed correctly, email sent once.
- Empty result set (account has no transactions) — payload defaults applied (`"UNKNOWN"`, `0`).
- Totals math for mixed debit / credit rows including null and empty-string values.
- `DB:CONNECTIVITY` and `DB:QUERY_EXECUTION` error handlers.
- `EMAIL:CONNECTIVITY` and `EMAIL:SEND` error handlers.
- APIKit error handlers (404 etc.).
- Mocked `db:select` and `email:send` so tests do not require a live DB or mail server.

### Running a single test

In Studio: right-click an `<munit:test>` → **Run MUnit Test**.
From CLI: `mvn -Dmunit.test=<test-name> test`.

---

## Error Handling

Each flow has explicit `on-error-propagate` handlers. The most important ones:

| Layer | Error type | Behavior |
|---|---|---|
| Experience | `FILE:CONNECTIVITY` | Logs `"File read error: …"` and propagates |
| Experience | `ANY` | Logs error namespace and description; propagates |
| Process | `FILE:ACCESS_DENIED, FILE:FILE_LOCK` | Returns JSON `{message: "File Access Denied", details}` |
| Process | `FILE:CONNECTIVITY, FILE:ILLEGAL_PATH` | Returns JSON `{message: "File Connectivity error", details}` |
| Process | `RECORD_VALIDATION:INVALID_RECORD_FOUND` | Record routed to ONLY_FAILURES step (written to Failed Records) |
| Process | APIKit `400/404/405/406/415/501` | Returns standard JSON message with matching HTTP status |
| System | `DB:CONNECTIVITY, DB:QUERY_EXECUTION` | Returns JSON `{message: "Database error…", details}` |
| System | `EMAIL:CONNECTIVITY, EMAIL:SEND` | Returns JSON `{message: "Failed to send email", details}` |
| System | `ANY` | Returns JSON `{message: "Unexpected system error", details}` |

Any record that violates the validation rule (missing Transaction_ID, Account_Number, or Transaction_Date) is captured in `Failed Records/error_records_<sourceFile>_<YYYY-MM-DD>.csv` for manual remediation. The batch job tolerates up to **100 failed records** before aborting — adjust `maxFailedRecords` on the `<batch:job>` element if your volume is higher.

---

## Logging

Each project has its own `src/main/resources/log4j2.xml`. Default configuration writes to the Studio/Anypoint Runtime console and to `<MULE_HOME>/logs/`. INFO-level loggers throughout the flows trace:

- Flow start / end timestamps (Experience API)
- The list of filenames discovered
- Each valid `Transaction_ID` accepted into the batch
- The full payload right before each bulk-insert
- Failed-record write events
- Email-send confirmations

For production, raise the logger level to `WARN` for the chatty processors and keep ERROR at INFO.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `FILE:ILLEGAL_PATH` on Experience API | The hardcoded `<your_path>` path doesn't exist on your machine | Externalize the path to `config.yaml` (see Configuration) |
| `DB:CONNECTIVITY` | MySQL not running, wrong port, wrong credentials | Verify `mysqld` is listening on 3306; verify the password in your config matches MySQL |
| `EMAIL:CONNECTIVITY` | Gmail requires app passwords; the configured one is invalid or revoked | Generate a new app password at [Google App Passwords](https://myaccount.google.com/apppasswords); enable 2FA on the account first |
| `0 records inserted` but file disappears | Whole CSV failed validation; check `Failed Records/` | Inspect the dumped CSV; common cause is a Transaction_ID column header typo |
| Experience API returns SUCCESS but nothing happens | `Transactions/` folder is empty | Drop a `bank_statement_<acc>.csv` and retry |
| Port already in use | Another Mule app or process is on 8081/8082/8083 | Stop the conflicting process, or change ports in each `http:listener-config` |
| HTTP 500 from Process API immediately on `POST /api/insert` | Process API can't reach System API on 8083 | Start the System API first; verify port 8083 is reachable |

---

## Recommended `.gitignore`

The provided `.gitignore` files already exclude `target/` and `.mule/`. Make sure these stay excluded, and add the lines below to keep your secrets and large dependency caches out of the repo:

```gitignore
# Mule build & runtime
target/
.mule/

# IDE / Eclipse
.classpath
.project
.settings/
*.launch
bin/

# Studio
*.tmp
*.bak

# Secrets — DO NOT COMMIT
src/main/resources/config*.yaml
src/main/resources/config*.properties
src/main/resources/*.secure.properties

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# CSV data folders (optional — depends on whether you want sample data tracked)
Transactions/*.csv
Archieved/
Failed\ Records/
!Transactions/.gitkeep
```

> The repo currently includes a 75 MB `target/bank_statement_process_api-…-mule-application.jar` and a full Maven repository (`target/repository/`). **Delete the `target/` folders before committing**, or GitHub will reject the push for exceeding the 100 MB file limit.

---

## License

Add a `LICENSE` file at the repo root before publishing. If you're unsure, [MIT](https://choosealicense.com/licenses/mit/) is a permissive starting point. Update this section once chosen.

---

## Author

Created by **Mounish T** as a learning / portfolio MuleSoft project demonstrating API-led connectivity, Mule Batch processing, and integration across HTTP, File, Database, and Email connectors.
