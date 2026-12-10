---
name: "neuroeclipse-start"
description: "Find the right NeuroEclipse repo and follow the team rules. Use before opening any NeuroEclipse repo, or when asked about App 1 (dev HQ), App 2 — Agent Long-Term Memory Vault, the Research Vault, the two AI teams or company notes."
metadata:
  author: "danial"
  version: "1.2"
---

# NeuroEclipse: start here

## Find the right repo

Repo names do not match their contents. Never guess from the name.

| Looking for | Repo |
| --- | --- |
| App 1 (dev HQ, 12 AI slots, hub) | `blueberrydm21-create/neuroeclipse-v2` (read `HANDOFF_FOR_CODEX.md` first) |
| App 2 — Agent Long-Term Memory Vault (Research Vault) | Same GitHub repo as before; exact name on https://neuro-eclipse-research.mintlify.app/app-2 (Python package `neuroeclipse_vault`) |
| Old phone app (Capacitor + Vite, no number) | `blueberrydm21-create/neuroeclipse` |
| Company notes and full rules | `blueberrydm21-create/neuroeclipse-notes` (start in `00-read-first/`) |
| This docs site (not an app) | `blueberrydm21-create/app` |

Empty, do not look for code: `neuroeclipse-apps`, `mvp`, `neuroeclipse-brain`, `neuroeclipseresearch`, `neurolabs`, `neuroeclipse/neuroeclipse-core`, `neuroeclipse/destroyed`.

Full table: [https://neuro-eclipse-research.mintlify.app/repo-map](https://neuro-eclipse-research.mintlify.app/repo-map)

## Start App 2 — Agent Long-Term Memory Vault (Windows)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m neuroeclipse_vault --data <existing data folder> serve
```

Only run `init` if no data folder exists yet. Never run `init` on existing data.

## Rules

1. Read, check and draft freely. Ask Danial before running, installing, changing, deleting, pushing or spending.
2. Explain each command in one line and wait for a yes.
3. Never print or store keys, tokens or passwords.
4. Never delete. Move to `_to_delete` and tell Danial.
5. Own branch per agent. No `git add .`, no push to `main`, no `--force`, no `git config --global`.
6. Work only inside `D:\Muse_Workspace` on Danial's PC.
7. Label anything not run as NOT TESTED.

Full rules: [https://neuro-eclipse-research.mintlify.app/agent-rules](https://neuro-eclipse-research.mintlify.app/agent-rules)
