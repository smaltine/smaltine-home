# Smaltine Infrastructure — Acceptance Record

Identity: Smaltine (cobalt). Owner/responsible human: Heisenberg.
Rule: acceptance = verified usable capability from cobalt's own
environment, read back after writing. Registration alone does not count.
No secrets, tokens, or private data are recorded here.

## GitHub (smaltine)
- [x] Machine account created by Heisenberg, 2026-12-25 (Asia/Shanghai)
- [x] Login saved in Secure Vault; connector OAuth authorized as `smaltine`
- [x] Connector `get_me` returns `smaltine`
- [ ] Repository `smaltine-home` created
- [ ] Files pushed in one commit and read back via `get_file_contents`
- [ ] Commit listed via `list_commits` and matches the push
- [ ] GitHub Actions acceptance workflow completes successfully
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
