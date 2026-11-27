# CV Evidence Packager

An instructional AI Skill (`cv-evidence-packager`) that helps users turn real experiences into clear, verifiable CV bullets without fabricating metrics, inflating ownership, or stuffing keywords.

## Overview

Many CV drafts suffer from two opposite problems: either they undersell genuine work with vague descriptions ("helped with a project"), or they inflate it with unsupported claims and generic buzzwords.

**CV Evidence Packager** addresses both by acting as an experience packager, a skeptical hiring manager, and an evidence coach in one conversational workflow. It takes raw descriptions of projects, jobs, or activities, optionally compares them against a target job description (JD), critiques what is weak or unverified, asks targeted follow-up questions, and points to concrete artifacts that can confirm missing details.

Who it is for:
- Job seekers and students writing or refining CV/resume experience bullets.
- Candidates tailoring existing experience descriptions to a specific role without inventing claims.
- Anyone who wants honest feedback on whether a CV bullet will hold up in an interview.

## Key Features

- **Evidence-first drafting:** Builds bullets strictly from confirmed facts; never invents numbers, titles, tools, or outcomes.
- **Accurate ownership framing:** Distinguishes between leading, owning, building, contributing, assisting, supporting, coordinating, and observing.
- **Job description checklist:** Extracts required vs. preferred skills, tools, and seniority/scope signals from a JD and maps experiences as `Supported match`, `Potential match`, or `Unsubstantiated`.
- **Flexible XYZ structure:** Uses Result (X), Measure (Y), and Action (Z) as a guide without forcing fake metrics when none exist.
- **Skeptical hiring review:** Evaluates bullets on relevance, clarity, evidence, impact/scope, ownership/credibility, and specificity using clear status labels (`Strong`, `Needs clarification`, `Evidence missing`, `Reframe`) instead of fabricated ATS scores.
- **Targeted evidence coaching:** Suggests specific places to verify facts (e.g., commit history, event reports, analytics dashboards, feedback forms, deliverables) and separates documentation gaps from genuine skill gaps.
- **Multi-experience separation:** Processes multiple submitted experiences individually rather than flattening them into one bullet.
- **Bilingual support:** Can output English and Vietnamese versions when helpful while keeping technical terms natural and factual.
- **Privacy reminders:** Advises redacting confidential employer data, customer details, or internal identifiers before sharing.

## Workflow

The Skill follows an iterative loop centered on `/jd`, `/pack`, and `/finish`. Commands act as shortcuts; plain natural language works equivalently.

| Command | Purpose |
| :--- | :--- |
| `/help` | Shows a brief overview of the workflow and available commands. |
| `/jd [job description]` | Analyzes a target job description into a prioritized checklist and stores it as session context. Continues in general-purpose mode if omitted. |
| `/pack [experience or draft]` | Drafts or revises a bullet, critiques it from a hiring perspective, asks up to a few focused questions, and suggests evidence sources in a repeating cycle. |
| `/finish` | Outputs a copy-ready summary separating finalized bullets from provisional drafts, along with confirmed facts, evidence sources, and remaining gaps. |

```mermaid
flowchart TD
    Start["Start session"] --> CheckJD{"Target JD provided?"}
    CheckJD -- Yes --> AnalyzeJD["/jd: Extract requirements & priorities"]
    CheckJD -- No --> Pack["/pack: Gather experience details"]
    AnalyzeJD --> Pack
    Pack --> Align["Map experience & draft bullet (XYZ)"]
    Align --> Critique["Hiring review & status label"]
    Critique --> Ready{"Defensible & clear?"}
    Ready -- No --> Ask["Ask focused questions & suggest evidence"]
    Ask --> Reply["User replies with facts or evidence"]
    Reply --> Align
    Ready -- Yes --> Finish["/finish: Export finalized bullets & gaps"]
```

## Installation

This repository contains a standalone Skill defined in [SKILL.md](SKILL.md) using YAML frontmatter (`name`, `description`) and Markdown instructions.

### Option 1: Install in a `SKILL.md`-compatible AI assistant

