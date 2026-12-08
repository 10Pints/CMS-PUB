# CMS Change Control Process

Status: DRAFT v0.1. Owner: CCB. Applies to CMS-STA and CMS-DEV. Repo files named below are meant to be split out of this document (see section 9).

## 1. Principles

1. The team is mainly remote, so control lives in git, CI and branch protection, not in meetings.
2. Control must be apparent but not difficult. Required checks and tick-boxes do the policing.
3. Git manages requirements, tests, design, code, and the change requests themselves.
4. **No CR, no work.** Anyone working outside a CCB-approved BR or FR will be asked to leave.
5. Feature creep, redundancy and security holes are not tolerated. Redundancy is the worst: it quietly doubles maintenance and shortens the life of the system.
6. No hackers. Every fix keeps code quality. No workarounds.

## 2. Glossary

**Tickets**
- **CR (Change Request):** abstract generic for any BR or FR. Never a real ticket prefix. Use it in discussion and queries ("all open CRs").
- **BR (Bug Report):** something broken, or not to spec. ID format `BR00123`.
- **FR (Feature Request):** a new capability, or a change to existing behaviour or design. ID format `FR00456`.
- **Job:** a slice of about one week of an approved CR, assigned to one dev. ID format `FR00456.1`.
- **Ticket:** banned word. Say CR, BR or FR.

**Process**
- **CCB (Change Control Board):** the only body that approves, rejects or defers a CR.
- **Disposition:** the CCB decision: Accept, Reject, Duplicate, Works as designed, or Defer.
- **Stage 0:** CCB disposition of the CR.
- **Stage 1:** impact analysis, strategy and test plan, reviewed before any coding.
- **Stage 2:** submission and final review.
- **Review loop:** a failed Stage 2 returns the job to the dev. A pass means archive and merge.
- **Red run / green run:** the logged test run showing the new tests failing before the fix, and passing after it.

**People**
- **TL (Team Lead):** splits CRs into jobs, assigns them, chooses the validation team.
- **Dev:** the person assigned to the job.
- **Validation team:** dev, at least one domain expert, a tester (never the author), the TL, and optionally a documenter or requirements person.
- **Domain expert:** a person with authority over a code area, listed in CODEOWNERS.

**Artifacts**
- **Submission package (the "bundle"):** `/submissions/<ID>/`, holding the evidence for review (section 5).
- **Submission tag:** `FR00456.1-sub1`, then `sub2` after a failed review.
- **Archive:** the submission tag, kept permanently after merge.
- **Baseline:** the approved state of `main` at a release, tagged `baseline-<version>`. Release process: TBD.
- **PR:** pull request only. It never means problem report.

**Repos**
- **CMS-PUB:** public marketing repo.
- **CMS-STA:** staging repo where students work.
- **CMS-DEV:** private development repo, restricted managers only.

## 3. Roles and the validation team

- The TL and the dev agree a small validation team for each job. The TL decides the makeup.
- Minimum: dev, one domain expert, one tester (not the author), the TL.
- Add a documenter or requirements-capture person where relevant.
- Authors never review their own work. Testers are independent of the dev.
- The CCB (suggested: Terry, the professor, the TL) handles all Stage 0 decisions and baseline releases. It does not review code.

## 4. The flow

**Stage 0: CR approval**
1. Submitter files a BR or FR using the form (section 7), including the architecture check.
2. CCB issues a disposition. Only `Accept` gets the `ccb-approved` label.
3. TL splits the approved CR into jobs (about one week each) and assigns them.

**Stage 1: impact and strategy (first review)**
1. Dev opens `job/<ID>-<name>` and a draft PR.
2. Dev works with a domain expert on dependency risks, impact, and the type of fix needed to keep code quality.
3. Dev writes the strategy and the test plan.
4. Validation team approves Stage 1 before any fix code is written.

**Stage 2: submission**
1. Dev writes tests first and commits them. The tests must be shown failing (red run logged).
2. Dev commits the fix. All tests pass (green run logged).
3. Dev completes the submission package and tags `<ID>-sub<n>`.
4. Validation team reviews. At least one domain expert must approve.
5. Fail: back to the dev, same branch, new tag `sub<n+1>`.
6. Pass: archive the tag and merge to `main`.

## 5. Submission package

Directory `/submissions/<ID>/` on the job branch:

- `strategy.md`: the agreed fix strategy
- `impact.md`: dependencies, risks, affected areas
- `red-run.log`: new tests failing before the fix
- `green-run.log`: all tests passing after the fix
- `manifest.md`: the files changed, the commits, and the tag

Do not commit a diff file. The diff is the branch against `main`, and a stored copy goes stale. A `git bundle` file is allowed only as an offline fallback for patchy connections.

## 6. Remote accountability

