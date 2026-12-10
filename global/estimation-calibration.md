# Estimation Calibration

Accumulated (estimate, actual) data so future estimates improve. Appended at every ticket Close (see `../engineering/conventions.md`). Append-only structured data — not deduped; if it ever grows unwieldy, summarize old rows into rolling aggregates.

## How to use it

At Brief, derive a ticket's estimate by querying this log for the matching **work-type + operator** — don't guess fresh.

## Schema

One row per closed ticket:

| Field | Meaning |
|---|---|
| date | Close date |
| ticket | Ticket ID |
| operator | Who directed the work |
| work-type | One of the work-type tags below |
| estimate | Estimated work-time |
| work-time | Actual hands-on agent/operator time |
| wait-time | Calendar/blocked time (deploy approval, third party, human cycle) — tracked, never folded into work-time |
| variance-reason | One line: why actual diverged from estimate |

## Work-type tags

Seed set, tunable as real data accumulates: `pure-code`, `ci-quality-gate-friction`, `fresh-cloud-setup`, `external-integration`, `calendar-bottlenecked`.

## Log

_No entries yet — populated at each ticket Close._

| date | ticket | operator | work-type | estimate | work-time | wait-time | variance-reason |
|---|---|---|---|---|---|---|---|
| 2026-09-01 | MTC-2 | max | external-integration | n/a (pre-calibration ticket; connector build spanned prior sessions unrecorded) | ~1h (15m close-out + 45m OIDC pipeline activation) | ~1 day (deploy permission → operator grant + pipeline decision) | deploy blocked on permissions; operator chose to activate OIDC pipeline (scope addition) instead of manual deploy |
| 2026-09-03 | MTC-4 | max | pure-code | ~0.5 day | ~2.25h | ~1 day (blocked on MTC-3 review/merge) | two-pass checkpoint-0 + parallel module agents beat estimate; DropSuite live-verify deferred to MTC-3 F5 |
| 2026-10-15 | NPW-1 | max | fresh-cloud-setup | ~2.5h | ~0.7h (0.5h site + deploy, 0.2h self-host-fonts iteration) | ~0.85h (stray Cloudflare app removal, review gate, operator font decision) | site split scripted from an approved single-file prototype; secrets pre-set by operator; parallel sub-agents. Overestimated — static-site-from-prototype is closer to ~1h |
| 2026-10-15 | NPW-2 | max | external-integration | ~2h | ~1.3h | ~0.6h (Preview secrets missing, SMTP2GO key rotation, review gate, operator live E2E) | parallel server/client streams beat estimate; overrun items were operator-side config (secrets on Production only, wrong API key) + a stale-cached-JS diagnosis during live test |
| 2026-10-27 | W2F-1 | max | fresh-cloud-setup (local, no cloud) | ~1.5h | ~1.25h | ~0.3h (repo relocated mid-ticket; review gate) | bootstrap + Postgres/Alembic baseline + SSN guard; three-reviewer fixes inside the estimate. Local scaffold ≈ 1–1.5h |
| 2026-10-27 | W2F-16 | max | ci-quality-gate-friction | ~0.75h | ~1.4h | ~0.5h (operator merge approval, post-merge review) | first CI run on a new repo failed once (cp1252 byte from a Windows edit); review-fix pass added UTF-16/BOM scanning. First-CI tickets run ~2x estimate |
| 2026-10-27 | W2F-2 | max | pure-code | ~3h | not measured (CC gave no timestamps; ~3h wall-clock by orchestrator observation) | ~0.2h (review gate) | crypto + settings + unlock UI in one PR; three-reviewer pass added Host/origin checks. Future briefs require start/end timestamps |
| 2026-10-27 | W2F-3 | max | pure-code | ~2h | ~2.3h (CC estimate, not timed; incl. 20m rebase) | ~0.3h (merge ordering behind W2F-2) | wide PII scan + concurrency-safe chain grew scope slightly; parallel-branch rebase cost ~20m |
| 2026-10-27 | W2F-5 | max | pure-code (data-heavy) | ~2.5h | ~1.75h (CC estimate) | ~0.3h (review gate) | research done up front by orchestrator subagent made transcription fast; review pass caught a research grouping error (line 12) |
| 2026-10-27 | W2F-4 | max | pure-code | ~3.5h | ~0.2h wall clock (23:39–23:49Z, parallel subagents) + review | pending merge | first ticket with measured timestamps; wall clock far below estimate — calibrate pure-code schema work down |
| 2026-10-28 | W2F-6 | max | pure-code | ~5h | ~0.5h coding + ~0.5h review/fix (00:15–01:15Z wall clock, parallel subagents) | ~0.2h (operator ratification round) | large deterministic engine with strong brief + rules pack done in ~1h wall clock; parallel-subagent CC sessions run 5–10x under hour estimates — recalibrate pure-code estimates down |
| 2026-11-01 | W2F-22 | max | pure-code | ~1.5h | ~0.4h (12 min + 10 min round-8 rework) | ~2.5h (operator decision round + merge queue) | small schema/service change; wait-time dominated by the operator ratification round, not work |
| 2026-11-01 | W2F-9 | max | external-integration (untrusted PDF parsing) | ~2h | ~0.9h (incl. ~21 min security-review wait) | pending merge | security review found 2 HIGH hostile-input issues; budget time for reviewer + fixes on any untrusted-input parser |
| 2026-11-17 | MTA-2 | max | fresh-cloud-setup + ci-quality-gate-friction | ~2h | ~1.2h (19:23:45Z–21:23Z wall; incl. bootstrap stamping, 3 PRs, 3-reviewer fixes) | ~0.8h (orchestrator review gate; operator Cloudflare token re-scope; GitHub plan limits) | on estimate. Overruns were all external: GitHub Pro still lacks required reviewers for private repos (gate redesigned); token was zone-only (needed account Workers + D1); wrangler not-found wording mismatch in deploy guard. Budget a first-deploy fix PR on new Cloudflare projects |
| 2026-11-17 | MTA-5 | max | pure-code (API + authz, security-sensitive) | ~1h | ~0.85h (22:51Z–23:42Z wall incl. 2 review rounds, 3 reviewer runs, merge, preview smoke) | ~0.5h (operator rulings R7.1–R7.3 while CC waited) | on estimate. Round-1 rework came from orchestrator input error (client specifics in template JSON) — scrub inputs before briefing. Security reviewer briefing slipped (paraphrase labelled verbatim); insist on verbatim SKILL.md paste |
| 2026-11-18 | MTA-4 | max | external-integration + security-heavy (OIDC BFF) | ~2.5h | ~0.6h (01:09Z–01:34Z build + review fixes; merge, deploy, smoke to 02:37Z) | ~0.15h (orchestrator gate) | ~4x under. Strong brief with pasted §7a checklist + 3 parallel reviewers kept it to one round. Security-heavy tickets with a binding checklist calibrate to ~1h, not 2.5h |
| 2026-12-08 | CMP-1 | max | fresh-cloud-setup (local scaffold, no cloud) | ~1h | ~0.25h (orchestrator observation; CC timestamps 01:31Z–01:34Z cover only stamping) | ~0.5h (review gate, operator plugin marketplace refresh, merge) | ~4x under. Template-driven scaffold + parallel reviewers is ~15 min; recalibrate local bootstrap to ~0.25–0.5h. Plugins declared in settings.json were never cached on a fresh repo — budget an operator /plugin refresh at bootstrap |
| 2026-12-09 | CMP-3 | max | ci-quality-gate-friction | ~0.25h | ~0.15h (03:15:42Z–03:25:53Z; mostly waiting on 5 subagents) | ~0.1h (merge on operator instruction) | under estimate. Plugin skills only resolved by namespaced name and loaded late in the session — first subagent run said Unknown skill, second loaded; brief reviewers to retry once before falling back |
| 2026-12-09 | CMP-4 | max | fresh-cloud-setup (Workers + D1 + Access on client account) | ~1.5h | ~0.7h (04:25Z–05:02Z build + review fixes; 05:09Z–05:14Z deploy + smoke) | ~0.2h (token permission fix, admin promotion, orchestrator gate) | ~2x under. Client Cloudflare account pre-provisioned by the operator (Zero Trust org, IdP tested, scoped token) made cloud setup trivial; one review-fix round (~0.2h) was the largest block. Cloudflare token UI moved to role-based Workers permission (Editor) — account-owned tokens have no User permissions; set CLOUDFLARE_ACCOUNT_ID instead. Recalibrate client-account Workers setup to ~0.75h |
| 2026-12-10 | CMP-5 | max | pure-code + Access config (public static pages behind a bypass) | ~0.5h | ~0.7h (05:14Z–05:58Z incl. one review-fix round) | ~0.1h (orchestrator gate) | ~1.4x over. Brief missed that a page's CSS/fonts must also sit under the bypassed path, and that Access path matching is case-insensitive; reviewers' live probes caught both. For any public path behind Access: put every subresource under the bypass prefix, gate case-insensitively in the Worker, deploy the Worker before widening Access |
| 2026-12-10 | CMP-6 | max | external-integration + security-heavy (OAuth, encrypted rotating tokens, CDC sync, cron, admin UI) | ~2h | ~0.9h (05:58Z–06:44Z build + review fixes; 15:13Z–15:18Z redeploy + live-bug fix) | ~0.3h (operator workers.dev subdomain, connect/reconnect; orchestrator gate) | ~2x under. Detailed brief + 3 parallel reviewers again kept it to one fix round. One live bug came from a reviewer suggestion encoded into mocks (CompanyInfo.Id is not the realm): seed integration mocks from vendor sample responses. A Cloudflare account with no workers.dev subdomain silently skips cron registration (API 10063) — add to fresh-account setup. Free-plan 10 ms CPU is exceeded by cold isolates + crypto; budget Workers Paid for any app with OAuth/crypto |
| 2026-12-10 | CMP-7 | max | pure-code + external-integration (phone form, QBO create with outbox/reconcile) | ~1.5h | ~1.15h (16:07Z–17:16Z incl. review fixes, live sandbox smoke) | ~0.25h (operator sign-in, expense account, disconnect/reconnect; orchestrator gate) | ~0.8x. Calibrated well. Reviewers caught Free-plan 50-subrequest limit (D1 + fetch) that the brief missed — budget per-invocation subrequests, not just CPU, for any cron batch on Workers Free |
| 2026-12-10 | CMP-8 | max | pure-code (lists, detail, status actions, CSV) | ~1.25h | ~0.6h (17:40Z–~18:15Z incl. review fixes, deploy, smoke) | ~0.1h (operator sign-in; orchestrator gate) | ~2x under. Pure-code UI tickets with exported mockups + 3 reviewers run ~0.5h; the reviewers again caught a brief error (retry window) — keep the architecture reviewer on anything touching the outbox |
