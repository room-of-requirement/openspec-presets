# openspec-presets

The fleet's shared [OpenSpec](https://github.com/Fission-AI/OpenSpec) setup, as a
preset collection (OpenSpec 2.4+). Plan: ergodicsystems/hq#434.

- `presets/fleet.yaml`: the rules and lifecycle actions every enrolled repo follows.
  Each repo keeps its own `context` and repo-only rules in `openspec/config.yaml`;
  a change gets the preset's settings first, then the repo's.

**Not linked yet.** Linking needs every machine and CI job that touches a repo on
OpenSpec 2.4 or later: older versions ignore a preset link without a warning. It also
needs a spike on how the Nix-sandboxed `openspec-validate` checks read a private
preset (no network, no git credentials).

Changing a preset changes what agents do, and `auto` actions run without asking.
Review changes here like code. A repo picks up a new version only through its own
pull request (`openspec preset update`).
