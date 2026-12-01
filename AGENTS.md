# AGENTS.md — secure-file-sharing

**Read first.** The owner's rules for every project (mandatory checklists, synchronisation at the start and end of every session, standing rules) are in `AGENTS-master.md`, in the owner's private repository `agents-rules`, cloned at `~/agents-rules` on each of the owner's computers and loaded automatically by the global `~/.claude/CLAUDE.md`. Apply them before anything else. If they are not in your context, read `~/agents-rules/AGENTS-master.md` first; if you cannot, ask the owner before working. This file only holds what is specific to this project.

## This project

- **What it is**: SecureShare, end-to-end encrypted file sharing over the local network (AES-256 and RSA), desktop interface.
- **Category**: Personnel; public repository: nothing private may be written in it (no secret, no private matter).
- **Stack**: Python 3.11.4+ (needed for `tarfile` extraction filters), PyQt6, cryptography.
- **Install, run, test**:
  - `python -m venv .venv`, `.venv\Scripts\activate`, `pip install -r requirements.txt`, `python main.py`.
  - Runtime files are never committed (`.gitignore`): `users.json`, `logs.json`, `device_names.json`, `keys/*.pem`, `shared_files/*`; `users.json.example` shows the format.
- **Branches**: work and test on `stg`; `main` is production and only receives work the owner has validated, merged from `stg` on the owner's OK. A push to `main` deploys: nothing.
- **Security scan**: `.github/workflows/security.yml` calls the shared kit `ApollonASM8977/security-kit` (gitleaks on the whole history, OSV-Scanner, Semgrep; read-only, pinned by commit) on every push to `stg` and `main`, every pull request, by hand, and on Mondays once the file is on the default branch; it fails when a secret is found. `.github/dependabot.yml` opens monthly update pull requests to `stg` (active only from the default branch). Report: `docs/agent/SECURITY_REPORT.md`, regenerated with `python security_report.py --only secure-file-sharing` from the security-kit folder.
- **Folder**: mini-PC `D:\My Project\Personnel\secure-file-sharing`; on another computer, `~/agents-rules/sync-all.cmd` clones it in the same place under that computer's root.
- **Where we are**: `README.md`; create `docs/agent/HANDOFF.md` (and the other traces of the master file) as soon as real work starts here.
- **Rules learned on this project**: none yet.
