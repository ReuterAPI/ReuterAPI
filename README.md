# ReuterAPI

**Roblox developer.** 11 years on the platform. 150+ published experiences,
9B+ cumulative visits, 20K peak concurrent players. Lead developer at Bloxine.

I build the parts a live game actually leans on: server-authoritative gameplay,
data that survives a rejoin, and the tooling a team needs to ship updates without
breaking saves.

**[reuterapi.github.io/ReuterAPI](https://reuterapi.github.io/ReuterAPI/)** — the same
thing as a page, with a work log.

---

### What I'm building in public

| Repo | What it is | State |
|---|---|---|
| [datastore-kit](https://github.com/ReuterAPI/datastore-kit) | session locking, retries and versioned migrations for player data | `v0.1.0` · DataStoreKit.rbxm |
| [rojo-starter](https://github.com/ReuterAPI/rojo-starter) | a Rojo project you can clone and ship from in five minutes | `v0.1.0` · place.rbxlx |
| [bulk-rename](https://github.com/ReuterAPI/bulk-rename) | Studio plugin that renames a whole selection at once | `v0.1.0` · BulkRename.rbxm |
| [systems-demo](https://github.com/ReuterAPI/systems-demo) | inventory, shop and daily rewards behind one server boundary | `v0.1.0` · place.rbxlx |

Every repo runs the same plumbing: a CI workflow on every push, Dependabot, and a
tag-driven release that builds the artifact and publishes it. Two of them carry test
suites (`tests/run.luau`) that run in CI.

### Recent work

- **11 Dec** — Static analysis wired into the editor for a 794-file Luau codebase: a signal
  map, a require graph with cycle detection, a risk scan and a frame-budget report.
- **10 Dec** — Pages live: a landing page and four project sites, each one a
  self-contained file with no build step.
- **9 Dec** — `v0.1.0` on all four repos, released with build artifacts. Issue
  templates across the board, and the first real reports written against
  [bulk-rename](https://github.com/ReuterAPI/bulk-rename/issues).
- **7 Dec** — CI, Dependabot and the tag-driven release workflow, so a tag builds the
  artifact and publishes it.

---

The rule I build around: the client is a hostile machine. It sends an item id and
nothing else — no prices, no quantities, no "I own this". The server re-derives every
decision from its own state and answers with `(ok, payload)`.

