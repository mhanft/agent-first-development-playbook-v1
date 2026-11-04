# Security Skills

Third-party Claude Code skills that the **security reviewer** (see [`review-agents.md`](review-agents.md)) and CC use on every project. Source: Snyk's "top Claude skills for cybersecurity" roundup (2026-03-30), filtered for what fits an SDLC rather than a pentest engagement.

## Adopted (installed per project via `.claude/settings.json`)

| Plugin | Marketplace | Used for | SDLC step |
|---|---|---|---|
| `differential-review` | `trailofbits` | Security review of a git diff — blast radius, regressions to security controls | Diff-stage security reviewer (every change that touches a security surface) |
| `insecure-defaults` | `trailofbits` | Fail-open config, hardcoded/fallback secrets, default creds, debug flags | Diff stage when config/auth changes; periodic full audit |
| `sharp-edges` | `trailofbits` | Footgun APIs and error-prone designs (crypto, auth, config) | Diff stage on new API/library usage |
| `variant-analysis` | `trailofbits` | After a bug is found, hunt for the same root cause elsewhere | Whenever a security bug is fixed — run before closing the ticket |
| `static-analysis` | `trailofbits` | CodeQL + Semgrep + SARIF parsing | Pre-release / periodic full scan (heavy — not per-diff) |
| `owasp-security` | `agamm` | OWASP Top 10:2025, ASVS 5.0, LLM/Agentic Top 10 checklists | Baseline for the security reviewer; Scope-mode design review |

**Prerequisites for `static-analysis` only:** the `codeql` CLI and/or `semgrep` must be installed on the machine (`pip install semgrep`; CodeQL from GitHub's releases). Neither is installed on the operator's machine as of 2026-11-03. The other five plugins need nothing extra. The Trail of Bits scripts are bash — on Windows, run Claude Code with Git Bash available.

## Deliberately not adopted

| Skill | Why not |
|---|---|
| SecSkills (`trilwu/secskills`), Awesome Claude Skills Security | Offensive/pentest tooling (privesc, persistence, web-shells, password lists). Wrong tool for a build SDLC and carries misuse risk; use only inside an authorized, scoped engagement, never as a default. |
| Snyk Fix, Snyk Learning Path | Require a Snyk account / Snyk MCP server. Revisit if the operator adopts Snyk — a paid-tool decision, not a default. |
| Trail of Bits `building-secure-contracts`, `yara-authoring` | Blockchain / malware-analysis niches. Enable per project only if relevant. |
| `dralgorhythm/claude-agentic-framework` security skills | Overlaps OWASP + differential-review; part of a 74-skill framework with unclear maintenance. Revisit for `threat-modeling` (STRIDE) if Scope-mode reviews need it. |

## Vetting record

The article itself notes Snyk's ToxicSkills research (prompt injection / malicious payloads in a meaningful share of public skills). So nothing was installed unread. On 2026-11-03 the adopted plugins were cloned shallow and audited:

- **Checked:** every `SKILL.md`/command/agent for `allowed-tools`; all scripts for network, credential-store, `eval`, and exfil patterns; presence of hooks (none).
- **Findings:** no hooks, no credential access, no outbound calls. Tool grants are as expected (`Bash` on codeql / semgrep / differential-review / insecure-defaults; `sharp-edges` is read-only). The only network surface is Semgrep fetching rulesets from https git URLs the *user* supplies.
- **Vetted commits:** `trailofbits/skills@711af095215ad4ecde5b90cd1d0124b3f1c4ca9e`, `agamm/claude-code-owasp@1ae29cb22518560e3625d77f2ae64f61647d9201`.
- **Caveat:** the settings template tracks each repo's default branch, so updates are *not* covered by this vetting. Re-run the audit (diff against the vetted commit) before trusting a materially changed version. Plugin skills run with the agent's permissions — treat an update as a dependency bump.
- The article lists the OWASP repo's license as "unspecified"; the repo ships an MIT `LICENSE`.

## Using them in a project

Skills are invoked by the **security reviewer subagent**, not by the orchestrator (who never touches source). Typical calls: `/differential-review` on the diff, `/insecure-defaults:audit`, the `sharp-edges` and `owasp-security` skills auto-trigger on matching work, `/variant-analysis` after a security fix. Their output goes verbatim into the return file like any other reviewer finding. Zero findings is not proof of clean code — the reviewer's verdict should say what was and wasn't covered.

## What enforces this

Honest picture: the agent-side use is **process-enforced, not mechanically enforced** — it relies on CC briefing the security reviewer and on the orchestrator rejecting returns with no security verdict (`sdlc.md`, Step 2/3/review gate). Mechanical enforcement is the CI job `bootstrap/security.yml.template` (Semgrep on every PR + weekly), which runs regardless of agents. The two are complementary: CI catches known patterns reliably; the skills reason about intent and design.

**First-ticket check on every new project:** confirm the security reviewer's verdict names the skills it actually ran. If the subagent can't see the plugins, record it in `CLAUDE.md` → "Recorded limitations" and have the reviewer be briefed with the skill instructions inline.

**Not security-relevant:** non-code content (docs, copy, business artifacts) — these skills review code. The standing rule against pasting secrets still applies everywhere.

## Setup per project

**New projects:** bootstrap stamps it (see `bootstrap-procedure.md` step 3) — `bootstrap/claude-settings.json.template` → `<project>/.claude/settings.json`, committed.

**Existing projects (one time each):**
1. Copy `bootstrap/claude-settings.json.template` to `<project>/.claude/settings.json` (merge keys if the file exists).
2. Commit it.
3. Open Claude Code in the project and accept the trust prompt; plugins install on first trust. Verify with `/plugin` (all six enabled) and `/help` (the skills appear).

**Which scope?** Project-level (above) is the default: it's committed, so every clone and every agent session gets the same skills with no per-machine steps. User-level (`/plugin marketplace add trailofbits/skills` then install from `/plugin`) is only for personal ad-hoc use outside these projects. Cloud/CI sessions pick the skills up from the committed settings, which is why project-level is preferred.
