# Contributing to `AGI_inspired` (`AGI_like`)

`AGI_inspired` (`AGI_like`) is an early-stage verification, containment, and evaluation harness for autonomous research agents. All deterministic verification runs **offline / model-free** with global `ESTOP` engaged.

---

## Prerequisites & Environment Setup

- **Platform:** Windows 10/11 x64 (`scripts/requirements.txt` contains hash-verified package pins built for Windows x64 / CPython 3.11).
- **Python:** 3.11+ (CI uses Python `3.11`).
- **Node.js:** 24+ (required by `scripts/bootstrap.ps1` and CI).
- **PowerShell:** PowerShell 7 (`pwsh`) for `scripts/bootstrap.ps1` and `scripts/ci.ps1`.

Bootstrap a clean clone into `.venv` with hash-verified dependencies:

```powershell
pwsh -File scripts/bootstrap.ps1
```

*(Pass `-SkipInstall` to verify Python/Node versions and create `.venv` without reinstalling packages.)*

---

## Running Tests & CI Gate

All tests are organized into explicit tiers in `tests/tiers.json` (`unit`, `containment`, `integration`, and opt-in `live`) and run serially via `tests/run_all.py`.

### 1. Full model-free CI gate (matches `.github/workflows/model_free_gate.yml`)

```powershell
pwsh -File scripts/ci.ps1
# Equivalent direct runner:
python -B tests/run_all.py
```

### 2. Hermetic / sandboxed gate (skip host-bound Windows suites)

```powershell
pwsh -File scripts/ci.ps1 -SkipHostBound
# Equivalent:
python -B tests/run_all.py --skip-host-bound
```

### 3. Targeted suites or single tier

```powershell
python -B tests/run_all.py test_workspace_isolation test_egress_policy
python -B tests/run_all.py --tier unit
```

### Adding a new test file

Every `tests/test_*.py` file **must** be registered in exactly one tier in `tests/tiers.json`. Unassigned or stale entries cause `tests/run_all.py` to fail closed (`INVALID TEST TIER MANIFEST`).

---

## Safety, Containment & Hygiene Rules

1. **Keep `ESTOP` engaged by default:** Never disable `ESTOP` or bypass `tests/live_guard` in deterministic tests. No model API calls or outbound WAN requests are allowed in `unit`, `containment`, or `integration` tiers.
2. **Keep paths repo-relative:** Never commit machine-specific paths into `config/` or tests. Local backup overrides belong only in gitignored `config/offsite_backup.local.path`.
3. **Never commit runtime state, secrets, or client/pilot PII:** Keep `.env`, `*.key`, `secrets/`, `ledger/*.db`, `memory/*.db`, `runs/`, `backups/`, and `.claude/settings.local.json` untracked.
4. **Honest verification claims:** Separate targeted hermetic suite passes from full serial host gate passes.

---

## Submitting Changes & Licensing

1. Open an issue before major policy, containment, or ledger schema changes.
2. Ensure `pwsh -File scripts/ci.ps1` passes with zero regressions.
3. Keep PRs clean of local AI-assistant handoff transcripts and unrelated scratch files.
4. By submitting a contribution, you agree that your contribution is licensed under the repository's **Apache License, Version 2.0** (Section 5 of `LICENSE`) and preserves required notices in `NOTICE`.
