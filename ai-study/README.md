# AI Study

An instructional AI Skill (`ai-study`) designed as a guided active-learning assistant. Instead of summarizing materials for passive reading or completing assignments on a learner's behalf, it structures study sessions around pre-learning predictions, chunked explanations, retrieval checks, tiered practice, and spaced review.

## Overview

When learning with general-purpose AI, it is easy to ask for a summary or solution and feel productive without retaining or being able to apply the material later.

**AI Study** addresses this by enforcing an active-learning loop:
- In **document-based learning**, it stays anchored to the user's uploaded material, labels any outside additions explicitly, and checks understanding before moving on.
- In **topic-based learning**, **testing**, **practice**, and **review**, it withholds full answers until the learner attempts retrieval or reasoning, adapts difficulty to actual responses, and keeps assessment grounded in observed session evidence.

Who it is for:
- Students and self-learners studying from PDFs, slides, DOCX files, notes, or lesson images.
- Developers and professionals learning new technical concepts, languages, or job skills through structured practice.
- Learners who want retrieval-based quizzes and spaced-review schedules without fabricated progress claims.

## Key Features

- **Five study modes:** Document-based learning, topic-based learning, spaced review, knowledge testing, and tiered practice.
- **Source-grounded teaching:** Prioritizes user-supplied materials, reports unreadable/missing sections honestly, and marks outside context explicitly as `External Supplement`.
- **Pre-learning framing:** Opens study blocks with 3–5 short guiding questions (skippable) to establish baseline understanding.
- **Structured knowledge checks:** Post-learning tests and `/test` sessions default to 10 questions weighted at 20% Recall, 40% Understanding, and 40% Application (scaled proportionally for custom lengths).
- **Tiered practice hints:** Guides learners through four hint levels—(1) knowledge recall prompt, (2) directional hint, (3) step-by-step guidance, and (4) full solution and analysis—rather than giving answers immediately.
- **Evidence-based feedback:** Evaluates session answers as `Demonstrated understanding`, `Partial understanding`, or `Not yet demonstrated` rather than claiming permanent mastery.
- **Advisory spaced review:** Suggests a Day 1, 2, 4, 7, 14 review cadence; scoring 80% or higher completes the current review cycle, while lower scores target gaps for earlier follow-up.
- **Transparent Learning Record:** Updates persistent records only when the host environment actually supports storage; otherwise exports a portable Markdown/JSON summary for reuse.

## Workflow

Commands act as quick entry points, while equivalent natural-language requests (such as asking to learn a topic, review past material, or run exercises) work the same way.

| Command | Purpose |
| :--- | :--- |
| `/help` | Shows usage guidance and available commands. |
| `/learn` | Starts a study session using attached documents or a stated topic. |
| `/learn [topic]` | Starts topic-based learning for a specific subject. |
| `/learn [chapter/section]` | Focuses on a specific chapter or section of the active document. |
| `/review` | Runs retrieval-first review based on a Learning Record or session history. |
| `/test [topic]` | Runs an unassisted knowledge test (no hints unless requested). |
| `/practice [topic]` | Launches exercises, case scenarios, coding tasks, or simulations with tiered hints. |
| `/explain [content]` | Re-explains a concept using an alternative angle (simpler, analogy, technical, step-by-step, or deeper mechanism). |
| `/progress` | Displays current study status, recent test results, weak concepts, and due reviews if data exists. |
| `/end` | Stops the active session, summarizes progress and gaps, and outputs a storable Learning Record. |
| `/skip` | Skips the current step when possible and notes any effect on the workflow. |

```mermaid
flowchart TD
    Start["Start (/learn, /review, /test, /practice)"] --> Mode{"Input type?"}
    Mode -- "Document attached" --> Scope["Confirm source, structure & scope"]
    Mode -- "Topic only" --> Plan["Clarify level, goal & sources"]
    Scope --> PreQ["Pre-learning guiding questions (3-5)"]
    Plan --> PreQ
    PreQ --> Teach["Teach chunk by chunk with check questions"]
    Teach --> PostTest["Post-learning test (default 10 Qs: 20/40/40)"]
    PostTest --> Feedback["Grade, classify understanding & reinforce gaps"]
    Feedback --> Record["Summarize & export/update Learning Record"]
    Record --> Review["/review: Retrieval check & spaced schedule"]
```

