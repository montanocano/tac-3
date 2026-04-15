# Chore: Replace Print Statements with Python Logging

## Chore Description
Replace all `print()` calls in the server codebase with Python's standard `logging` module. Each print statement should be replaced with the appropriate log level: `logger.info()` for success/informational messages and `logger.error()` for error messages. The traceback double-print pattern (`print(f"[ERROR] ...")` followed by `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")`) should be collapsed into a single `logger.error(..., exc_info=True)` call. All log output must go to **stdout** (not stderr). The `[SUCCESS]` and `[ERROR]` prefix tags should be dropped — log level conveys that information. Message content must otherwise be preserved exactly.

## Relevant Files
Use these files to resolve the chore:

- **`app/server/server.py`** — Contains 17 print statements across all API endpoints. This is the primary file to update.
- **`app/server/main.py`** — Contains one `print("Hello from server!")` call that must be replaced with `logger.info()`.
- **`app/server/core/file_processor.py`** — No print statements; no changes needed.
- **`app/server/core/llm_processor.py`** — No print statements; no changes needed.
- **`app/server/core/sql_processor.py`** — No print statements; no changes needed.
- **`app/server/core/insights.py`** — No print statements; no changes needed.

### New Files
- **`app/server/core/logging_config.py`** — New module that configures the root logger once (stream handler pointing to `sys.stdout`, level `INFO`, standard format). All other modules import `get_logger()` from here to obtain a named logger.

## Step by Step Tasks

### Step 1: Create `app/server/core/logging_config.py`
- Create a new file `app/server/core/logging_config.py` with a `get_logger(name: str) -> logging.Logger` helper.
- Configure the root logger **once** with:
  - A `logging.StreamHandler(sys.stdout)` so all output goes to stdout.
  - Level `logging.INFO`.
  - Format: `"%(asctime)s - %(name)s - %(levelname)s - %(message)s"`.
- Use a module-level `_configured` guard (or `logging.getLogger` idempotency) so calling `get_logger()` multiple times does not add duplicate handlers.
- Example implementation:
  ```python
  import logging
  import sys

  def get_logger(name: str) -> logging.Logger:
      logger = logging.getLogger(name)
      if not logging.root.handlers:
          handler = logging.StreamHandler(sys.stdout)
          handler.setLevel(logging.INFO)
          formatter = logging.Formatter("%(asctime)s - %(name)s - %(levelname)s - %(message)s")
          handler.setFormatter(formatter)
          logging.root.addHandler(handler)
          logging.root.setLevel(logging.INFO)
      return logger
  ```

### Step 2: Update `app/server/server.py`
- Add `import logging` at the top (or rely on `get_logger` import).
- Add `from core.logging_config import get_logger` import.
- Remove the `import traceback` statement (no longer needed once `exc_info=True` is used).
- Add module-level logger: `logger = get_logger(__name__)`.
- Replace every print statement following the mapping below. Each pair of prints (`[ERROR] <msg>` + `[ERROR] Full traceback:...`) becomes a **single** `logger.error(...)` call with `exc_info=True`:

  | Original print | Replacement |
  |---|---|
  | `print(f"[SUCCESS] File upload: {response}")` | `logger.info(f"File upload: {response}")` |
  | `print(f"[ERROR] File upload failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"File upload failed: {str(e)}", exc_info=True)` |
  | `print(f"[SUCCESS] Query processed: SQL={sql}, rows={len(result['results'])}, time={execution_time}ms")` | `logger.info(f"Query processed: SQL={sql}, rows={len(result['results'])}, time={execution_time}ms")` |
  | `print(f"[ERROR] Query processing failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"Query processing failed: {str(e)}", exc_info=True)` |
  | `print(f"[SUCCESS] Schema retrieved: {len(tables)} tables")` | `logger.info(f"Schema retrieved: {len(tables)} tables")` |
  | `print(f"[ERROR] Schema retrieval failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"Schema retrieval failed: {str(e)}", exc_info=True)` |
  | `print(f"[SUCCESS] Insights generated for table: {request.table_name}, insights count: {len(insights)}")` | `logger.info(f"Insights generated for table: {request.table_name}, insights count: {len(insights)}")` |
  | `print(f"[ERROR] Insights generation failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"Insights generation failed: {str(e)}", exc_info=True)` |
  | `print(f"[SUCCESS] Health check: OK, {len(tables)} tables, uptime: {uptime}s")` | `logger.info(f"Health check: OK, {len(tables)} tables, uptime: {uptime}s")` |
  | `print(f"[ERROR] Health check failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"Health check failed: {str(e)}", exc_info=True)` |
  | `print(f"[SUCCESS] Table deleted: {table_name}")` | `logger.info(f"Table deleted: {table_name}")` |
  | `print(f"[ERROR] Table deletion failed: {str(e)}")` + `print(f"[ERROR] Full traceback:\n{traceback.format_exc()}")` | `logger.error(f"Table deletion failed: {str(e)}", exc_info=True)` |

### Step 3: Update `app/server/main.py`
- Add `from core.logging_config import get_logger` import.
- Add module-level logger: `logger = get_logger(__name__)`.
- Replace `print("Hello from server!")` with `logger.info("Hello from server!")`.

### Step 4: Run Validation Commands
- Execute every command listed in the **Validation Commands** section below and confirm zero failures.

## Validation Commands
Execute every command to validate the chore is complete with zero regressions.

- `cd app/server && uv run pytest` — Run server tests to validate the chore is complete with zero regressions.
- `grep -rn "print(" app/server --include="*.py" | grep -v ".venv"` — Confirm zero print statements remain in server source files.
- `grep -rn "import traceback" app/server --include="*.py" | grep -v ".venv"` — Confirm the `traceback` import has been removed from `server.py`.

## Notes
- `exc_info=True` on a `logger.error()` call automatically appends the current exception traceback to the log record — equivalent to the old two-print pattern but in a single structured call.
- The `traceback` stdlib import in `server.py` is only used for `traceback.format_exc()`. Once replaced with `exc_info=True` it can be removed entirely.
- Do **not** suppress uvicorn's own access/error logs — only our application-level prints are in scope.
- All error handlers in `server.py` are inside `except` blocks, so `exc_info=True` will always capture a live exception context.
