# py-port-fastapi-uvicorn

FastAPI started with **`uvicorn main:app --port 9000`** in the Procfile.

## Expected on deploy
**Port inference → 9000 via the uvicorn `... port=N` regex.** The platform's
uvicorn regex should pick up the explicit `--port 9000` (not the FastAPI default
8000). Verify the inferred port is 9000.

## Run
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 9000
```
