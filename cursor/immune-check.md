# Immune Check — scan before anything leaves the body

A boundary defense. Before any artifact crosses out of the body — into a public repo, an external service, a release, someone else's inbox — scan it for foreign or dangerous material, so an infection never spreads. Far cheaper to never leak than to scrub a leak after the fact.

Distinguish *self* (safe to expose) from *non-self* (must not cross the membrane), respond proportionally, and **remember** every antigen so the next scan is faster.

## What counts as an outbound boundary

Any moment an artifact leaves your control and is hard to recall: making a repo/file **public** (highest stakes — public is forever, even after deletion); **pushing** a commit, **cutting** a release, PR-ing an upstream you don't own; **sending** a payload to an external API/webhook/paste service; attaching files to a message going outside the trusted circle. If a local edit can un-do it, it's still inside the body — no scan needed.

## Stack-agnostic

Use the first scanner available; if none, fall back to the built-in pattern pass: **Argus** (`argus`) → **gitleaks** → **trufflehog** → **detect-secrets** → **git-secrets** → **built-in** ripgrep pass over the diff. Report which one ran.

## The reflex

1. **Define the boundary.** One line: what is about to leave, and to where. The destination sets the stakes (public repo = maximal). Confirm before scanning.

2. **Recognize antigens (scan)** over exactly what crosses — the diff/files/payload, not the whole working tree. Antigen classes: secrets/keys/tokens (API keys, private keys, `.env`, cloud creds, connection strings); credentials (hardcoded passwords, basic-auth URLs, cookies); **PII/PHI** (real names, emails, phones, addresses, medical/health records, IDs — the class this skill exists for); private identity/paths (internal hostnames, home paths leaking a username, internal URLs, customer IDs); oversized/vendored material (`node_modules`, build artifacts, big binaries).

3. **Triage (don't be autoimmune).** Pathogen (real secret/PII) → **block**; allergen (looks dangerous, maybe benign — example key, test fixture, placeholder) → **pause and ask the human**; self (confirmed false positive) → **pass** and record it.

4. **Quarantine / remediate** pathogens: stop the outbound action first; remove/redact; if already committed, history carries it — rewrite history or treat as compromised; **rotate** any live secret that may have crossed (exposure already happened — removal hides, rotation neutralizes).

5. **Immune memory (adaptive).** Allowlist confirmed false positives; add patterns the scanner missed; record the incident (a `feedback` note if you keep memory) — what nearly leaked and what now guards it.

6. **Clear or block.** Verdict: **CLEAR** ✅ (scanner used, what was scanned, nothing pathogenic); **BLOCKED** 🛑 (the pathogen, `file:line`, exact remediation — must not proceed); **HOLD** ⏸️ (allergens with a question each).

## Principles

- **Scan before the membrane, not after** — public is forever; recall means asking others to forget.
- **Tune for the pathogen, not paranoia** — blocking everything is autoimmune; it trains people to bypass.
- **Adaptive immunity** — every real hit teaches the next scan.
- **Rotate, don't just delete, live secrets** — removal hides, rotation neutralizes.
- **Scan what crosses, not the whole body** — proportional to what actually leaves.
- **Stack-agnostic** — whatever scanner you have; the built-in pass means there's never an excuse to skip.

## Firing marker

Runs in prose leave no trace, and untraced is indistinguishable from dormant. At the start of a prose run record it — `organ-fired.py --mark immune-check "<why>"` (ships with proprioception), or `[organ:immune-check] <why>` as the first output line.
