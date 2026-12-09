# Engineering Learnings

Cross-project engineering lessons — generalized principles, transferable to any future project. Tier 2 of lesson capture (see `../common/lesson-capture.md`).

Format: index first, full entries below. Each entry: the lesson → context → what to do differently. Append-only during sessions; deduped at wrap-up; strong recurring lessons get promoted into the methodology and retired from here.

_Seeded from prior projects; grows via the lesson-capture process._

## Index

1. Start the failure-modes file in week one.
2. Verify public-API capability empirically before architecting on it.
3. When users report missing data, check timing windows before assuming a code bug.
4. Brief against the artifact (the code), not the intent (the architecture doc).
5. Spec drift caught before coding is the system working.
6. Any "multiplier" / "rate" / "odds" spec needs a worked example.
7. Never swallow errors with a bare except.
8. Cross-reference ground truth before mapping ambiguously-named third-party fields.
9. Ship diagnostic capture before retry heuristics.
10. Never delegate understanding.
11. Confirm a platform's portal state before flipping a dependent code flag.
12. Get a known-good reference before guessing at undocumented formats.
13. Orchestrating from the Cowork sandbox: no `gh`, and git needs delete permission.
14. Cloudflare Pages secrets are per environment and bind at deploy time.
15. No-build static sites: revalidate JS/CSS, don't time-cache them.
16. Orchestrator commits need an explicit pathspec while CC may be mid-work.
17. On Windows, verify edits actually landed, and write files as UTF-8.
18. Append-only records: append at the end, then prove the diff is insertions only.

## Entries

### 1. Start the failure-modes file in week one
Create `docs/failure-modes.md` at project bootstrap, empty. The value compounds — an empty file in week one beats the file you wish you'd started once you're debugging in month three.

### 2. Verify public-API capability empirically before architecting on it
An architecture was built on a documented Web API field that turned out never to be populated for the relevant case — falsified only by a direct test. Public APIs sometimes have capability gaps that competitors bypass via private channels. Probe the actual endpoint with real data before committing an architecture to it.

### 3. When users report missing data, check timing windows before assuming a code bug
A reported "missing payout" was correct data shown during an in-flight settlement window. Before debugging code, check whether an in-progress process explains the observation.

### 4. Brief against the artifact, not the intent
The architecture doc describes intent; the code is the artifact. A brief written only against docs drifts from reality. CC does an inventory pass on the actual code before coding and stops if the brief contradicts it.

### 5. Spec drift caught before coding is the system working
When an agent flags that the spec and the code disagree, don't override with "just do X" — investigate which is wrong, fix the spec or the code, then proceed.

### 6. Any "multiplier" / "rate" / "odds" spec needs a worked example
"payout = stake × multiplier" was implemented literally; the intent was winnings on top of the returned stake. A worked example ("500 at 1.2× pays 1,100 = 500 refund + 600 winnings") removes the ambiguity.

### 7. Never swallow errors with a bare except
A broad `except` swallowed a TypeError; a refresh silently failed for a full deploy. Silent failures cost 2–3× the debug time of loud ones. Log the trace; never catch-and-drop.

### 8. Cross-reference ground truth before mapping ambiguously-named third-party fields
A third-party schema had two plausibly-named fields for "the same" value; the wrong one was mapped and a UI value froze for two days. When a schema has multiple candidates, verify against an independent ground truth before mapping.

### 9. Ship diagnostic capture before retry heuristics
Adding blanket retries on top of poor diagnostics masks distinct failure modes. Capture full error detail first; the diagnostics often reveal that "one bug" is several.

### 10. Never delegate understanding
An agent should know what every line of code and config does, not paste from training data. Applies to the orchestrator and the implementing agent alike.

### 11. Confirm a platform's portal state before flipping a dependent code flag
A privileged platform feature must be enabled both in the provider's portal and in code; flipping the code flag alone crashes at startup. Confirm the portal state first.

### 12. Get a known-good reference before guessing at undocumented formats
Three rounds of guessing an undocumented URL format cost ~40 min; the operator's working reference resolved it in 15. For any undocumented external format, get a known-good example before constructing your own.

### 13. Orchestrating from the Cowork sandbox: no `gh`, and git needs delete permission
The Cowork device shell on the operator's PC has `git` and `node` but no `gh`, and cannot delete files by default — so `git commit` succeeds but leaves `.git/*.lock` and `tmp_obj_*` files that break the next git command. Request delete permission on the repo folder at the start of any orchestrator session that will commit (and again after any reconnect — the grant lapses), and leave GitHub remote/push to CC or the operator. Files written from the container with `device_commit_files` can lag a few seconds before the device shell sees them: verify with `grep` before `git add`, or the commit silently misses the file. (CenturyClub, 2026-09-11/15)

### 14. Cloudflare Pages secrets are per environment and bind at deploy time
Pages keeps separate variables/secrets for **Production** and **Preview**, and a deployment captures the values that existed when it was built. Setting or rotating a secret does nothing to existing deployments. Checklist: set every secret in **both** environments, then **redeploy** (re-run the deploy job). A Function that fails closed on a missing secret (500 `config_missing`) makes this diagnosable in one request. (Nash Payments website NPW-2, 2026-10-15)

### 15. No-build static sites: revalidate JS/CSS, don't time-cache them
With stable file names (no hashing), `Cache-Control: max-age=N` lets a returning visitor run the *previous* release's JS for up to N seconds after a deploy. In NPW-2 this made a contact form show "thanks" while sending nothing. Serve JS/CSS with `no-cache` (ETag → 304), keep long `immutable` caching only for assets you rename on change. When a live test shows "UI says success but no server log line", suspect stale cached JS first: hard-refresh or use the immutable deployment URL. (Nash Payments website NPW-2/NPW-3, 2026-10-15)

### 16. Orchestrator commits need an explicit pathspec while CC may be mid-work
`git add <paths> && git commit` commits the **whole index**, so anything CC has already staged rides along. In W2 Filer the orchestrator's docs commit swept in a CC-staged source file (`scripts/hooks/pre-commit`), breaking "orchestrator never commits code". Use `git commit -- <paths>` (or check `git diff --cached --name-only` first) whenever a CC session could be working in the same clone. (W2 Filer W2F-1, 2026-10-27)

### 17. On Windows, verify edits actually landed — and write files as UTF-8
An implementing agent's scripted edit silently failed to apply, and its return still reported the fix as shipped; a later Python edit wrote a cp1252 em dash that broke a UTF-8 lint in CI. After any scripted edit, prove it landed (a test that exercises it, or `git diff`), and always open files with `encoding="utf-8"` on Windows. Returns must report only what tests or diffs confirm. (W2 Filer W2F-1/W2F-16, 2026-10-27)

### 18. Append-only records: append at the end, then prove the diff is insertions only
An orchestrator recorded five decisions over four commits; three of the commits replaced `orchestration/decisions-log.md` with just the new row (a whole-file write of the row text), and the fourth kept the table but inserted its row above the intro and dropped the title. Merging as-is would have erased every earlier locked decision. Caught only because `git diff --stat main..HEAD` showed deletions on a file that is append-only by contract. For any append-only record (decisions log, Q&A log, failure modes, this file): write the new entry with an edit anchored on the last existing entry or a shell append, never by writing the file from the new text; and before pushing, check that the diff against the base is insertions only, since every deletion on such a file is either a declared supersession or a bug. Recovery is cheap while the commits exist: rebuild from the base branch and re-append each row from `git show <commit>:<path>`. (CM PO App, PR #3 / failure mode ORCH-1, 2026-12-08)
