# AI Skills Before 2027 — Visual Asset & Video Production Handoff Kit

> 🌐 **Languages**: [简体中文](../../README.md) | **English** | [日本語](./README.ja.md) | [한국어](./README.ko.md)

This public repository serves as a structured handoff package between **Grok Bot** (rights-checked visual asset research) and **Claude Code** (programmatic 16:9 video production) for the English YouTube explainer **"4 AI Skills to Learn Before 2027 (So You Don't Fall Behind)"**.

---

## Overview

The video teaches practical AI literacy through a realistic workplace scenario—preparing a website launch update where an older **Friday** launch date conflicts with a newer Slack message moving it to **Tuesday, only if testing is done**. Rather than chasing tool tutorials or generic B-roll montages, the script introduces four core skills in strict priority order:

1. **Prompting** — defining what a verifiable answer looks like (quotes, authors, dates, explicit disagreements, and no premature decisions).
2. **Research** — opening cited links to inspect actual source pages, billing terms, and feature inclusion.
3. **Automation** — connecting recurring copy-paste workflows (e.g., Form → Trigger → Spreadsheet) and testing blank or duplicate edge cases before adding AI.
4. **Agents** *(intentionally saved for last)* — handling open-ended file searches under narrow boundaries and human review only after the first three skills work reliably.

---

## Repository Structure

```text
.
├── README.md                              # Project overview & handoff documentation
├── SCRIPT_LOCKED.md                       # Locked English narration (~827 spoken words)
├── GROK_BOT_ASSET_PROMPT.md               # Visual research & rights verification prompt for Grok Bot
├── CLAUDE_CODE_START_HERE.md              # Copy-ready production prompt for Claude Code
├── CLAUDE_CODE_HANDOFF.md                 # Build order, UI component specs, runtime & QA notes
├── SOURCES_AND_RIGHTS.md                  # License audit, SHA-256 hashes & excluded asset log
├── asset_manifest.csv                     # Candidate asset metadata & redistribution permissions
├── shot_asset_map.csv                     # Beat-by-beat (01–22) visual action & script anchor map
└── assets/                                # Verified REDISTRIBUTABLE SVG icons only
    ├── icon_calendar_tango_pd.svg         # A01: Calendar icon (Public Domain)
    ├── icon_magnifier_tango_pd.svg        # A02: Magnifier / search icon (Public Domain)
    ├── icon_spreadsheet_tango_pd.svg      # A03: Spreadsheet icon (Public Domain)
    ├── icon_document_tango_pd.svg         # A04: Document icon (Public Domain)
    ├── icon_warning_tango_pd.svg          # A05: Warning icon (Public Domain)
    ├── icon_message_new_tango_pd.svg      # A06: New message icon (Public Domain)
    ├── icon_robot_wmf_cc0.svg             # A07: Robot icon (CC0 1.0)
    ├── icon_checkmark_circle_pd.svg       # A08: Checkmark circle icon (Public Domain / CC0)
    └── icon_robot_openmoji_ccbysa4.svg    # A09: OpenMoji robot icon (CC BY-SA 4.0, credit required)
```

### Key Documents

- [`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) — The supplied English narration. Keep its spoken wording and sequence unchanged unless the creator explicitly approves a revision.
- [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) — Prompt for Grok Bot (used alongside the locked script) specifying creative targets, strict licensing rules, and the 22-beat visual plan.
- [`asset_manifest.csv`](../../asset_manifest.csv) & [`shot_asset_map.csv`](../../shot_asset_map.csv) — Structured manifests mapping every candidate asset (`A01`–`A15`) and original graphic (`GFX-01`–`GFX-22`) across beats `01`–`22` with exact narration anchors.
- [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) — Full provenance, Wikimedia Commons license verification, SHA-256 checksums, attribution rules, and documentation of non-uploaded links (`VIDEO_USE_ONLY`, `LINK_ONLY`, `RIGHTS_UNCLEAR`, `REJECTED`).
- [`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md) — Step-by-step component architecture, honest runtime analysis, illustrative labeling rules, and QA checklist for video assembly.
- [`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md) — Copyable master instruction to kick off Claude Code production once all research deliverables are in place.

---

## Honest Runtime Estimate

[`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md) contains approximately **827 spoken words** (840 words including the title):

- At a natural speaking pace of **130–150 words per minute**, speech alone runs **5.5–6.4 minutes**.
- Including natural pauses across beat transitions, expected duration is roughly **6.0–6.8 minutes**, which is shorter than a 7–9 minute target.
- **Editorial rule**: Measure the actual voice track and report the projected duration before building the full edit. **Do not pad scenes** or slow pacing unnaturally to hide a shorter script, and do not rewrite narration without approval.

---

## Production Workflow (Grok Bot → Claude Code)

### 1. Asset Research & Rights Filtering (Grok Bot)

