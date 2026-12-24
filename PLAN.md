---
this_file: PLAN.md
---

# Forward plan

Priority: usable generated Fly programs, package-aware menu scripts and guarded
metric edits. Keep the Python 3.11 host dock and the Python 3.13+ brain compatible
with the current App and Remopy packages.

## Native acceptance

The restructured host, installer and generated programs are checked outside
FontLab only. Acceptance in FontLab covers installation, the dock, provider login,
metric write refusals and programs generated for the other packages. Use an owned
font for generated programs. App's script API is `fly.ap.plugins`; the entry-point
group is still `fontlabapp.plugmix`. Procedure:
[manual tests](src_docs/md/guides/manual-tests.md).

## Brain cutover

Recover the missing historical provenance, then run every restored M1–M11 scenario
and the plugin and native MCP paths separately. Record failures and held cases and
repair confirmed defects before the new brain is used for operational work.

## Migration

Issue 123 implementation is paused. Keep the Issue 207 candidate separate from the
canonical source until it is reconciled. Issue 210 describes a later plugin split;
Issue 211 keeps follow-up checks.
