# Bug: SQL Statements Not Using Parameterized Queries (SQL Injection Vulnerability)

## Bug Description
SQL statements across the server are constructed by directly interpolating user-controlled or externally-sourced values (table names, column names) into SQL strings using f-strings. This means any unsanitized input can alter the SQL query's structure, enabling SQL injection attacks. The README claims "SQL injection protection via keyword blocking," but this keyword blocklist is bypassable and does not protect internal queries that build SQL dynamically.

**Expected behavior:** All SQL identifiers (table names, column names) must be safely quoted, and all value parameters must use SQLite's `?` parameterized placeholders — never string concatenation or f-string interpolation with external input.

**Actual behavior:** f-strings and string formatting are used to embed `table_name` and `col_name` directly into SQL, e.g.:
- `PRAGMA table_info({table_name})`
- `SELECT COUNT(*) FROM {table_name}`
- `SELECT COUNT(DISTINCT {col_name}) FROM {table_name}`
- `DROP TABLE IF EXISTS {table_name}`

## Problem Statement
Three files contain unsafe SQL construction:
1. `app/server/core/sql_processor.py` — interpolates `table_name` into `PRAGMA` and `COUNT(*)` queries.
2. `app/server/core/insights.py` — interpolates both `table_name` and `col_name` into every analytics query.
3. `app/server/server.py` — interpolates `table_name` into a `DROP TABLE` statement.

SQLite's `?` placeholder only works for **values**, not **identifiers** (table/column names). The correct fix for identifiers is to wrap them in double-quotes and escape any embedded double-quotes by doubling them (standard SQL quoting). A shared `quote_identifier` helper will be added to `sql_processor.py` and reused everywhere.

## Solution Statement
1. Add a `quote_identifier(name: str) -> str` helper in `sql_processor.py` that wraps an identifier in double-quotes and escapes embedded double-quotes (`"` → `""`).
2. Replace every f-string/format-based interpolation of `table_name` and `col_name` in `sql_processor.py`, `insights.py`, and `server.py` with calls to `quote_identifier`.
3. Any query that uses actual **values** (not identifiers) already present in the code should use `?` parameterized placeholders — audit and confirm the existing parameterized usage in `server.py` (`delete_table`) is correct.
4. Update tests to cover the new `quote_identifier` function and verify that SQL injection via table/column names is rejected.

## Steps to Reproduce
```python
# Inject via table_name in /api/insights endpoint
import requests
# Payload: table_name = 'users; DROP TABLE users; --'
requests.post("http://localhost:8000/api/insights", json={"table_name": 'users"; DROP TABLE users; --', "column_names": []})
# Without the fix, this interpolates directly into PRAGMA and SELECT statements.
```

## Root Cause Analysis
All three files use Python f-strings to build SQL strings at runtime:

- **`insights.py`**: `cursor.execute(f"PRAGMA table_info({table_name})")` — `table_name` comes directly from the API request body (`InsightsRequest`), which is pure user input. Same applies to every subsequent query in `generate_insights` that embeds `table_name` and `col_name`.
- **`sql_processor.py`**: `cursor.execute(f"PRAGMA table_info({table_name})")` and `cursor.execute(f"SELECT COUNT(*) FROM {table_name}")` — `table_name` comes from iterating `sqlite_master` results, which while internal, is still unsafe practice and can be abused if table names contain special characters.
- **`server.py`**: `cursor.execute(f"DROP TABLE IF EXISTS {table_name}")` — `table_name` comes from the URL path parameter. An `isalnum` check exists but it uses `replace('_', '')` before the check, meaning the raw name still hits the f-string if `isalnum` passes on the stripped version (this logic is fragile and easy to bypass in edge cases). The f-string should be replaced entirely.

The root cause is the absence of a proper identifier quoting strategy. Because SQLite's `?` only works for values, identifiers require explicit quoting: wrapping in `"..."` with internal `"` doubled to `""`.

## Relevant Files

- **`app/server/core/sql_processor.py`** — Contains `get_database_schema` which builds `PRAGMA table_info({table_name})` and `SELECT COUNT(*) FROM {table_name}` using f-strings. Also the right place to define the shared `quote_identifier` helper.
- **`app/server/core/insights.py`** — Contains `generate_insights` which builds six separate SQL queries using f-string interpolation of both `table_name` and `col_name`.
- **`app/server/server.py`** — Contains `delete_table` endpoint which builds `DROP TABLE IF EXISTS {table_name}` using an f-string.
- **`app/server/tests/core/test_sql_processor.py`** — Existing tests for `sql_processor.py`; needs new tests for `quote_identifier` and SQL injection prevention.

