# Step 1: Project setup

**Goal:** a clean repo with a working Python environment and one passing test.

## Done
- Folder structure created (empty folders hold `.gitkeep`; files appear in their own steps)
- `pyproject.toml` with `src/` layout and pytest config
- `.gitignore` that blocks keys, venv and generated output
- Smoke test `tests/test_smoke.py`

## Run
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e . pytest ruff
pytest
```

## Commit
```powershell
git add .
git commit -m "Step 1: project skeleton and setup"
git tag step-01
```

## Next
Step 2: crypto asset data model.
