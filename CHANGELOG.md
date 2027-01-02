# Changelog

This file lists what changed for users in each version. Test and packaging records are kept in the [earlier changelog](https://github.com/jeterchou/linkedin-positioning-panel/blob/8859f7a/CHANGELOG.md).

## v0.1.6 — 2027-01

- Rename the plugin from LinkedIn Positioning Panel to LinkedIn Review Panel. The repository address and the skill's internal name are unchanged.
- New icon.
- Update the READMEs, this changelog, the privacy notice's name and version, and the revision line now that the plugin is listed. The review workflow is unchanged.

## v0.1.5 — Published 2026-12-31

### Documentation, 2026-12-31

- Shorten both READMEs and this changelog so that the files shipped with the plugin describe what it does, how to ask for a review, and how data is handled. Notes for testers and detailed test records remain available through links to the earlier versions.
- Shorten one sentence in each language of the privacy notice. Data handling and the skill instructions are unchanged.

### Report files on request, 2026-12-30

- Reviews are delivered in the conversation by default. The skill writes the three report files only when the user explicitly asks for files or names an output location; previously it wrote them whenever the host supported it. Drafts are no longer saved to disk for a verifier unless files were requested.
- Align both READMEs and the privacy notice with the new default.

### External lookups by authorization, 2026-11-26

- Require explicit user authorization for external lookups, URL retrieval, and deeper research. General audits and perceived usefulness are not authorization. The review continues from supplied sources when external checks are unauthorized.
- Minimize lookup terms and require specific authorization before sending sensitive data.
- Clarify that a URL plus "open it" / 「打開看看」 authorizes that page retrieval only. A URL alone still does not supply a complete profile snapshot; additional links, searches, and substitute local files require their own scope.
- Disclose temporary processing files that the host may create.

## v0.1.3 — Plugin packaging, unreleased

- Package the skill as a Claude plugin, with an icon and links to documentation, support, and the privacy notice.
- Add two fictional sample profiles, in English and Traditional Chinese.
- Add a privacy notice in English and Traditional Chinese.
- Add example prompts and a data-handling section to both READMEs.

## v0.1.2 — Prepared 2026-11-12

### Changed

- The seven reviewer perspectives run in simulated mode by default. Separate reviewers are used only when the user explicitly asks for them for that run.
- The factual verifier also requires explicit authorization. Without it, the author runs a labeled self-check.
- Execution is disclosed with exactly one of two fixed labels. Model information is recorded only where the host reports it.
- Section 3 is renamed "Seven reviewer perspectives."
- A complete audit writes the three reports by default when file writing is supported (replaced in v0.1.5).
- A user-specified output location is used as given. Without one, reports are not written into a git repository by default. Reports are never staged, committed, or pushed.
- Default output folders include date, time, and an id. Existing report files are never overwritten or mixed with new reports.

### Added

- Source scope rules: only sources the user names, attaches, pastes, or approves are opened. If no usable source is supplied, the skill asks one question and does not substitute files.
- Negative current-status claims from silence (for example, "not currently a manager") are prohibited in copy and analysis.
- Text changed after the verifier's recheck is labeled "Changed after recheck; not verifier-checked," and the final response states this first.
- Write-permission status is reported only as observed, and explicit prohibitions are not circumvented.
- Location suggestions start outside the repository; any in-repository example is labeled as such.

## v0.1.1 — Prepared 2026-11-12

### Changed

- Add Traditional Chinese usage contexts to the skill description.
- Preserve time scope, combined staffing groups, award attribution, metric subjects, transaction categories, and explicit confirmation scope across all outputs and alternatives.
- Trace synthesis opinions to recorded reviewer statements instead of inventing disagreements.
- Separate unsupported rewrite additions from demonstrated falsehoods in supplied profiles.
- Use Ready to edit / Confirmation required labels separately from provenance and external corroboration.
- Respect a user-specified output directory and record observable revision information.

### Added

- A separate factual verifier when supported and authorized, additional to the seven positioning perspectives.
- One bounded repair pass and one focused recheck, with unresolved blockers disclosed in the reports.
- An explicit self-check fallback when an independent verifier is unavailable or prohibited.

## v0.1.0 — Prepared 2026-11-12

Initial early testing version.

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

- PDF exports may omit sections, and profile URLs may be inaccessible.
- Historical record claims require comparison scope, dates, and comparable transaction data.
- No automated LinkedIn editing, scraping integration, search-ranking prediction, or employment guarantees.
