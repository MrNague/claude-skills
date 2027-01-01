# Claude skills

Thirteen small skills for [Claude](https://claude.com/product/claude-code), covering code changes, writing, interface design and studying. Each one is a single `SKILL.md` file with plain instructions and no scripts.

## Skills

### Code and evaluation

| Skill | What it does |
| --- | --- |
| [minimal-code-change](skills/minimal-code-change/SKILL.md) | Fixes a bug or makes a scoped change without disturbing existing callers. |
| [context-budget](skills/context-budget/SKILL.md) | Picks the files and excerpts that matter in a large repository or document set. |
| [skill-benchmark](skills/skill-benchmark/SKILL.md) | Compares Claude with and without a skill on the same tasks. |

### Writing

| Skill | What it does |
| --- | --- |
| [answer-to-purpose](skills/answer-to-purpose/SKILL.md) | Shapes an answer around its use: a text to send, a decision, an explanation or a fix. |
| [edit-in-my-voice](skills/edit-in-my-voice/SKILL.md) | Revises a draft in its author's own voice, in French, German or English. |
| [evidence-preserving-edit](skills/evidence-preserving-edit/SKILL.md) | Rewrites reports and summaries without overstating what the sources support. |
| [portfolio-case-study](skills/portfolio-case-study/SKILL.md) | Turns project evidence into a portfolio case study. |

### Interface design

| Skill | What it does |
| --- | --- |
| [design-from-references](skills/design-from-references/SKILL.md) | Derives a design direction from real interface references. |
| [screen-layout-spec](skills/screen-layout-spec/SKILL.md) | Writes a buildable layout specification for one responsive screen. |
| [data-product-design](skills/data-product-design/SKILL.md) | Designs dashboards around the decision a user has to make. |
| [interface-copy](skills/interface-copy/SKILL.md) | Writes buttons, errors, empty states and other interface text. |
| [visual-review](skills/visual-review/SKILL.md) | Reviews a rendered screen for usability, hierarchy and responsive layout. |

### Studying

| Skill | What it does |
| --- | --- |
| [oral-study-tutor](skills/oral-study-tutor/SKILL.md) | Guides a spoken study session, one slide or hint at a time. |

## Installation

### Claude Code

Clone the repository, then copy the skills you want into `~/.claude/skills` (all projects) or `.claude/skills` (one project). This example installs `visual-review`.

macOS and Linux:

```sh
git clone https://github.com/MrNague/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/skills/visual-review ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/MrNague/claude-skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse claude-skills\skills\visual-review "$HOME\.claude\skills\"
```

Start a new Claude Code session and type `/visual-review`, or describe the task and let Claude choose the skill.

### Claude app

Zip the folder of one skill, then upload it from the Skills section of the Claude settings.

## License

[MIT](LICENSE)

## Author

[Pascal Nague](https://github.com/MrNague)
