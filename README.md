# ProveGate

[![CI](https://github.com/provegate/provegate/actions/workflows/ci.yml/badge.svg)](https://github.com/provegate/provegate/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/provegate)](https://www.npmjs.com/package/provegate)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**ProveGate is an open-source verification gate for AI coding agents.** It does not accept an
agent's "done" as evidence: work moves forward only when a command exits 0 or an independent
reviewer returns a pass.

Works with any coding agent, including Claude Code, Codex and Cursor. MIT licensed, zero runtime
dependencies, no telemetry.

Created and maintained by [Ramazan Ayvaz](https://github.com/rayvaz), founder of
[Emofy](https://emofy.com.tr). The method grew out of building Emofy with AI agents, over ~390
production PRDs.

> **Status: pre-release.** Expect changes between versions.

```sh
npm install -D provegate
npx gate init          # scaffold the workflow tree + starter configs
npx gate check PRD-001 # lint your spec against the machine gates
npx gate run PRD-001   # phases 4-7 + local merge, gated end to end
```

ProveGate never pushes to a remote:

```
$ gate push
No. Push is yours.
```

Start with the [quickstart](packages/provegate/QUICKSTART.md): from install to your first gated
change.

## What problem does it solve?

A coding agent writes the code, writes the tests, runs them and reports success. Every step of that
report comes from the agent. ProveGate moves the decision out of the agent:

- **Exit codes, not claims.** A gate passes when its command exits 0.
- **Executed evidence.** A check that is listed but was not run never counts as passed.
- **Independent review.** The model family that wrote the change does not review it.
- **Parallel agents.** Each work item declares the paths it touches; overlaps are refused.
- **Human-only push.** Everything reversible can run unattended. The push is yours.

## How is it different from tests, linters and scanners?

It does not replace them. Playwright, pytest, Semgrep, Stryker and similar tools check the code.
ProveGate decides whether those checks really ran and passed before an agent's work is merged. You
bring the gates; ProveGate enforces them.

## The name

ProveGate is _prove_ + _gate_, spelled with a **v**. It is not affiliated with projects named
ProofGate.

## The evidence

Your coding agent's "done" is not evidence — so here is ours, caveats attached:
[the case study](apps/docs/content/docs/case-study.mdx) (~390 production work items,
a 143-finding calibration study, the redesign it forced) and
[the whitepaper](apps/docs/content/docs/whitepaper.mdx) (the full argument, the
limitations section included on purpose).

## This repo runs its own method

Every line of this codebase shipped through the workflow it implements — read the PRDs
in [`_prds/completed/`](_prds/completed/), the readiness verdicts, the task ledgers,
and the cross-model review artifacts in [`_docs/reviews/`](_docs/reviews/) (including
the round where the reviewer caught the maintainers weakening the method's own
calibrated doctrine, and the fix went through the method's own deferral governance).
The runner closed its own PRDs: `gate run` landed the commits that built `gate run`.

## Layout

| Path                 | What                                                             |
| -------------------- | ---------------------------------------------------------------- |
| `packages/provegate` | the npm package: CLI, core, and (soon) prompts/templates/schemas |
| `apps/web`           | [provegate.dev](https://provegate.dev) landing page              |
| `apps/docs`          | documentation site                                               |
| `docs/research`      | research corpus: whitepaper, roadmap, decisions, source snapshot |

## Principles

- **No telemetry.** No accounts, no cloud, no network calls in the CLI. Local JSONL metrics only.
- **Zero runtime dependencies** in the published package.
- **Human-only push.** No CLI command or CI job pushes to a remote; the only publishing path is
  the explicitly human-triggered [release workflow](.github/workflows/release.yml).

## License

[MIT](LICENSE)
