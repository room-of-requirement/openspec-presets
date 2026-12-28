# openspec-presets

The fleet's shared [OpenSpec](https://github.com/Fission-AI/OpenSpec) setup, as a
preset collection (OpenSpec 2.4+). Plan: ergodicsystems/hq#434.

- `presets/fleet.yaml`: the rules and lifecycle actions every enrolled repo follows.
  Each repo keeps its own `context` and repo-only rules in `openspec/config.yaml`;
  a change gets the preset's settings first, then the repo's.
- `schemas/fleet-spec-driven/`: the schema the preset uses. It is a fork of
  OpenSpec's built-in `spec-driven` schema, **forked from OpenSpec 2.4.2**, with one
  added artifact, `glossary` (see Glossary below). A fork is a snapshot: when a
  repo moves to a newer OpenSpec, diff this schema against the new built-in
  `spec-driven` (`openspec schema fork spec-driven <name>` in a scratch project) and
  carry over what changed. `openspec preset add` validates the schema when it links.

## How a change moves through the preset

```mermaid
flowchart LR
  P["proposal.md<br/>(Story, Example)"] --> G[glossary.md]
  G --> S["specs/(capability)/spec.md"]
  G --> D["design.md<br/>(prose Overview)"]
  S --> T[tasks.md]
  D --> T
  T --> I[Implement in a PR]
  I --> M{{fleet-glossary-merge}}
  M --> C{{fleet-archive-check}}
  C --> A["archive:<br/>specs/ and capability glossaries updated"]
  O{{fleet-overlap-check}} -.before create.-> P
```

Boxes are the artifacts `openspec` asks for, in dependency order. Hexagons are the
lifecycle actions, which are agent instructions, not checks: the overlap check runs
before a change is created, and the glossary merge then the archive check run before
archive. `proposal.md` leads with a **Story**: narrative prose about who is involved and
what changes for them. An **Example** follows it: one concrete use, what someone does
and what they see back, to ground the designer, the reader and the implementers. It
labels made-up values as made up and adds no requirements; those stay in specs. A change
with nothing observable to show (rare) says so in one line. Each capability's `## Purpose` in `spec.md` is the standing version
of that story, since the proposal is archived and not read again. Diagrams are optional and
small: several 3-to-6-node diagrams beside the paragraphs they illustrate, never one large
one. `design.md` is
written only when there is a real choice to record, and is prose, like an ADR: it opens
with a short Overview a reviewer can read on its own.

## Glossary

Domain words are defined once, in a glossary, and used everywhere else. Three places:

- **A change's `glossary.md`**, at the change root beside `proposal.md`. It lists the
  terms the change adds, changes or retires, per capability (`## <capability>`, then
  `### Added`, `### Changed`, `### Retired`), or the single line
  `No new or changed terms.` It is a pipeline artifact: `proposal` first, then
  `glossary`, then `specs` and `design`, so the words are settled before any
  requirement is written. Never put it under the change's `specs/`: its
  `specs/**/*.md` glob would count it as a spec and mark `specs` done without one.
- **A capability's `openspec/specs/<capability>/glossary.md`**, beside `spec.md`. It
  holds the terms that capability owns. The CLI reads only `spec.md` there, so the
  file does not affect validation (checked on 2.4.2).
- **The repo's root glossary** (`GLOSSARY.md` or `CONTEXT.md`, whichever exists): the
  terms several capabilities share.

One definition per term, repo-wide. A term defined in one glossary is linked, never
redefined, in another. Specs use the words and do not define them: a terms section in
a delta spec fails `openspec validate --strict`.

At archive, the `fleet-glossary-merge` action (before `fleet-archive-check`) applies
the change's `glossary.md` to the capability glossaries: Added appends, Changed
replaces the entry, Retired removes it, and a conflict stops the archive. Archive
itself copies only the delta specs, so without this the terms would be lost. A
recovered baseline lists the existing terms its spec relies on under Added, and the
merge creates the capability's glossary.

The entry format is [mattpocock/skills](https://github.com/mattpocock/skills)
`domain-modeling`'s GLOSSARY-FORMAT: a bold name, a one-sentence definition of what the
thing is, `_Avoid_:` aliases. Upstream names the root file `GLOSSARY.md`; some repos
still use `CONTEXT.md`. This preset reads either (garden#3842 tracks the preference
for `GLOSSARY.md`).

**Public on purpose.** The collection holds shared rules only, no secrets. Public means
CI runners, hosts and Kueue jobs need no credential to fetch it. Every repo that links it
must use OpenSpec 2.4 or later, because older versions ignore a preset link without a
warning. jackpkgs' `flakeModules.openspec` enforces that floor, and seeds this collection
from a flake input so the Nix-sandboxed check runs offline.

Changing a preset changes what agents do, and `auto` actions run without asking.
Review changes here like code. A repo picks up a new version only through its own
pull request (`openspec preset update`).
