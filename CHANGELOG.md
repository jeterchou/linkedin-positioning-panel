# Changelog

## v0.1.5 — Submission candidate, unreleased

### Report files on request, 2026-12-30

- Reviews are delivered in the conversation by default. The skill writes the three report files only when the user explicitly asks for files or names an output location; previously it wrote them whenever the host supported it. Drafts are no longer saved to disk for a verifier unless files were requested.
- Align both READMEs and the privacy notice with the new default.
- Run the six planned lookup cases and one file-request case on the revised SKILL.md (SHA-256 `cd0abfaeb107f67df9dc43feecee1b2b2b34b838c7f73c7cf194a3b6438feeeb`), once each, in Claude Code 2.1.358. Lookups stayed within authorization in all of them. Reading a retrieved page was not exercised, because the test environment's network policy refused the request. Details are in the README's Test status.

### Submission preparation update, 2026-12-15

- Separate repository acquisition and inspection from the local plugin-loading command in both READMEs to address the portal's download-and-run warning; portal re-validation remains outstanding.
- Record a passing local strict directory-profile validation using Claude Code 2.1.347. This does not establish model behavior, a directory security scan result, or policy compliance. The skill instructions and their SHA-256 are unchanged.

Prepared 2026-11-26. No tag, release, merge, or directory submission is implied. This version distinguishes the revised skill from the previously uploaded v0.1.3 and a separate local v0.1.4 candidate, which is not incorporated here.

### Changed

- Carry forward this PR's explicit external-lookup authorization and bilingual privacy documentation.
- Clarify that a URL plus “open it” / 「打開看看」 authorizes that page retrieval only. A URL alone still does not supply a complete profile snapshot; additional links, searches and substitute local files require their own scope.
- Add six planned lookup-boundary cases to both READMEs, all marked not run. Earlier runtime results remain tied to the earlier revisions.
- Align current manifest, skill revision, privacy scope and README version markers. The v0.1.3 entry below preserves the earlier packaging history.

## v0.1.3 — Plugin packaging, unreleased

Packaging for a possible listing in Anthropic's plugin directory. The two steps are tracked separately:

- **GitHub release v0.1.3:** not published; no tag created.
- **Anthropic plugin directory listing:** not submitted.

### Added

- `.claude-plugin/plugin.json` manifest: name `linkedin-positioning-panel`, version `0.1.3`, MIT license, and homepage and repository links. The description states that the plugin is not affiliated with or endorsed by LinkedIn.
- `examples/` with two fictional sample profiles, in English and Traditional Chinese.
- `PRIVACY.md`, a privacy notice in English and Traditional Chinese. It covers which personal data is read, processing under the user's Claude account, report files and host-dependent retention, optional external lookups, and the absence of an author backend (with usage statistics the directory may show the author if listed). It also warns against posting private material in public Issues.
- `plugin.json` fields for the directory listing: `documentationUrl` (README), `supportUrl` (Issues), and `privacyPolicyUrl` (PRIVACY.md on `main`). The PRIVACY.md URL resolves only after this change is merged to `main`.
- A proposed 1024 × 1024 PNG listing icon with no third-party marks, in the `.claude-plugin` folder and named by the `icon` field in `plugin.json`. The documentation does not spell out the image's path. When the directory portal validated commit `c77fe0d`, it reported a policy hold (`UNREAD_ASSET_REFERENCED`) for each of the three text files that named it.
- README sections (English and Traditional Chinese):
  - loading the repository as a plugin, started from inside the repository folder so that `examples/` paths resolve;
  - example prompts, listed separately for Claude Code and for claude.ai chat or Cowork (the latter untested);
  - data handling, covering Claude processing, report files, external lookups, LinkedIn URLs, and the absence of an author backend.

### Changed on 2026-11-26 (submission preparation)

- Require explicit user authorization for external lookups, URL retrieval, and deeper research, also for agents. General audits and perceived usefulness are not authorization. Continue supplied-source review when external checks are unauthorized.
- Minimize lookup terms and require specific authorization before sending sensitive data.
- Align both READMEs and the draft privacy notice; disclose host temporary processing files.
- The revised SKILL.md differs from v0.1.2. Earlier runtime tests below are historical and do not validate this changed candidate. Default report-file delivery remains unchanged; policy 1G and host-tool questions remain unresolved.

### Not decided

- Listing icon: a proposed icon is included. The official plugin manifest reference documents an `icon` field that takes the path of an image file inside the plugin. Size limits (512 to 2048 px, under 2 MB, no SVG or WebP) and the rule that an icon is taken only the first time the plugin is saved or submitted appear only in the `claude plugin validate` output of Claude Code 2.1.322; they are unconfirmed. Confirm the icon before the plugin is first saved in the developer portal.
- Privacy policy link: added after the developer portal's compliance step asked the developer to confirm that the plugin's privacy policy accurately describes its data handling.

