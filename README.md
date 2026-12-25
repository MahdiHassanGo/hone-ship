<p align="center">
  <img src="hone-and-ship/assets/hone-ship.png" width="112" height="112" alt="Hone &amp; Ship icon, a paper sailboat with a pen-nib sail" />
</p>

<h1 align="center">Hone &amp; Ship</h1>

<p align="center">A Codex skill for clear writing, thoughtful UI, and lean engineering.</p>

Hone & Ship helps you take a brief from the first draft to a verified result. Whether you're working on a line of copy, a screen, or a code change, start with the user's task, choose the smallest complete solution, and check it in context.

## Install

Clone the repository and copy the entire `hone-and-ship/` folder into your agent's skills directory. The skill uses the open Agent Skills format. [Agent Skills specification](https://agentskills.io/specification)

| Agent | Skills directory | How to use it |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/` | Select `$hone-and-ship` in the composer. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | Run `/hone-and-ship`. Use `.claude/skills/` for a single project. |
| [Antigravity](https://antigravity.google/docs/skills/) | `~/.gemini/config/skills/` or the project's `.agents/skills/` | Run `/hone-and-ship`. The App and CLI also discover the shared `~/.agents/skills/` directory. |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#skills) | `~/.agents/skills/` or the project's `.github/skills/` | Run `/hone-and-ship`. |
| [OpenCode](https://opencode.ai/docs/skills/) | `~/.agents/skills/` or the project's `.opencode/skills/` | Ask OpenCode to use the `hone-and-ship` skill. |

For other Agent Skills clients, place the folder in the client's configured skills directory. Keep `SKILL.md` and its supporting files together so the writing, design, and engineering references resolve.

On macOS or Linux, install into the shared skills directory with these commands.

```sh
git clone https://github.com/MahdiHassanGo/hone-ship.git
mkdir -p ~/.agents/skills
cp -R hone-ship/hone-and-ship ~/.agents/skills/
```

The shared install above also works with Antigravity App and CLI, Copilot CLI, and OpenCode. Codex reads `agents/openai.yaml` for the icon in its skill picker.

## Try it

- **Writing** — “Use $hone-and-ship to tighten this release note. Keep the technical caveats and make the user action clear.”
- **UI design** — “Use $hone-and-ship to polish this dashboard. Keep the current brand and check the main flow on mobile and with a keyboard.”
- **Engineering** — “Use $hone-and-ship to fix the duplicate import bug. Trace the callers and verify the fix through the normal import path.”
- **End to end** — “Use $hone-and-ship to add CSV export. Write the UI copy, reuse the existing controls, and verify success and failure states.”

## How it works

| Discipline | Approach |
| --- | --- |
| Writing | Lead with what the reader needs. Use concrete language, keep the author's meaning, and ground claims in evidence. |
| UI design | Start with the user's task and the existing brand. Polish the hierarchy, layout, copy, and states, then check the rendered interface. |
| Engineering | Reuse the project's conventions and fix the cause at the right boundary. Run proportionate checks and verify the actual behavior. |

The workflow follows the **Poteto Pyramid** from the base up. Start with structure and safe defaults, add deterministic checks where they matter, verify the result in practice, and document the decisions someone else will need.

Read the [skill instructions](hone-and-ship/SKILL.md) or see the [source credits](hone-and-ship/references/credits.md) for Poteto Pyramid, Ponytail, Unified Design Expert, Unslop, and Heretic.
