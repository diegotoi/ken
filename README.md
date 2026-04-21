<p align="center">
  <img src="assets/icon.svg" width="96" alt="Ken" />
</p>

<h1 align="center">Ken</h1>

<p align="center">
  <strong>A code graph for your repo.</strong><br/>
  <em>The memory layer your coding agents are missing.</em>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#languages">Languages</a> ·
  <a href="#performance">Performance</a> ·
  <a href="#faq">FAQ</a>
</p>

<hr/>

## Why Ken exists

Coding agents spend most of their tokens **looking for things**. They grep, they read, they backtrack — rediscovering the same repo on every turn. The bigger the project, the worse it gets.

Ken builds a **persistent, bidirectional symbol graph** of your repo — committed to git alongside your code — and hands your agent a ~2KB map of the whole thing at the start of every session. Need the details on one symbol? One CLI call, ~200 tokens, done.

No server. No daemon. No API keys. One command.

## Install

```bash
npx ken init
```

Ken walks your repo, writes a human-readable symbol graph to `.ken/`, commits it alongside your code, and wires itself into Claude Code's hook system. From that point on the graph stays current on every edit — automatically, and visibly — in the same diff as the code change that caused it.

## What it does

- **Builds a symbol graph** of your repo — functions, classes, types, methods, enums, traits — with bidirectional relationships (caller/callee, imports, extends).
- **Commits the graph to git** as a sorted, deterministic NDJSON file. PRs show symbol changes as reviewable diffs, not opaque binary churn.
- **Keeps itself updated** via Claude Code `PostToolUse` hooks. When your agent edits a file, Ken re-indexes it in ~50 ms.
- **Injects a compact repo skeleton** into every Claude Code session so the agent starts with context, not a blank slate.
- **Answers one CLI call in ~200 tokens** — `ken find <name>`, `ken map`, `ken outline <file>` — instead of the 5,000+ a blind `Grep`/`Read` fishing expedition burns.

## How it works

```
  ┌─────────────┐        SessionStart        ┌──────────────┐
  │ Claude Code │ ─────────────────────────▶ │  ken map     │
  │   session   │ ◀─ ~2KB repo skeleton ─── │              │
  └─────────────┘                            └──────────────┘
        │
        │  user asks: "fix the checkout bug"
        ▼
  ┌─────────────┐           Bash tool        ┌──────────────────┐
  │ Claude      │ ──── ken find checkout ──▶ │ symbols.ndjson   │
  │             │ ◀── file:line + signature  │ (git-committed)  │
  └─────────────┘                            └──────────────────┘
        │
        │  Claude Edits the file
        ▼
  ┌─────────────┐         PostToolUse        ┌──────────────┐
  │ Claude Code │ ──── ken index <file> ───▶ │  ~50ms       │
  │   hook      │                            │  reindex     │
  └─────────────┘                            └──────────────┘
```

1. `npx ken init` walks your repo with **tree-sitter**, extracts every symbol with its signature, location, and relationships, and writes a sorted, deterministic `.ken/symbols.ndjson` (plus a compact `map.md` and a `config.json`). All git-committable.
2. It appends two hook entries to `.claude/settings.json`:
   - `SessionStart` → `ken map` injects a ~2KB repo skeleton as additional context.
   - `PostToolUse` on `Edit`/`Write`/`MultiEdit` → `ken index <file>` re-indexes the changed file in place.
3. It appends three lines to your `CLAUDE.md` telling Claude how to use `ken find` before reading files.

Nothing runs between hook invocations. Ken is a short-lived CLI, not a daemon.

## Usage

For agents (automatic, via hooks):

```bash
ken map                           # injected at SessionStart
ken index path/to/file.ts         # run by PostToolUse on every edit
ken find handleCheckout           # agent calls this via Bash tool
```

For humans (optional):

```bash
ken outline src/api/routes.ts     # see one file's symbol tree
ken find                          # interactive search
ken stats                         # index size, symbol count, last update
ken doctor                        # verify hooks installed + index healthy
ken uninstall                     # remove hooks + .ken/ cleanly
```

## Languages

v0.1 ships with:

| Language    | Status | Notes |
|-------------|:------:|-------|
| Swift       |   ✓   | class, struct, actor, enum, extension, protocol, func, typealias |
| TypeScript  |   ✓   | incl. `.tsx` |
| JavaScript  |   ✓   | incl. `.jsx`, `.mjs`, `.cjs` |
| Python      |   ✓   |       |
| Go          |   ✓   |       |

Planned for v0.2: Rust, Ruby, Java, Kotlin. Adding a language is ~50 lines of tree-sitter query. [Contributions welcome.](#contributing)

## Performance

| Metric                          | Target          |
|---------------------------------|-----------------|
| Index size (per 100k LOC)       | ~5 MB           |
| Incremental re-index            | < 100 ms        |
| `ken find` query                | < 50 ms         |
| SessionStart map injection      | < 10 ms, < 2 KB |
| Cold install (`ken init`)       | < 5 s           |

Measured on Apple Silicon. Your mileage will vary with repo shape and SSD speed.

## FAQ

**Why not MCP?**
MCP requires a running server and per-client configuration. Ken works the moment you run `npx ken init` — no server, no config. When MCP stabilizes as a universal standard, a Ken MCP adapter will be trivial to add.

**Why not embeddings?**
Most of the time agents already know a symbol's name (or a close version of it). Exact lookup is 1000× cheaper and 10× faster than vector search. Ken may add a semantic-search layer in v2 *if users ask for it* — not before.

**Why NDJSON and not SQLite?**
Because the graph is meant to live in git. NDJSON is sorted, deterministic, diff-friendly, and merge-tool-compatible. PRs that change symbols show readable line diffs. SQLite files are binary — you can't review them, git can't merge them, and your history bloats. For very large repos Ken builds a gitignored SQLite cache on the side for fast queries; the NDJSON remains the source of truth.

**Does it send my code anywhere?**
No. Ken runs entirely locally. No network calls. No telemetry. No analytics. The graph lives in `.ken/` in your repo — that's it.

**Does it work with Cursor / Continue / other agents?**
v0.1 targets Claude Code's hook system. The CLI (`ken find`, `ken map`) works from any agent that can shell out. First-class integrations for other agents are planned.

**Should I commit `.ken/` to git?**
**Yes.** Ken's whole point is team-shareable, portable, reviewable memory. The graph is deterministic — same code yields the same bytes — so diffs are minimal and merges are clean. Only `.ken/.cache/` (derived query acceleration) is gitignored.

## Contributing

Ken is MIT-licensed and welcomes contributions — new language support, index improvements, integrations with other agents, bug reports. See [CONTRIBUTING.md](CONTRIBUTING.md) once it exists.

## License

MIT © Ken contributors. See [LICENSE](LICENSE).

---

<p align="center">
  <sub>Made by <a href="https://toistudios.io">Toi Studios</a></sub>
</p>
# ken