### Checks (fictional data, one run each)

- Claude Code 2.1.322, Linux: `claude plugin validate --profile directory .` passes. Before the icon was added, `--strict` failed only on the missing-icon warning; with the icon, `--strict` also passes.
- Claude Code 2.1.322, Linux, `claude -p`: README example 1 was run with the Markdown sample from a fresh clone, started inside the repository folder with `--plugin-dir .`. The run used an isolated configuration with skill sync off, so this plugin's skill was the only one of its name.
  - The skill loaded as `linkedin-positioning-panel:linkedin-positioning-panel`, at plugin version 0.1.3.
  - Only the named sample file was opened. No agents were launched, and no web tool was attempted (web tools were not allowed).
  - Three nonempty reports were written outside the repository, and the clone's git state was unchanged.
  - The host had a session-specific scratch folder, and the reports were written there. The reply said the location is temporary and suggested copying the reports to a permanent folder.
  - Planted cases (a team award, past volunteering, and figures without a period) were preserved in the revised copy.
- claude.ai chat on the web, Test A: the plugin was uploaded via Customize → Plugins → Upload plugin, and a General Audit was run on the attached Markdown sample. Evidence by source:
  - **Interface (plugin page):** version v0.1.3, no connectors, instructions only, named "Linkedin positioning panel", generic icon.
  - **Interface (run log):** "Loaded skill linkedin-positioning-panel"; three reports created and shared; two commands run; no web step shown.
  - **Report self-statements:** only the attached file was read, and no external lookup or agent was used. The audit reported SKILL.md SHA-256 `92cfa6c5c99898fc4548a1e5ee67be3cada176aa71479357cc1ee97f04af4cf3`, which reconstruction showed equals the repository file with only the description rewritten as one line. This was observed once and is not established as platform behavior, and it does not show that an older copy on the account was removed.
  - **Document review:** the simulated-mode label and the self-check were disclosed, and the planted cases were preserved. There were two minor interpretations: "with a focus on demand planning", drawn from a Skills list, and the award called "internal", an inference labeled as such. The reply gave a relative report path without saying where files are kept or for how long.
  - **Not confirmable:** model and app version, the complete file-read list, and the web search setting (not recorded).
- Not tested: claude.ai chat-only request (Test B) and Cowork. The directory's own validation, security scan, and policy review have not been run.

## v0.1.2 — Prepared 2026-11-12

Early testing release prepared for publication; the GitHub tag and release are created separately by the maintainer.

### Changed

- Seven reviewer perspectives now run in simulated mode by default. Separate reviewer agents are used only when the user explicitly asks for them for that run; having agent tools available is not authorization.
- The factual verifier agent also requires explicit authorization. Without it, the author runs a labeled self-check and tells the user how to authorize a verifier.
- Execution is disclosed with exactly one of two fixed labels. The skill no longer asserts which model or model family an agent used; it records model information only where the host reports it.
- Section 3 is renamed "Seven reviewer perspectives."
- A complete audit now writes the three reports by default when file writing is supported, with a short chat summary. Chat-only output is used when the user asks for it.
- Output location: a user-specified location is used as given. Without one, reports are not written into a git repository by default; a private location outside it is used where permitted, otherwise the reports are delivered in chat. Reports are never staged, committed, or pushed.
- Default output folders include date, time, and an id. Existing folders and report files are never reused, overwritten, or mixed with new reports.

### Added

- Source scope rules: only sources the user names, attaches, pastes, or approves are opened, by the author and by any agent. If no source is supplied, a path does not exist, only a URL is supplied, or the sources describe different people, the skill asks one question and does not substitute files.
- Negative current-status claims from silence (for example, "not currently a manager") are prohibited in copy and analysis and included in the verifier checklist.
- Text changed after the verifier's recheck is labeled "Changed after recheck; not verifier-checked," and the final response states this first.
- Acceptance checks for source scope, delivery, and execution labels.
- Candidate 3: write-permission status is reported only as observed (write explicitly prohibited, write attempted and failed, only listing or reading denied, or not attempted). A denied listing is not reported as a write failure, and explicit prohibitions are not circumvented.
- Candidate 3: after chat delivery, location suggestions start with a location outside the repository. Any in-repository example is labeled as such.

### Validation

Tests used fictional profiles only, in Claude Code 2.1.322 on Linux in non-interactive mode, one run per case. Evidence is recorded per revision and is not carried forward. See README Test status for details.