## Installation

This repository contains a standalone Skill defined in [SKILL.md](SKILL.md) with YAML frontmatter (`name`, `description`) and Markdown instructions.

### Option 1: Install in a `SKILL.md`-compatible AI assistant

Copy this directory into the skills location used by your assistant—for example, a global skills directory (such as `~/.agents/skills/ai-study/`) or a project-level skills folder—so that `SKILL.md` sits inside `ai-study/SKILL.md`.

### Option 2: Use as custom instructions or prompt context

If your AI client does not automatically load `SKILL.md` files, paste the contents of [SKILL.md](SKILL.md) into the system prompt or custom instructions, or provide it at the start of a study conversation.

## Usage

- **Study from a file:** Upload a PDF, slide deck, DOCX, text file, or lesson image and enter `/learn` (or specify a section with `/learn [chapter]`).
- **Study a new topic:** Enter `/learn Docker` (or ask in plain language) to get a short plan, baseline questions, and step-by-step instruction.
- **Adjust pace on the fly:** Ask to speed up, go deeper, switch examples, skip known material, or switch explanation style with `/explain`.
- **Check retention:** Use `/test [topic]` for an exam-style check or `/practice [topic]` for guided exercises.
- **Save progress across sessions:** Run `/end` at the end of a session to generate a Markdown/JSON Learning Record if your AI client does not have persistent file or memory storage; paste that record into a future session when using `/review` or `/progress`.

## Project Structure

```text
ai-study/
├── .gitignore
├── README.md
└── SKILL.md    # Core Skill definition, study workflows, commands, and teaching rules
```

## Requirements

- **Mandatory:** An LLM or AI assistant environment capable of following Markdown instructions (and optionally loading `SKILL.md` files).
- **Optional:**
  - Document/image reading capability in the host AI client (needed when studying from uploaded PDFs, DOCX files, slides, or images).
  - Web search capability (used when studying topics that require up-to-date information or explicit source citations).
  - Persistent memory or file storage (needed if you want Learning Records saved automatically; otherwise, the Skill exports Markdown/JSON text for manual saving).
- **External dependencies:** None. There are no local scripts, runtime packages, or API keys bundled with this Skill.

## Limitations

- **No built-in persistence:** The Skill itself does not store state between sessions. Unless your host assistant provides memory or file access, you need to save and re-provide the exported Learning Record to continue `/review` or `/progress` later.
- **Document extraction depends on the host client:** Complex PDFs, scanned pages, or charts may not extract cleanly; the Skill is instructed to report unreadable parts rather than guessing.
- **Copyright boundaries:** The Skill will not reproduce full copyrighted books or documents verbatim and focuses on limited explanations, questions, and active application.

## Example

**1. Start a topic session:**
```text
/learn HTTP basics
```

**Expected behavior:**
- Infers or briefly confirms your goal and baseline level, proposes a concise scope, and opens with 3–5 short pre-learning questions (accepting "I don't know" without penalty).
- Teaches one chunk at a time (e.g., requests/responses, methods, status codes) with a short check question before moving forward.

**2. Ask for an alternative explanation mid-session:**
```text
/explain idempotency with a real-world analogy
```

**Expected behavior:**
- Explains idempotency using an everyday analogy, checks understanding, and returns to the active study sequence.

**3. Practice without getting spoiled immediately:**
```text
/practice HTTP status codes
```

**Expected behavior:**
- Presents scenarios (such as missing authentication vs. missing resource) and waits for your reasoning, offering tiered hints only if needed.

**4. Wrap up the session:**
```text
/end
```

**Expected behavior:**
- Summarizes covered and remaining topics, quiz results, weak concepts, an advisory next review time, and a copyable Markdown/JSON Learning Record.

## Contributing

Contributions that clarify instructions, refine study workflows, or improve edge-case handling in [SKILL.md](SKILL.md) are welcome. Please keep edits aligned with the Skill's core principle: support active understanding and retrieval rather than turning interactions into passive summaries.

## License

No `LICENSE` file is currently included in this repository. Before publishing or redistributing, choose and add an explicit license (for example, MIT or Apache-2.0) so others know how they may use or modify this Skill.
