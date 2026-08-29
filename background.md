# Background

Active contributors: Zachary BENSALEM, Sebastian Müller, Seth Karten, kt

Design rationale for Fleet Prime Agent. These pages record why the repo is
shaped the way it is today: the decisions that moved the engine out of the
tree, the boundaries between browser and server, and the policies that keep
dependency upgrades cheap.

- [Design decisions](background--design-decisions) — the why-history: de-vendoring,
  the web purity rule, transport choice, singletons, capability negotiation,
  installer coexistence, and dependency policy.
- [Cleanup opportunities](cleanup-opportunities) — verified leftovers
  from the vendored era that the decisions below made obsolete.

For current architecture rather than history, see
[Architecture](overview--architecture). The ADR-style record from the
vendored era lives in `docs/adr/` and is summarized in
[Design decisions](background--design-decisions).