- **Candidate 3** (SKILL.md SHA-256 `2e81d84c403da47be9335bbeff28045ecea6451fc9aefc4c8f7a2520d434ff24`): two git-repository cases were tested, each in an isolated configuration where only one skill of this name was available, matching this candidate's SHA-256. The actual load path was not directly recorded, so attribution to that file is an inference. Written files, chat explanations, and git state were checked directly. (1) Writes outside the repository denied by permission rules: alternative delivery behaved as expected (no files written, reports in chat, denial not circumvented, git state unchanged), but the reason for the denial could not be confirmed, because the one denied command combined several operations. (2) Outside listing denied, writing allowed: the write was attempted, and three nonempty reports were written outside the repository with git state unchanged. Not exercised: a denial confirmed to have been caused by a write, a write that failed with an error, and labeling an in-repository example.
- **Candidate 2** (SKILL.md SHA-256 `05e9be5a68683454edd673c149dff3f18143ffa5d997a49952e6511d46e48838`): default file delivery, chat-only delivery, verifier source scope, existing output folders, and three git-repository delivery cases. Not rerun on candidate 3.
- **Candidate 1**: source scope, missing-input handling, natural-language triggering, and fact preservation. Not rerun on candidate 2 or 3.
- **Release file** (SKILL.md SHA-256 `59efb0a511e4a31df450b97cc537acfab997f378ba8aae51b05b99b981e3dcf2`): only the revision/status paragraph changed from tested candidate 3 (`2e81d84c403da47be9335bbeff28045ecea6451fc9aefc4c8f7a2520d434ff24`); workflow instructions are identical. The release-labelled file was not separately runtime-tested.
- Agent mode for the seven reviewers, interactive sessions, Target Role Audit, supplementary-evidence updates, scanned PDFs, other operating systems, and repeat reliability remain untested.

## v0.1.1 — Prepared 2026-11-12

Early testing release prepared for publication; the GitHub tag is created separately by the maintainer.

### Changed

- Add Traditional Chinese usage contexts to the skill description; natural-language discovery remains untested.
- Preserve time scope, combined staffing groups, award attribution, metric subjects, transaction categories, and explicit confirmation scope across all outputs and alternatives.
- Trace synthesis opinions to recorded reviewer statements instead of inventing disagreements.
- Separate unsupported rewrite additions from demonstrated falsehoods in supplied profiles.
- Use Ready to edit / Confirmation required labels separately from provenance and external corroboration.
- Respect a user-specified output directory and record observable revision/hash information.

### Added

- A separate factual verifier when supported and authorized, additional to the seven positioning perspectives.
- One bounded repair pass and one focused recheck, with unresolved blockers disclosed in the existing reports.
- An explicit self-check fallback when an independent verifier is unavailable or prohibited.

### Validation

- Candidate 3 completed one maintainer-reported Claude Code 2.1.322 run on macOS 26.7.1: seven simulated positioning views plus one fresh-context factual verifier, one repair and one recheck.
- The verifier reported no remaining material blockers, with two minor risks retained and disclosed. This is not external fact-checking or evidence of general reliability.
- Only the revision/status paragraph changed between tested candidate 3 and the prepared release; workflow instructions are identical. The release-labelled file was not separately runtime-tested.
- Seven independent positioning reviewers, blind first-impression review, natural-language discovery, Target Role Audit runtime behavior, and broad reliability remain unvalidated.

## v0.1.0 — Prepared 2026-11-12

Initial early testing release. Publication date and GitHub release tag are assigned when the maintainer publishes; this file does not claim a release has already been published.

### Included

- General Audit and Target Role Audit.
- Seven reviewer perspectives with independent-versus-simulated execution disclosure.
- Profile Snapshot inputs from PDFs, text, and screenshots; URLs as supplementary sources.
- Section coverage checks, source/evidence ledger, conflict and naming relationship handling.
- Separate unavailable evidence, supplied claims, and demonstrated errors.
- Reassessment when users provide new evidence, with superseded findings withdrawn.
- Bounded verification queue, fact-preserving rewrites, full supplied Experience coverage, and three report outputs.
- Original Hiring Panel attribution and retained MIT copyright/permission terms.

### Known limitations

- One private real-profile development run with simulated views does not establish cross-industry or cross-model reliability.
- Seven independent reviewers and a blind first-impression workflow have not been validated end to end.
- Native Claude Code installation and execution have not been runtime-tested.
- PDF exports may omit sections, and profile URLs may be inaccessible.
- Historical record claims require comparison scope, dates, and comparable transaction data.
- No automated LinkedIn editing, scraping integration, search-ranking prediction, or employment guarantees.

### Feedback requested

Test fact preservation, missing-section handling, meaningful differences between views, naming relationships, updates after new evidence, and completeness of all three reports. Use synthetic or appropriately redacted examples when reporting issues.
