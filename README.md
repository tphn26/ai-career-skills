# AI Skills Labs

A workspace holding two standalone, instruction-based AI Skills prepared for independent publishing or direct use. Both Skills follow the `SKILL.md` convention (YAML frontmatter + Markdown workflow instructions) and require no external scripts, APIs, or runtime packages.

## Academic Essay Context

The two AI Skills in this repository were developed and applied as practical implementations of the concepts explored in an academic essay on AI applications in learning and career development, bridging academic research with real-world use.

- **Essay:** [Essay Applying AI to Learning and Career Development](PLACEHOLDER_ESSAY_URL)

## Skills Included

| Skill | Directory | Description | Documentation |
| :--- | :--- | :--- | :--- |
| **CV Evidence Packager** (`cv-evidence-packager`) | [cv-evidence-packager/](cv-evidence-packager/) | Packages real experiences into verifiable CV bullets, analyzes job descriptions, critiques drafts from a hiring perspective, and identifies concrete evidence to verify claims. | [README](cv-evidence-packager/README.md) / [SKILL](cv-evidence-packager/SKILL.md) |
| **AI Study** (`ai-study`) | [ai-study/](ai-study/) | Guides active learning from uploaded documents or topics through pre-learning questions, chunked teaching, weighted knowledge checks, tiered practice hints, and spaced review. | [README](ai-study/README.md) / [SKILL](ai-study/SKILL.md) |

## Repository Structure

```text
ai-career-skills/
├── .gitignore
├── README.md
├── ai-study/
│   ├── .gitignore
│   ├── README.md
│   └── SKILL.md
└── cv-evidence-packager/
    ├── .gitignore
    ├── README.md
    └── SKILL.md
```

Each subfolder (`ai-study/` and `cv-evidence-packager/`) is self-contained and ready to be published as its own GitHub repository or copied directly into a `SKILL.md`-compatible AI assistant's skills directory.

## Quick Installation

To use either Skill in an assistant that supports `SKILL.md` skills, copy its folder into your skills directory:

- `cv-evidence-packager/` -> `<your-skills-dir>/cv-evidence-packager/SKILL.md`
- `ai-study/` -> `<your-skills-dir>/ai-study/SKILL.md`

If your AI tool does not load `SKILL.md` files automatically, paste the contents of the relevant `SKILL.md` into custom instructions or system prompts.

## License

No `LICENSE` file is currently included at the root or inside either Skill directory. Choose and add an appropriate license before publishing publicly.
