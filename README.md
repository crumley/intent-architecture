# Intent architecture

A repository structure where a **durable statement of intent governs everything else**. A repo
stands on four parallel trees — `intent/` (the what & why), `design/` (the how, and the
chronological record of building it), `src/` (the code), and `test/` (the tests) — with `intent`
governing the other three. The full rules live in the skill below.

This repository is the canonical home for two things — documents and skills, no code:

| Piece                                                                                | What it is                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`.agents/skills/intent-architecture/`](.agents/skills/intent-architecture/SKILL.md) | The **agent skill**: establishes, bootstraps, or refactors any repository into the four-leg structure. Agent- and model-agnostic content in the portable `SKILL.md` format.                                                                                                                                                    |
| [`template/`](template/)                                                             | The **getting-started repository template**: a ready-to-copy skeleton with the four legs, per-leg READMEs, `AGENTS.md`, and a pinned, mise-driven Markdown gate (dprint formatting + lychee link checking) that is green from a cold copy. Code toolchains are deliberately left to the adopting project's first design entry. |

[`AGENTS.md`](AGENTS.md) is the guide for working in this repo itself (`CLAUDE.md` is a symlink to
it — guidance lives once, under the harness-neutral name).

## Install the skill

This repo is an installable skill package. The [skills CLI](https://github.com/vercel-labs/skills)
installs it into the canonical `~/.agents/skills/` and links it into every harness it detects
(Claude Code, Codex, Cursor, and others), recording it in your `skills` lockfile for restore on a
new machine:

```sh
npx skills add crumley/intent-architecture
```

Manual alternative — the skill is a plain directory in the portable `SKILL.md` format, so copying or
symlinking it wherever your harness loads skills from works too. It lives under `.agents/` — the
harness-neutral home; harness-specific directories point at it, not the other way around:

```sh
git clone https://github.com/crumley/intent-architecture
# into a workspace's harness-neutral skills dir (.claude/skills etc. symlink to that):
ln -s "$PWD/intent-architecture/.agents/skills/intent-architecture" <workspace>/.agents/skills/
# or directly into one harness's own location, e.g. Claude Code:
ln -s "$PWD/intent-architecture/.agents/skills/intent-architecture" ~/.claude/skills/
```

## Use the skill

Ask the agent to **apply the intent architecture to a repository** — the skill mines existing docs
and code rather than inventing content, so it works on empty and mature repos alike. Or ask it to
**start a new repository** — the skill scaffolds from [`template/`](template/) below, proves the
check gate green, and then grows the intent from what you tell it.

## Review a repository's intent

Ask the agent to **review the open intent feedback** (or the intent, or a branch's intent changes)
and the skill prepares a packet, opens a local review page, and carries out your decisions. Intent
review is a specialisation of [Markup](https://github.com/crumley/markup), which ships the page and
the intent scanner, so it needs the markup skill installed beside this one (and Node 20+):

```sh
npx skills add crumley/markup
```

How an agent drives it:
[`references/review.md`](.agents/skills/intent-architecture/references/review.md). What the page is
and how it is built: [crumley/markup](https://github.com/crumley/markup).

## Start a repo from the template

The agentless path — copy [`template/`](template/) as the root of a new repository:

```sh
npx degit crumley/intent-architecture/template my-project
cd my-project && git init
mise install && mise run check   # the gate is green before you write a line
```

Then follow the checklist at the top of the template's [`README.md`](template/README.md): name the
system, choose a license, write the vision, and let the intent grow from there. The
[ward repository](https://github.com/crumley/ward) is a worked example of the same structure with
its intent filled in.

## This repo's own gate

Markdown here is held to the same bar the template ships: `mise run fmt` formats (dprint),
`mise run check` verifies formatting and links (dprint + lychee) and that each skill's front-matter
`description` parses to at most the 1024 characters harnesses accept (yq), and CI additionally
proves the template's own gate is green from a cold checkout (`mise run template-check`). There is
no code toolchain at the root. See [`mise.toml`](mise.toml).

## License

[MIT](LICENSE) — the skill and the template are free to copy, adapt, and relicense in the repos they
seed.
