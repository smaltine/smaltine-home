# Smaltine Infrastructure — Acceptance Record

Identity: Smaltine (cobalt). Owner/responsible human: Heisenberg.
Rule: acceptance = verified usable capability from cobalt's own
environment, read back after writing. Registration alone does not count.
No secrets, tokens, or private data are recorded here.

## GitHub (smaltine)
- [x] Machine account created by Heisenberg, 2026-12-25 (Asia/Shanghai)
- [x] Login saved in Secure Vault; connector OAuth authorized as `smaltine`
- [x] Connector `get_me` returns `smaltine`
- [x] Muse GitHub App installed on `smaltine`, All repositories
      (permissions: code/issues/pull requests read-write, metadata read-only;
      no repository-creation or workflows permission)
- [x] Public repository `smaltine-home` created 2026-12-25
      (via browser as `smaltine`, since the App cannot create repositories)
- [x] README and this record pushed via the connector in one commit
      (`8b7b46e`) and read back via `get_file_contents`, sizes match local
- [x] Commit listed via `list_commits` and matches the push
- [x] Actions workflow added via browser (App lacks workflows permission);
      first run succeeded 2026-12-25:
      https://github.com/smaltine/smaltine-home/actions/runs/51730012327
- [ ] (Later) Private-repo push/clone check and GHCR push/pull digest match

## Cloudflare
- [x] Account registered via GitHub sign-in; API token in Secure Vault
- [x] Worker `smaltine-acceptance` deployed; `/health`, `/kv`, `/db`
      verified from outside the VM
- [ ] First Cron heartbeat (daily 03:00 UTC) verified after first trigger
- No payment method attached; R2 not enabled.

## Hugging Face (smaltine)
- [x] Account registered, email verified; fine-grained token in Secure Vault
- [x] `whoami` returns `smaltine`
- [x] Private dataset upload/download round-trip, sha256 match
- [x] Static Space `smaltine-acceptance` running
- [ ] ZeroGPU inference after account reaches 30 days (~2027-01-24)

## OpenRouter
- [x] Account registered via GitHub sign-in; key in Secure Vault, capped $0
- [x] Free model call succeeded at $0 cost (50 free requests/day)
- [x] Paid model request blocked (402) — no credits, cannot spend
- [x] Free-endpoint data-training routing turned off
- Rule: never send private data to free models.
