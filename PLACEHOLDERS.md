# Placeholders Reference

Every sensitive value in this project has been replaced with a `<placeholder>` tag.
Search the XML files under `src/main/mule/` and replace each placeholder with your own value before running.

## What to replace

| Placeholder | What it is | Where it appears |
|---|---|---|
| `<transactions_folder_path>` | Absolute path to the folder where incoming CSV statements are dropped | `bank_statement_experience_api.xml`, `bank-statement-process-api.xml` |
| `<failed_records_folder_path>` | Absolute path where invalid records will be written as CSV | `bank-statement-process-api.xml` |
| `<archived_folder_path>` | Absolute path where processed CSV files are moved | `bank-statement-process-api.xml` |
| `<db_user>` | MySQL username | `bank-statement-process-api.xml`, `bank-statement-system-api.xml` |
| `<db_password>` | MySQL password | `bank-statement-process-api.xml`, `bank-statement-system-api.xml` |
| `<smtp_user_email>` | Gmail account used to send emails | `bank-statement-system-api.xml` |
| `<smtp_app_password>` | Gmail **App Password** (NOT your normal Gmail password — generate one at https://myaccount.google.com/apppasswords) | `bank-statement-system-api.xml` |
| `<sender_email>` | "From" address shown in the outgoing email (usually the same as `<smtp_user_email>`) | `bank-statement-system-api.xml` |
| `<recipient_email>` | "To" address — the account holder who receives the daily summary | `bank-statement-system-api.xml` |

## Example values (Linux/Mac)

```xml
<file:connection workingDir="/var/data/Transactions"/>
<db:my-sql-connection host="127.0.0.1" port="3306"
    user="bankapp" password="StrongPwd!42" database="banking"/>
<email:smtp-connection host="smtp.gmail.com" port="587"
    user="alerts@example.com" password="abcd efgh ijkl mnop"/>
```

## Example values (Windows)

```xml
<file:connection workingDir="C:\BankApp\Transactions"/>
```

## Better: externalize them

Hardcoding works for a quick local run, but for production use Mule's secure properties.
Move every value above into `src/main/resources/config-dev.yaml` and reference them as
`${db.password}`, `${paths.transactions}`, etc. See the main `README.md` for the full setup.

## Folders you also need to create

The three folders referenced by the placeholders must exist on disk before the app starts:

1. `<transactions_folder_path>` — empty initially; you drop input CSVs here
2. `<archived_folder_path>`     — empty initially; processed files end up here
3. `<failed_records_folder_path>` — empty initially; invalid rows end up here

## Database

The MySQL schema and table must exist before the app starts:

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
