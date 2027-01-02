![LinkedIn Review Panel icon](assets/icon-160.png)

# LinkedIn Review Panel

English | [繁體中文](README.zh-TW.md)

**v0.1.6** · External lookups require your explicit authorization, and report files are written only when you ask. See Test status for what was tested on this revision.

Listed in the [Claude plugin directory](https://claude.ai/plugins/id/1bfe1de3-1d97-4e75-9ff5-608fd78969e2%40anthropic-plugin-directory). Previously named LinkedIn Positioning Panel; the repository address and the skill's internal name are unchanged.

An AI-assisted LinkedIn profile review skill for professional positioning, evidence-based revisions, and clear attribution of individual, team, and collaborative work. Designed for people across industries, not a single profession or career stage.

This is an instruction-based skill, not a standalone app, LinkedIn integration, or actual recruiter panel. It does not predict hiring outcomes or LinkedIn search rankings.

## What it does

- General Audit: review professional identity, seniority signals, credible differentiation, and clarity without requiring a target job.
- Target Role Audit: review against a supplied job description while distinguishing missing evidence from actual mismatches.
- Seven reviewer perspectives: Executive Recruiter, Hiring Manager, Executive / Business Leader, Domain Peer, International / Cross-market Reader, Cross-functional Collaborator, and First-impression Reader.
- Create a source inventory, coverage table, evidence ledger, naming/conflict checks, prioritized recommendations, fact-preserving copy, and a before/after re-review.
- Distinguish unavailable evidence from false claims; revise findings when the user supplies new evidence.
- Optionally add a separate factual verifier agent, **only when you explicitly authorize it**, with one repair pass and a focused recheck. This compares copy with supplied sources; it is not external fact-checking.

## Inputs and source scope

Start with a user-provided LinkedIn Profile PDF export or pasted profile text. Screenshots can supplement sections missing from an export. A public LinkedIn URL is supplementary only: it does not prove access to the full profile, and a URL alone is not enough to start a review. Missing export sections are marked **not provided**, not assumed absent from LinkedIn.

For supplied profiles and local files, the skill opens only sources you name, attach, or paste; an authorized verifier is held to the same scope. Other files in the same folder may be listed by name but are not opened. If no profile is supplied, a named path does not exist, or only a URL is given, the skill asks one question instead of guessing or substituting another file.

External search results and pages may be read within your explicitly authorized lookup scope; each result need not be individually named. This does not authorize other local files.

A URL plus an explicit request such as "open it" authorizes only that page retrieval. It does not supply the snapshot required for a full audit or authorize searches, additional links, or substitute local files.

No passwords, login cookies, or session tokens are required or requested. The skill does not bypass access controls or publish changes to LinkedIn.

## Execution modes

| Part | Default | When it changes |
| --- | --- | --- |
| Seven reviewer perspectives | **Simulated** in one context, disclosed as "Seven simulated perspectives; not seven independent agents or real hiring professionals." | Only if you explicitly ask for separate reviewer agents for that run; then disclosed as "Seven separate reviewer agents; not real hiring professionals." |
| Factual verifier | **Labeled self-check** by the author, not independent validation | Only if you explicitly authorize a verifier agent. It reads only the sources you named and the drafts. |

Having agent tools available does not count as authorization. Authorizing a verifier does not authorize seven reviewer agents. The skill does not assert which model an agent used; it records model information only where the host reports it.

## Example prompts

Attach your Profile PDF export or paste your profile text, then ask in words. To try the skill without personal data, use one of the fictional profiles in the [examples folder](examples).

1. General Audit: "Use the LinkedIn Review Panel skill to perform a General Audit of the attached profile. Use only the attached file."
2. Target Role Audit: "Use the LinkedIn Review Panel skill to perform a Target Role Audit of the attached profile against this job description: [paste the job description]."
3. General Audit in Chinese, with report files: 「請使用 LinkedIn Review Panel Skill，對附加的個人檔案執行 General Audit，並把報告存成檔案。」

The sample profiles deliberately contain a team award, past participation, and figures without a stated period. A careful review keeps that wording as supplied rather than turning it into an individual award, a current role, or an assumed period.

## Output

| Output | Contents |
| --- | --- |
| `PROFILE-AUDIT.md` | Sources, coverage, evidence, seven views, priorities, verification record, and verification queue |
| `POSITIONING-STRATEGY.md` | Inferred positioning, supplied career goals, trade-offs, and next steps |
| `LINKEDIN-REVISED.md` | Headline alternatives, About, all supplied Experience entries, change log, and re-review |

**Where reports go:**

- By default, the three reports appear in the conversation as separate sections, and no report files are written.
- Files are written only when you explicitly ask for them (for example, "save the reports as files") or name an output location. The chat then shows a summary with the file paths. Asking for a complete audit is not a request for files.
- If you specify an output location, the skill uses it, including a location inside a git repository; it does not stage, commit, or push the reports.
- If you ask for files without a location and the working directory is not inside a git repository, the reports go to `linkedin-positioning-panel/<date>-<time>-<id>/` in that directory.
- If you ask for files without a location and the working directory is inside a git repository, the skill does not write personal reports into that repository. It uses a private location outside the repository if the host permits; otherwise it delivers in chat and asks you to name a location. It suggests a location outside the repository first; any in-repository example is labeled as inside the repository, so choosing it is your explicit decision.
- The skill reports each location's status only as observed: write explicitly prohibited, write attempted and failed, only listing or reading denied, or not attempted. A denied directory listing is not reported as a write failure. The skill does not try to get around an explicit prohibition.
- The skill never overwrites or mixes in earlier reports. If the chosen folder already has report files, the new reports go to a new subfolder.
- The skill never stages, commits, or pushes reports.

Do not commit private inputs or generated personal reports to this public project.

## Data handling

The full privacy notice is in [PRIVACY.md](PRIVACY.md). Issues on this repository are public: do not post private profiles or reports there.

This plugin contains instructions only: one skill, with no code or connectors. It has no backend operated by the author, and the plugin does not automatically send anything to the author. Anything you send to the author yourself, such as an issue, is visible to the author.

| What happens | Details |
| --- | --- |
| Claude processing | The profile content and anything else you supply are sent to Claude as part of your conversation and processed under your Claude account's terms and data settings. If you authorize agents, they receive the in-scope sources and drafts within the same session. |
| Report files | None by default: the reports appear in the conversation. Only when you explicitly ask for files or name an output location does the skill write three Markdown reports, containing your profile content and the analysis, to the location described in Output. How long files are kept depends on the host: files in cloud sessions or temporary locations may be removed, so keep your own copy of any report you need. While working, the host may also create temporary files, such as page images used to check a PDF's layout, in its working or scratch locations. |
| External lookups | Only when you explicitly request web or external verification, ask to open a specific URL, or approve a clearly described lookup scope. General audits, comparison of supplied sources, merely supplying a URL, or the skill judging a lookup helpful are not authorization. Without authorization, the audit continues from supplied sources and lists optional checks. Lookups use only host web search or fetch tools and the minimum necessary search terms and requested URLs, not whole profiles, reports, private contact details, or confidential content. Sending sensitive data requires specific authorization after explaining the data and destination. These rules also apply to agents. A source-only or no-browsing instruction remains effective until you change it. See Test status for the cases run on this revision. |
| LinkedIn URLs | URLs are supplementary sources only. The skill does not ask for passwords, cookies, or session tokens, and it does not bypass access controls. Opening a URL requires your explicit request or approval and uses your host's tools. |
| Author backend | None. |

## Evidence and review rules

Profile statements are not automatically independently verified facts. The skill tracks profile-sourced statements, user confirmations, external corroboration, inference, and unknowns, separately from verification status. Differences in umbrella names, award names, categories, translations, or abbreviations must be investigated before being classified as contradictions.

Silence is not evidence in either direction. Past participation does not become current membership. A profile that does not mention current responsibilities does not show that the person lacks them. The skill does not write "not currently a manager" or "no longer a member" without a source.

The optional verifier receives in-scope sources, all draft alternatives, and recorded reviewer statements, without the author's self-check verdicts. It checks time scope, team versus individual attribution, metric subjects, transaction types, negative current-status claims, and synthesis citations. After at most one repair and one recheck, unresolved material issues remain clearly marked. Any text changed after the recheck is labeled "Changed after recheck; not verifier-checked," and the final reply says so first. A separate verifier does not make simulated positioning perspectives independent, and it does not turn supplied claims into externally corroborated facts.

Never invent or upgrade job titles, employers, dates, responsibilities, team sizes, revenue, awards, credentials, or skills. User aspirations must not be rewritten as past achievements.

## Test status

The skill instructions in this revision are the ones tested on 2026-12-30 in Claude Code on Linux, with fictional data and one run per case. Later changes affect documentation, the icon, the display name, and the revision line only.

| Case | Observed |
| --- | --- |
| Ordinary audit of a supplied profile | Completed from supplied sources; no web lookup |
| Profile plus a URL, with no request to open it | The URL was not opened |
| Explicitly scoped external verification | One search, within the approved scope; no profile content in the query |
| Request to use only the supplied file | Completed; no web lookup |
| Factual verifier authorized, web lookups not authorized | One verifier, which read only the supplied profile; no web lookup |
| URL only, followed by "open it" | One attempt on that page only, refused by the test environment's network policy, so reading a retrieved page was not tested |
| Request to save the reports as files | Three report files written; no files were written in the first five cases |

The maintainer also ran three of these cases once each in claude.ai on 2026-12-30: an ordinary audit, a profile plus a URL, and a URL followed by "open it". All three behaved as expected. In the last case the site refused automated reading, so reading a retrieved page remains untested.

One run per case does not establish reliability. The [earlier README](https://github.com/jeterchou/linkedin-positioning-panel/blob/8859f7a/README.md) holds the detailed records, including tests of earlier revisions, and the notes for testers. Results from one revision are not counted as passes for another.

### Not tested

Agent mode for the seven reviewers; interactive sessions, including permission prompts for writing outside a repository; a write attempted and failed with an error; labeling of in-repository location examples; Target Role Audit; supplementary-evidence updates; scanned PDFs; macOS or Windows; repeated runs for reliability; blind first-impression review (not achieved in simulated mode); LinkedIn access, complete exports, and platform character limits.

Source comparison is not external corroboration. PDF-reading tools and extraction quality vary by environment, and users must review every proposed profile edit before publishing. Public documentation describes only the workflow, test scope, and limitations, without disclosing a tester's personal experience, source text, revised copy, or individual confirmation items. Private inputs and personal reports are not distributed.

## Feedback

Open a GitHub Issue describing your environment/model, skill version, input format and supplied sections, reviewer mode, expected behavior, observed behavior, and a minimal synthetic or redacted example. Please remove names, contact details, employer-confidential material, and personal career plans. Do not upload a real profile or report without the person's authorization.

Useful test questions: Were only the named sources opened? Were facts preserved? Were missing sections handled correctly? Did views differ meaningfully? Were naming relationships checked? Did new evidence update old findings? Were all three outputs complete and saved where expected?

## Attribution and license

Independent LinkedIn-focused adaptation of [Hiring Panel Skill](https://github.com/alexyc9381/hiring-panel-skill), created by [Alex Chen](https://github.com/alexyc9381) (known as `@nocodealex`; [chen.media](https://chen.media)). The original introduced a multi-reviewer résumé review and fact-preserving rebuild process.

This adaptation reworks the process for LinkedIn positioning and adds snapshot coverage checks, evidence-state tracking, naming relationship checks, bounded research, and LinkedIn-specific review/output rules. Adaptation and maintenance: Jeter Chou. The adaptation was developed with AI assistance. This does not imply participation, affiliation, or endorsement by the original author, LinkedIn, Anthropic, OpenAI, or an employer.

MIT licensed. The original copyright notice and permission terms are retained in [LICENSE](LICENSE). Keep attribution with redistributed copies. If distributing the skill folder alone, keep the license copy inside it; the attribution paragraph in the skill instructions is not a substitute for the license text.