1. Copy [`GROK_BOT_ASSET_PROMPT.md`](../../GROK_BOT_ASSET_PROMPT.md) into Grok Bot and attach [`SCRIPT_LOCKED.md`](../../SCRIPT_LOCKED.md).
2. Classify every candidate asset strictly as `REDISTRIBUTABLE`, `VIDEO_USE_ONLY`, `LINK_ONLY`, `RIGHTS_UNCLEAR`, or `REJECTED`.
3. Only raw files verified for public GitHub redistribution (`REDISTRIBUTABLE`) are committed to [`assets/`](../../assets/). Any `VIDEO_USE_ONLY` footage (such as local Pexels B-roll, if desired) must remain local-only with its URL and terms logged in [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md).

### 2. Video Assembly & QA (Claude Code)

Once the research deliverables are present, paste the prompt from [`CLAUDE_CODE_START_HERE.md`](../../CLAUDE_CODE_START_HERE.md) into Claude Code and follow the build order in [`CLAUDE_CODE_HANDOFF.md`](../../CLAUDE_CODE_HANDOFF.md):

1. **16:9 Design System (`1920×1080`)**: Use phone-legible typography (`≥ 48 px` body text, `≥ 72 px` keywords), a clean neutral palette with one accent color for conditions/warnings, and a persistent **`ILLUSTRATIVE EXAMPLE`** corner badge.
2. **Reusable Original UI Components (`GFX-01`–`GFX-22`)**:
   - Mock chat message card (fictional names, no Slack logo) & mock shared document
   - AI answer card & structured prompt card
   - Four-step route bar (`Prompting → Research → Automation → Agents`, with Agents greyed as `"later"`)
   - Workflow node diagram (`Form → Trigger → Sheet`) & spreadsheet grid
   - File list with an inaccessible / `"couldn't open"` state, `DRAFT` stamp, and `✓` / `⚠` checklist
3. **Recurring Friday / Tuesday Motif**: Combine the calendar date chips (`A01`) with the `"only if testing is done"` condition tag across beats `01`, `04`, `06`, `15`, and `16`.
4. **Beat Alignment (`01`–`22`)**: Assemble all 22 beats in exact narration order using [`shot_asset_map.csv`](../../shot_asset_map.csv). Render a short timing and style sample first, then produce the 1080p MP4 review/final export, captions, editable project source, final asset/attribution manifest, and QA report.

---

## Verified Assets & Rights Compliance

### Redistributable Icons in `assets/`

All 9 SVG files stored in [`assets/`](../../assets/) have been verified for both video adaptation and raw redistribution on public GitHub (see [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md) for SHA-256 hashes and source URLs):

| ID | Local Path | Creator / Project | License | Attribution Requirement |
|---|---|---|---|---|
| `A01` | [`assets/icon_calendar_tango_pd.svg`](../../assets/icon_calendar_tango_pd.svg) | Tango Desktop Project (ed. HarJIT) | Public Domain | None required |
| `A02` | [`assets/icon_magnifier_tango_pd.svg`](../../assets/icon_magnifier_tango_pd.svg) | Tango Desktop Project | Public Domain | None required |
| `A03` | [`assets/icon_spreadsheet_tango_pd.svg`](../../assets/icon_spreadsheet_tango_pd.svg) | Tango Desktop Project | Public Domain | None required |
| `A04` | [`assets/icon_document_tango_pd.svg`](../../assets/icon_document_tango_pd.svg) | Tango Desktop Project | Public Domain | None required |
| `A05` | [`assets/icon_warning_tango_pd.svg`](../../assets/icon_warning_tango_pd.svg) | Tango Desktop Project | Public Domain | None required |
| `A06` | [`assets/icon_message_new_tango_pd.svg`](../../assets/icon_message_new_tango_pd.svg) | Tango Desktop Project | Public Domain | None required |
| `A07` | [`assets/icon_robot_wmf_cc0.svg`](../../assets/icon_robot_wmf_cc0.svg) | Bilboq (Wikimedia Commons) | CC0 1.0 | None required |
| `A08` | [`assets/icon_checkmark_circle_pd.svg`](../../assets/icon_checkmark_circle_pd.svg) | andrea_S (Openclipart) | Public Domain / CC0 | None required |
| `A09` | [`assets/icon_robot_openmoji_ccbysa4.svg`](../../assets/icon_robot_openmoji_ccbysa4.svg) | OpenMoji | CC BY-SA 4.0 | **Required if used** (plus ShareAlike on derivatives) |

> **Credit Notice for `A09`**: Only `A09` mandates attribution—and only if used in the final video:
> `Robot Face by OpenMoji – CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/)`

### Illustrative Integrity & Trademark Safeguards

- **Hypothetical Examples Only**: Every Slack thread, Google Doc, AI output, manager update, pricing table (e.g., fictional `"Vendor A"`), workflow test, spreadsheet row, and agent file search in the script is illustrative. Never present fictional messages, prices, or runs as real product benchmarks.
- **Plain-Text Tool Names**: Display `Make`, `Zapier`, and `n8n` as plain text only—do not use unverified brand logos or imply official endorsement.
- **No Unverified Uploads**: Candidates `A10`–`A15` (`RIGHTS_UNCLEAR`, `LINK_ONLY`, `REJECTED`, `VIDEO_USE_ONLY`) are intentionally excluded from [`assets/`](../../assets/) and documented in [`SOURCES_AND_RIGHTS.md`](../../SOURCES_AND_RIGHTS.md).