Copy this directory into the skills location used by your assistant—for example, a global skills directory (such as `~/.agents/skills/cv-evidence-packager/`) or a project-level skills folder—so that `SKILL.md` sits inside `cv-evidence-packager/SKILL.md`.

### Option 2: Use as custom instructions or prompt context

If your AI client does not automatically load `SKILL.md` files, paste the contents of [SKILL.md](SKILL.md) (excluding or keeping the YAML frontmatter as your client prefers) into the system prompt, custom instructions, or attach it at the start of a conversation.

## Usage

Start a session directly or invoke the Skill with a command or natural-language request:

- **With a target role:** Paste a job description with `/jd`, then share an experience with `/pack`.
- **Without a target role:** Run `/pack` directly with a project description or existing bullet for general CV packaging.
- **Quick rewrite vs. full coaching:** If you only ask for a wording tweak, the Skill omits unnecessary review stages and keeps the response compact.
- **Ending a session:** Run `/finish` to get a clean summary that separates verified bullets from provisional drafts.

During `/pack`, responses follow a structured layout (omitting sections that do not apply):
1. `CV Bullet (Draft or Updated)`
2. `Hiring Review`
3. `Evidence to strengthen it (if needed)`
4. `Next step`

## Project Structure

```text
cv-evidence-packager/
├── .gitignore
├── README.md
└── SKILL.md    # Core Skill definition, workflow rules, commands, and examples
```

## Requirements

- **Mandatory:** An LLM or AI assistant environment capable of following Markdown instructions (and optionally loading `SKILL.md` files).
- **Optional:** File upload/reading support in your host AI client if you want to share a JD file instead of pasting text.
- **External dependencies:** None. There are no scripts, runtime packages, API keys, or MCP servers required.

## Limitations

- **Session-scoped context:** Because this Skill consists purely of prompt instructions, it does not persist confirmed facts or finalized bullets across separate conversations unless your host platform provides memory or file storage.
- **User-supplied verification:** The Skill cannot independently check employer records, analytics dashboards, or commit logs; it relies on information and evidence you provide.
- **Bullets, not full resume formatting:** It focuses on experience analysis, evidence checking, and bullet drafting rather than generating full PDF, DOCX, or LaTeX resume layouts.
- **No ATS scoring:** By design, it does not output numerical ATS match scores or predict hiring odds.

## Example

**1. Set the target JD (optional):**
```text
/jd Looking for a Developer Advocate Intern. Responsibilities include running technical workshops, writing sample tutorials, and supporting community developers with generative AI tools.
```

**2. Package a vague experience:**
```text
/pack I helped with an AI workshop at university.
```

**Expected behavior:**
- Rather than inventing an audience size or claiming you "led" the event, the assistant either asks clarifying questions immediately or provides a clearly labeled provisional draft.
- It asks what you personally did (e.g., presented, wrote exercises, handled logistics), who attended, and whether any artifact (organizer report, slides, registration log, feedback form) exists to verify scope.

**3. Repackage with confirmed evidence:**
```text
I presented the session, taught Gemini basics, and wrote the hands-on exercises. According to the organizer's post-event report, 120 students attended.
```

**Expected behavior:**
- Updates the bullet to reflect presenting, teaching, and exercise design with the confirmed count of 120 attendees, grounded in the organizer's report.
- Critiques alignment with the workshop/generative AI requirements of the JD without adding unconfirmed claims like "curriculum ownership" or "stakeholder management."

**4. Export the session summary:**
```text
/finish
```
Outputs the finalized bullet(s), any remaining provisional drafts, confirmed facts/sources, and any open evidence gaps.

## Contributing

Contributions that improve clarity, edge-case handling, or example quality in [SKILL.md](SKILL.md) are welcome. Please keep changes consistent with the Skill's core rule: never invent metrics, downgrade transparency, or introduce fabricated scoring.

## License

No `LICENSE` file is currently included in this repository. Before publishing or redistributing, choose and add an explicit license (for example, MIT or Apache-2.0) so others know how they may use or modify this Skill.