## Step by Step Tasks

### 1. Add `quote_identifier` helper to `sql_processor.py`
- Add the following function near the top of `sql_processor.py`, after the imports:
  ```python
  def quote_identifier(name: str) -> str:
      """Safely quote a SQL identifier (table or column name) to prevent injection."""
      return '"' + name.replace('"', '""') + '"'
  ```
- Export it so other modules can import it.

### 2. Fix `get_database_schema` in `sql_processor.py`
- Replace:
  ```python
  cursor.execute(f"PRAGMA table_info({table_name})")
  ```
  with:
  ```python
  cursor.execute(f"PRAGMA table_info({quote_identifier(table_name)})")
  ```
- Replace:
  ```python
  cursor.execute(f"SELECT COUNT(*) FROM {table_name}")
  ```
  with:
  ```python
  cursor.execute(f"SELECT COUNT(*) FROM {quote_identifier(table_name)}")
  ```

### 3. Fix all queries in `insights.py`
- Import `quote_identifier` from `core.sql_processor`.
- In `generate_insights`, replace every f-string that embeds `table_name` or `col_name`:
  - `cursor.execute(f"PRAGMA table_info({table_name})")` → `cursor.execute(f"PRAGMA table_info({quote_identifier(table_name)})")`
  - `cursor.execute(f"SELECT COUNT(DISTINCT {col_name}) FROM {table_name}")` → use `quote_identifier` for both identifiers
  - `cursor.execute(f"SELECT COUNT(*) FROM {table_name} WHERE {col_name} IS NULL")` → use `quote_identifier` for both identifiers
  - The numeric `MIN/MAX/AVG` query → use `quote_identifier` for both identifiers
  - The most-common-values query → use `quote_identifier` for both identifiers

### 4. Fix `delete_table` in `server.py`
- Import `quote_identifier` from `core.sql_processor`.
- Replace:
  ```python
  cursor.execute(f"DROP TABLE IF EXISTS {table_name}")
  ```
  with:
  ```python
  cursor.execute(f"DROP TABLE IF EXISTS {quote_identifier(table_name)}")
  ```

### 5. Update tests in `test_sql_processor.py`
- Add import: `from core.sql_processor import quote_identifier`
- Add test class `TestQuoteIdentifier`:
  - `test_simple_name` — `quote_identifier("users")` returns `'"users"'`
  - `test_name_with_double_quote` — `quote_identifier('bad"name')` returns `'"bad""name"'`
  - `test_injection_attempt` — `quote_identifier('users; DROP TABLE users; --')` returns a safely-quoted string that does NOT execute as multiple statements
- Add test `test_execute_sql_safely_does_not_concatenate_user_input` — verify keyword-blocked queries still return errors (regression check).

### 6. Run validation commands
- Run the full test suite to confirm zero regressions.

## Validation Commands

```bash
# Run all server tests
cd app/server && uv run pytest

# Run only sql_processor tests
cd app/server && uv run pytest tests/core/test_sql_processor.py -v

# Confirm injection via table_name is neutralized (manual smoke test)
cd app/server && uv run python -c "
from core.sql_processor import quote_identifier
payload = 'users\"; DROP TABLE users; --'
quoted = quote_identifier(payload)
print('Quoted identifier:', quoted)
assert quoted == '\"users\"\"; DROP TABLE users; --\"', f'Unexpected: {quoted}'
print('PASS: injection payload is safely quoted')
"
```
- `cd app/server && uv run pytest` — Run server tests to validate the bug is fixed with zero regressions

## Notes
- SQLite's `?` placeholder works **only for values**, not identifiers (table/column names). Identifier quoting (double-quotes, with `"` escaped as `""`) is the correct approach for dynamic identifiers per the SQL standard.
- The existing `isalnum` check in `delete_table` in `server.py` is kept as a secondary defense but the f-string must still use `quote_identifier` — defense in depth.
- The AI-generated SQL executed in `execute_sql_safely` is not being modified: that function receives a fully-formed SQL string from the LLM, which is a separate trust boundary concern (the existing keyword blocklist handles it). The bug fix scope is limited to server-side SQL construction using string concatenation.
- No new libraries are needed. `quote_identifier` is implemented with pure Python string operations.
