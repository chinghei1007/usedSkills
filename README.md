# Skills used with this project

This directory is a separate local Git repository. Its copies are a reference archive; the project-scoped active security skill is at `../.agents/skills/security-code-audit/`.

- `security-code-audit/`: copied from the installed project skill. Upstream: https://github.com/AKMessi/security-code-audit ; skill definition: https://github.com/AKMessi/security-code-audit/blob/main/SKILL.md
- `archify/`: copied from `~/.agents/skills/archify/`. Upstream: https://github.com/tt-a1i/archify . Project install: `npx -y skills add tt-a1i/archify --skill archify --agent codex --copy --yes`.
- `ui-fix-loop/`, `ui-logic-loop/`, `ui-loop-core/`, `ui-verify-loop/`: copied from `~/.codex/skills/`. No original public repository was established; these are local snapshots. Keep `ui-loop-core` alongside the other UI loop skills because they reference it.

To install the UI loop snapshots for this project, copy the desired directories to the project's `.agents/skills/` directory, including `ui-loop-core`. Archify's complete directory is included because its SKILL.md references its scripts and other files.
