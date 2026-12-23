# Proposal

## Why

<!-- Explain the motivation for this change. What problem does this solve? Why now? -->

## At a glance

<!-- One high-level Mermaid diagram of the architecture or flow this change
     touches (about 12 nodes, glossary terms as labels), plus one caption line.
     What and where, not how: capabilities, systems and actors, never modules,
     functions or tables.
     Delete this section for a change with a single moving part. -->

```mermaid
flowchart LR
  A[Existing part] --> B[Part this change adds]
  classDef new stroke-width:3px
  class B new
```

<!-- Caption: what the diagram shows, and what the highlighted parts are. -->

## What Changes

<!-- Describe what will change. Be specific about new capabilities, modifications, or removals. -->

## Capabilities

### New Capabilities
<!-- Capabilities being introduced. Name each capability for a cohesive system
     behavior that can own related requirements as the system evolves. Do not name
     implementation tasks or proposal sections. Avoid broad catch-all names. Use
     kebab-case for path segments you introduce (e.g., user-auth or identity/user-auth)
     that follow the project's existing spec organization. Each creates
     specs/<capability-path>/spec.md. -->
- `<capability-path>`: <brief description of what this capability covers>

### Modified Capabilities
<!-- Existing capabilities whose REQUIREMENTS are changing (not just implementation).
     Only list here if spec-level behavior changes. Each needs a delta spec file.
     Use the exact existing path under openspec/specs/. Leave empty if no requirement
     changes. A change with no capabilities at all (pure refactor, tooling, docs)
     must set `skip_specs: true` in its .openspec.yaml - openspec validate rejects
     a zero-delta change without that marker. Do not invent a requirement just to
     satisfy validation. -->
- `<existing-capability-path>`: <what requirement is changing>

## Impact

<!-- Affected code, APIs, dependencies, systems -->
