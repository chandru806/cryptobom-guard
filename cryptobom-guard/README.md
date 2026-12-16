# CryptoBOM-Guard

Automated Cryptographic Inventory & Crypto-Agility Engine.
Infotact Solutions internship project (Ref. ITS/CS/1368), 5 Dec 2026 - 5 Jan 2027.

CryptoBOM-Guard discovers cryptographic assets (algorithms, keys, certificates, protocols,
libraries) in code, configs and network endpoints, writes a CycloneDX CBOM, scores risk, and
recommends crypto-agile migration paths (including post-quantum options).

## Status

Built step by step. See [docs/roadmap.md](docs/roadmap.md) and the notes in `docs/steps/`.

- [x] Step 1: project skeleton

## Quick start (VS Code, PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e . pytest ruff
pytest
```

Linux/Mac: activate with `source .venv/bin/activate`.

## Safety

Scan only systems you own or have written permission to test. The tool reads metadata only
and must never store or print private keys.