- Commit regularly. Small commits, every working day.
- **Daily written summary**, submitted before the standup with a hard cutoff. Format is rigid: Done / Next / Blocked, with the CR or PR link on each item.
- **Standup**: blockers only, 10 to 15 minutes. Long discussions get parked for the people involved.
- Poor connectivity: the written summary is the record, and the call is optional for that person.
- The links in the summary should match git activity. A mismatch is a conversation, not an accusation.
- Ask the dev how long a fix will take, and record it as "Estimated days" in the PR. Compare with "Actual days" at submission. Developers usually underestimate, and the record makes that visible and improves the next estimate.

## 7. Repo files

### `.github/ISSUE_TEMPLATE/bug-report.md`

```markdown
---
name: Bug Report (BR)
about: Something broken, or not to spec
labels: BR
---

## Description and evidence
(what, where, how to reproduce)

## Expected behaviour and where it is specified
(link to requirement or design doc)

## Architecture check (submitter, with expert)
- Searched for existing related code or open CRs: link(s)
- Security impact:

## CCB disposition (CCB only)
Accept / Reject / Duplicate / Works as designed (link) / Defer
Decided by: @   Date:
Label "ccb-approved" applied: [ ]
```

### `.github/ISSUE_TEMPLATE/feature-request.md`

```markdown
---
name: Feature Request (FR)
about: New capability, or a change to existing behaviour or design
labels: FR
---

## Description
(what is wanted and why)

## New or change?
New capability / Change to existing behaviour or design

## Architecture check (submitter, with expert)
- Does the current design already handle this? Doc link:
- Searched for existing code or feature that does this: link(s)
- What depends on the current behaviour (changes only):
- Security impact:

## CCB disposition (CCB only)
Accept / Reject / Duplicate / Works as designed (link) / Defer
Decided by: @   Date:
Label "ccb-approved" applied: [ ]
```

### `.github/pull_request_template.md`

```markdown
## Job
CCB-approved CR: <BR|FR><5 digits>[.<n>]
TL: @   Dev: @
Estimated days: <n>   Actual days: <at submission>

## Validation team (set by TL)
- [ ] Domain expert (at least 1): @
- [ ] Tester (not the author): @
- [ ] TL: @
- [ ] Documenter / requirements (if relevant): @

## Stage 1: Impact and strategy (first review gate)
- Dependencies and risks (with expert):
- Fix type, and why it keeps code quality (no workarounds):
- Strategy:
- Tests planned:
- [ ] Stage 1 approved by: @ (date)

## Stage 2: Submission package
- [ ] /submissions/<ID>/ has strategy.md, impact.md, red-run.log, green-run.log, manifest.md
- [ ] Failing-test commit comes BEFORE the fix commit (links):
- [ ] All tests green (CI link):
- [ ] Diff touches only files in scope
- [ ] No duplicate of existing code (search done, link):
- [ ] Docs and requirements updated, or "n/a" with reason:
- [ ] Submission tag: <ID>-sub<n>

## Daily summary link

## Reviewer decision
Pass / Fail (loop back to dev) / New CR raised (id, goes to CCB)
```

### `.github/CODEOWNERS`

Last matching line wins. A domain expert is on every line.

```
*                      @cms/domain-experts @cms/team-leads
/api/                  @cms/api-experts @cms/domain-experts
/db/                   @cms/db-experts  @cms/domain-experts
/tests/                @cms/testers @cms/domain-experts
/docs/requirements/    @cms/ccb
/docs/design/          @cms/api-experts @cms/ccb
/docs/GLOSSARY.md      @cms/ccb
/.github/              @cms/ccb
```

## 8. Enforcement

**Branch protection, CMS-DEV `main`**
- Require a PR, 2 approvals, and code-owner review.
- Dismiss stale approvals on new commits.
- Require the CI checks below.
- No direct pushes, no force-push, including admins.

**CMS-STA**
- Students push only to `job/<ID>-<name>` branches.
- Merging into STA `main` needs TL approval.
- Promotion into CMS-DEV is done only by an authorised manager.

**Required CI checks**
1. Branch name matches `job/(BR|FR)\d{5}(\.\d+)?-.+`.
2. The linked CR exists and carries the `ccb-approved` label.
3. The PR touches `/submissions/<ID>/` and all five files are present.
4. A commit touching `/tests/` precedes the first commit touching `/api/` or `/db/`. This is a crude proxy for failing-test-first. The red-run log and the expert review remain the real check.

Also turn on secret scanning, and require code-owner review on auth and data-access paths.

## 9. Suggested split into files

- Sections 1 to 6 go to `/docs/PROCESS.md`
- The glossary (section 2) goes to `/docs/GLOSSARY.md`
- The templates and CODEOWNERS go to `.github/` as named in section 7
- Section 8 becomes repo settings plus a CI workflow in `.github/workflows/`

## 10. Open items

- Hosting plan: confirm that required code-owner review works on private repos under the chosen plan, or move to self-hosted Gitea or GitLab.
- CCB cadence: suggest twice weekly or async.
- Emergency fast-track: TL plus one domain expert may fast-track a CR, with mandatory CCB ratification afterwards.
- Baseline and release process.
- The CI workflow itself (not yet written).
- Team handles for CODEOWNERS (`@cms/...`).
