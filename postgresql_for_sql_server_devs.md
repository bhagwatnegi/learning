# PostgreSQL for SQL Server Developers 🐘

This guide highlights the key differences and similarities between SQL Server and PostgreSQL to make your transition smoother.

## 1. Basic Concepts and Architecture 🏗️

In SQL Server, we often think of the **Instance** as the top-level container. In Postgres, that equivalent is the **Cluster**. The biggest mental shift is how they handle the layers below.

| Level | SQL Server | PostgreSQL | Key Difference |
| :--- | :--- | :--- | :--- |
| **Top Level** | **Instance** (e.g., `MSSQLSERVER`) | **Cluster** (Managed by `postgres` process) | A Postgres cluster can hold many databases but runs as one service. |
| **Middle Level** | **Database** (e.g., `SalesDB`) | **Database** (e.g., `sales_db`) | In SQL Server, you can query across DBs easily. In Postgres, you generally stay within one DB. |
| **Organization** | **Schema** (Default: `dbo`) | **Schema** (Default: `public`) | Postgres schemas are used more aggressively for organization since cross-DB queries are restricted. |

## 2. Tooling and Setup 🛠️

* **SQL Server:** Typically managed via SQL Server Management Studio (SSMS).
* **PostgreSQL:** * **pgAdmin 4:** The standard GUI, running as a web application (even locally).
    * **psql:** The powerful interactive command-line terminal.
    * **Azure Data Studio:** Supports PostgreSQL via official extensions.
* **Connection:** Postgres defaults to port **5432** (SQL Server uses 1433). The default administrative database is `postgres` (similar to `master`).

## 3. Core Differences: Syntax and Data Types 🔠

### Syntax Comparison

| Feature | SQL Server | PostgreSQL | Notes |
| :--- | :--- | :--- | :--- |
| **String Concatenation** | `+` | `||` | e.g., `'Hello' || ' ' || 'World'` |
| **Identity Columns** | `IDENTITY(1,1)` | `SERIAL` or `GENERATED ALWAYS AS IDENTITY` | `SERIAL` creates a sequence under the hood. |
| **Top N** | `SELECT TOP (N) ...` | `SELECT ... LIMIT N` | `LIMIT` goes at the end of the query. |
| **String Functions** | `LEN`, `SUBSTRING` | `length`, `substring` | Postgres usually prefers lowercase for built-in functions. |
| **Date Functions** | `GETDATE()`, `DATEADD` | `NOW()`, `+ interval` | e.g., `NOW() + interval '1 day'` |
| **Temporary Tables** | `#temp` or `##temp` | `CREATE TEMP TABLE` | Temp tables are dropped automatically at the end of the session. |
| **Case Sensitivity** | Case-insensitive usually | **Case-sensitive** | Unquoted identifiers are folded to lowercase. `"Users"` is different from `users`. |

### Data Types

* **Numbers:** `INT` -> `INTEGER`, `DECIMAL` -> `NUMERIC`.
* **Text:** `VARCHAR`, `NVARCHAR` -> `VARCHAR`, `TEXT`. (Note: `TEXT` is heavily optimized in Postgres and is the preferred type for strings of unknown length).
* **Booleans:** `BIT` -> `BOOLEAN` (`true`/`false`).
* **Special:** `JSONB` provides massive flexibility for querying and indexing JSON documents natively.

## 4. Transactions and Concurrency 🚦

* **SQL Server:** Often uses implicit transactions.
* **PostgreSQL:** Uses explicit transaction management. You must use `BEGIN;`, `COMMIT;`, and `ROLLBACK;`. 
* **Concurrency:** Postgres uses MVCC (Multi-Version Concurrency Control) heavily, meaning readers do not block writers, and writers do not block readers.

## 5. Programmability (Functions vs. Stored Procedures) ⚙️

* **SQL Server:** Relies heavily on `CREATE PROCEDURE` using T-SQL.
* **PostgreSQL:** Uses `CREATE FUNCTION` (or `CREATE PROCEDURE` in newer versions) using **PL/pgSQL**. Functions in Postgres can easily return tables or scalar values.

```sql
-- Example PL/pgSQL Function
CREATE OR REPLACE FUNCTION get_customer_name(customer_id INT)
RETURNS VARCHAR AS $$
DECLARE
    customer_name VARCHAR;
BEGIN
    SELECT name INTO customer_name FROM customers WHERE id = customer_id;
    RETURN customer_name;
END;
$$ LANGUAGE plpgsql;