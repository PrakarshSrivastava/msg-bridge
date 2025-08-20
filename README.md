# msg-bridge (Phase 1 Foundation)

## Quickstart (Windows, PowerShell)
```powershell
# inside the repo
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
pip install -r services\hello\requirements.txt
pre-commit install
pytest
docker compose -f ops\docker-compose.yml up --build -d
curl.exe http://localhost:3000/health
