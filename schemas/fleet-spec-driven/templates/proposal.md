# Proposal

## Why

<!-- Explain the motivation for this change. What problem does this solve? Why now? -->

## Story

<!-- Narrative prose: who is involved, what happens to them today, and what they
     will be able to do or rely on after this change. A few short paragraphs.
     User-story lines are welcome: "As a <who>, I want <what>, so that <why>."
     Actors and outcomes only, never how it is built.

     Diagrams are optional. Where one helps, put a SMALL Mermaid diagram (about
     3 to 6 nodes, one part of the story) right beside the paragraph it
     illustrates. Several small diagrams beat one large one. -->

## Example

<!-- One concrete use: what someone does and what they see back. For a command,
     the invocation and its output; for a service or operational change, the
     request or event and the observable result. Label made-up values as made up.
     It illustrates and adds no requirements; those stay in specs. If there is
     nothing observable to show (rare), say so in one line. -->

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
