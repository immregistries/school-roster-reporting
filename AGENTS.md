# Repository Instructions

## What this repository is

- This is the Topic Reference for InteropHub topic 77,
  [HL7 v2.5.1 School Roster Reporting](https://informatics.immregistries.org/hub/es/topic/77): the current, versioned statement of the
  topic's definitions, principles, diagrams, working decisions, and open
  questions. See `process/guidance/TopicReference.md`.
- The published Topic Reference is the web guide, `output/guide/index.html`,
  built by `process/tools/build_guide.py` with the shared AIRA Web template and
  published to https://immregistries.github.io/school-roster-reporting/latest/ by `.github/workflows/publish-guide.yml`.
  Do not write a separate HTML page, stylesheet, or site generator.
  `output/SchoolRosterReporting.html` is Quarto's review copy, not the published page.

## Public repository

- This repository is public. Everything committed here may be read, copied,
  and indexed by anyone.
- Do not commit private material: internal plans, funding or partner
  proposals, contact information, email, meeting recordings, unpublished
  partner data, credentials, or personal metadata in Office files.
- Source material in private working folders is not copied here. Draw on it by
  writing reviewed, public-safe prose in `content/`.

## Authority

- Markdown in `content/`, with `SchoolRosterReporting.qmd`, `_quarto.yml`, and cited
  assets, is the canonical source for the core document.
- `content/infographic.yml` is the canonical source of the primary
  infographic. Each label condenses the section its `ref` names and adds
  nothing to it; when a section changes, check the labels that refer to it.
- `SchoolRosterReporting.qmd` defines section order. `CoreDocument.md` is generated;
  never edit it directly.
- Files in `output/` are generated artifacts, not source.
- Comments made on the web guide, in GitHub issues, in meetings, or on other
  copies are review inputs. Adjudicate accepted changes into `content/`.

## Writing the source

- Keep the source concise. State each fact, rule, code, and decision in one
  place and link to it from elsewhere. Do not restate tables in prose, add
  recaps, or repeat the open-questions table in a section.
- The one exception is `content/00-executive-summary.md`, which may repeat
  the chapters for a reader who reads nothing else. Keep it to 150–550 words;
  the build fails above 650. `content/00-scope.md` has only In scope, Out of
  scope, and optionally Not yet decided. See "Executive Summary and Scope" in
  `process/guidance/TopicReference.md`.
- When the Author asks to mark a change for readers, put
  `<!-- changed vX.Y.Z: note -->` (add `feedback` after the version when
  feedback is wanted) on its own line before the block, using `version` in
  `guide.json`, the version being prepared. Delete markers the content check
  reports as stale after the Author raises `version` for the next release.
  See "Change markers" in `process/guidance/TopicReference.md`.
- Keep the document to six to seven chapters, not counting appendices. Merge
  short or related chapters and use second-level headings within them.
  Appendix headings begin "Appendix" and come after all other chapters.
- These limits apply to `content/` only. Derived products may repeat and
  expand as their audience needs.

## Status and certainty

- Until a maintainer releases a version as final, this is a working draft.
  Never describe it, or any part of it, as a standard, approved, balloted,
  adopted, or final unless a maintainer has said so.
- Working decisions are current positions for discussion. Record each in
  `content/90-working-decisions.md` with its basis.
- Do not silently introduce a new claim, decision, commitment, number, owner,
  date, or change in certainty. Mark it with `<!-- CONFIRM: ... -->` beside the
  affected text for human resolution.
- When sources conflict, record an open question rather than choosing silently.
  Later sources are not automatically more authoritative.

## Project boundaries

- This topic owns the use cases, information model, candidate HL7 v2.5.1
  message profile, acknowledgment behavior, and conformance expectations for
  reporting school roster information (school association, grade, and
  education-assigned student identifier) from school-side systems to an IIS.
- This topic defines how roster information is communicated. IIS matching and
  persistence, source extracts, returning immunization histories to schools,
  and who may send, receive, use, or disclose information are out of scope;
  state that briefly and do not add warnings about misuse.
- Exemption definitions, vocabulary, and message design belong to the
  Vaccine Exemptions and Deferrals Topic Reference. Link to it; do not repeat
  it.
- This is a technical template, not a report on a project. Do not name
  jurisdictions, their systems, vendors, or people, or describe any project's
  contract, schedule, demonstration, or process. Refer to implementations only
  as "at least one IIS".
- Use only synthetic examples with generic identifiers such as
  `EXAMPLE-SCHOOL-0456`. Label placeholder values such as `STU` or local grade
  codes as placeholders, never as assigned codes.
- Label every message-profile element as base guide, candidate, or
  unresolved. Do not let a candidate read as an approved requirement.

- Do not create clinical policy or silently settle open design questions.

## Shared templates

- `process/` is a Git submodule of
  `immregistries/content-publishing-templates`, pinned to a release tag. Do not
  edit or copy files under it. Adopt changes by moving the pointer, rebuilding,
  reviewing the output, and committing.

## Validation

- After editing `content/` or `SchoolRosterReporting.qmd`, run
  `python process/tools/build_core_markdown.py --assembly SchoolRosterReporting.qmd`,
  then `validate.ps1`.
- Run `build.ps1` and open `output/guide/index.html` before any release.
- Review the `CONFIRM` list printed by the content check.
- Successful generation is a mechanical check, not editorial approval.
- Do not commit, push, tag, publish, or update InteropHub without explicit
  instruction.

## Publishing to InteropHub

InteropHub (https://informatics.immregistries.org/hub) links this guide from its topic and keeps its
comments. A guide is not published until InteropHub has saved its build
manifest.

- **The token.** Every call to InteropHub uses a personal access token in
  `INTEROPHUB_TOKEN`: an environment variable on the author's machine, and a
  repository secret of the same name for the publishing workflow. Never
  print, log, or commit it, and never ask the author to paste it into the
  conversation.
- **First call.** Check the token, and stop to relay a step below if it
  reports a problem:

  ```powershell
  python process/tools/publish_guide_to_hub.py --check-token --hub https://informatics.immregistries.org/hub
  ```

- **Publishing.** Pushing to `main` publishes `/main/` on GitHub Pages, and
  pushing a `vX.Y.Z` tag publishes that version and `/latest/`. The
  `publish-guide.yml` workflow then saves the build manifest.
- **Version settings.** Only when the author asks, set how InteropHub shows a
  published release:

  ```powershell
  python process/tools/publish_guide_to_hub.py --settings-only --hub https://informatics.immregistries.org/hub `
      --label v0.4.0 --display current --comment-mode release
  ```

  `--display` is `current` (the one version readers are pointed to),
  `listed`, `unlisted` (the default), `authors_only`, or `retired`.
  `--comment-mode` is `open` (the default), `release` (only comments made on or
  before this release), or `closed`.

Only the author can do these steps. Pass them on as written:

- No token, or it is expired or lacks `topics:write`: "Please create a
  personal access token on your InteropHub account page
  (https://informatics.immregistries.org/hub/account, Access tokens) with the Author preset. Set it as the
  INTEROPHUB_TOKEN environment variable yourself, then start me again from a
  new terminal. Please don't paste it into this chat."
- The workflow stops for want of the secret: "Please run
  `gh secret set INTEROPHUB_TOKEN` in this repository and paste the token
  when gh asks for it."
- This guide is not among the account's guides: "Please ask the champions
  of the topic HL7 v2.5.1 School Roster Reporting (https://informatics.immregistries.org/hub/es/topic/77) or its space admin to make you
  an editor of the topic. Then register this guide on the topic's guide
  settings page if it is not registered yet."

Errors from the tool carry a link to their entry on the help page for
authors and their agents: https://informatics.immregistries.org/hub/help/topic-reference-authors.
