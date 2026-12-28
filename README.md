# AB-650 Practice Exam

500 practice questions for Microsoft exam **AB-650: Administering Microsoft 365 and AI Services**,
spread over all 58 objectives in the official
[study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-650),
weighted by domain, at three difficulty levels. Original questions, not exam dumps.
Unofficial: not affiliated with or endorsed by Microsoft.

Open `docs/index.html` in a browser, or host it on GitHub Pages:

1. Push this folder to a GitHub repository.
2. Repository **Settings** -> **Pages** -> Source: *Deploy from a branch*,
   branch `main`, folder `/docs`.
3. Open `https://<your-user>.github.io/<repo>/`.

Progress is stored in your browser (localStorage), per device.

Modes: practice (feedback per question), exam (feedback at the end), and exam
simulation: 50 questions weighted by domain, 100 minutes, no hints, mark for
review and a review screen. Multi-part questions earn partial credit.

## Known gaps

These questions are original and were checked against Microsoft Learn, but not every
fact was verified. Review them before you rely on them:

- **Time-sensitive items:** the Teams and Copilot retention location change on
  15 January 2027 (2.4.3-04) is not yet in effect, so its questions are written for
  the present. The October 2026 built-in DLP alert tuning rule changes how DLP signals
  surface. The questions in 2.4.4-07 to -09 state that the rule is disabled, so DLP
  alerts reach the incident queue. Recheck after 15 January 2027.
- **Preview features:** several Agent 365 items are on pages marked Preview, for example
  Defender agent threat detection (2.3, 3.3), Agent ID lifecycle and default inactivity
  policies (3.2.1), connected platforms (3.2.5) and BYO MCP server (3.2.8). Agent
  templates and tool-level MCP control are still rolling out.
- **Retiring features:** Targeted release is being retired, so 1.1.3-07 tests Standard
  and Deferred only. Restricted SharePoint Search is retiring and new enablement has
  been blocked since 31 July 2026. It appears only as a wrong answer (1.2).
- **Unverified facts:** the cmdlets `New-MgSearchBookmark` and `New-MgApplication`
  (3.1.9-06) appear only as wrong choices. Both were confirmed to exist, but their
  roles in the question were not checked. The `New-SPOSite` template ID values were
  not tested.
- **Conflicting sources:** Learn conflicts on whether License Administrator can edit or
  only view in Cost management, so no question depends on it (3.4). Learn calls the
  Copilot Control System "Copilot controls" now; the bank keeps the older name. The
  Agent 365 prerequisites in 1.1.5-03 follow the June and July 2026 Partner Center
  announcements, and the config roles in 1.1.7 are not tested.
- **Order not forced by a technical dependency:** 1.1.4-05 fixes its order with a stated
  "look up the product first" standard rather than a real dependency.
- **Explanation length:** some explanations are shorter than the 150-character aim
  (3.2), and 2.4.1-04 gives away its answer by being noticeably longer. The validator
  accepts both.
- **Review depth:** the groups were written and checked by separate passes. No
  independent second reviewer read the whole bank, and the conversion and verification
  passes in `CONVERT.md` and `VERIFY.md` were not run.

## A base for other exams

This project is a starting point for other Microsoft certifications. The app, the
validator, the briefs and the skills are exam-neutral. Everything exam-specific sits in
`objectives.py` (`EXAM`, `EXAM_TITLE`, `STUDY_GUIDE`, `DOMAINS`, `GROUPS`, `OVERRIDE`,
`TOTAL`). Change those, rewrite the audience paragraph in `BRIEF.md`, empty `data/`, and
let Claude Code write the questions per objective group.

## Editing questions

Questions live in `data/<group>.json`, case studies in `data/cases_*.json`. Format
examples for each type: `examples/`. Writing briefs: `BRIEF.md`, `DISTRACTORS.md`,
`CONVERT.md`, `VERIFY.md`. After a change:

```
python validate.py   # coverage, counts, style checks
python similar.py    # look-alike questions across objectives
python build.py      # regenerates docs/index.html
```
