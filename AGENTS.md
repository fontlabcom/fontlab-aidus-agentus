---
this_file: AGENTS.md
---

# fontlab-aidus-agentus: agent guide

Aidus Agentus is the coding agent that runs inside FontLab 9: a PythonQt chat dock
(`src/fontlab_aidus_agentus/plugin/ui.py`) plus a separate Python 3.13+ AgentPool brain.
It writes code for the FontLab Python packages. Read [README.md](README.md) and the
[architecture guide](src_docs/md/guides/architecture.md) first.

## Owner priority: functional progress first (2026-11-15)

Make large, swift advances in working functionality. Visible user problems and
coherent feature increments come first; this supersedes older demands to finish
exhaustive testing or to build test infrastructure before implementation. Keep
packages coherent: check shared APIs, imports and lazy aliases, data formats,
dependency direction, object ownership, installers, launchers and examples, and
update providers and consumers together. Use small smoke checks and focused
regression tests; queue detailed testing with its concrete remaining checks. Do not
call untested native, installed or published behaviour verified. Keep delivery
hooks, preservation rules, licence and privacy duties, exclusions and holds.

## Layout

| Need | Path |
| --- | --- |
| Host entry point and installer (Python 3.11) | `src/fontlab_aidus_agentus/` |
| Chat dock and brain process | `src/fontlab_aidus_agentus/plugin/` |
| AI brain (Python 3.13+) | `src/fontlab_aidus_agentus/core/` |
| Menu scripts, the only ones exposed in FontLab | `Scripts/Aidus Agentus/` |
| Checks run inside FontLab | `run_in_fontlab/` |
| Agent roles, tools and models | `src/fontlab_aidus_agentus/core/agents.yml` |
| Documentation source and its tests | `src_docs/`, `tests_docs/` |

## Test, build, release

- Tests: prepare `.venv` and `.venv-host` as in README.md, then run `./test.sh`.
  `AIDUS_TEST_PYTHON` and `AIDUS_HOST_PYTHON` select existing interpreters.
- Package: `uv build`, or `./build.py` on a tagged, clean tree.
- Documentation: in a Python 3.13 environment with the hash-locked
  `src_docs/requirements.txt`, run `sh src_docs/build.sh`, then
  `python -B -m unittest discover -s tests_docs -v`. `docs/` is generated; do not edit it.
  Every push to `main` rebuilds and publishes it.
  Keep the source epoch, the source-to-output lineage and complete parity of tracked,
  ignored and untracked output.
- Release: `./release.py` commits, tags the next patch version, builds and pushes. Every
  pushed `vX.Y.Z` tag starts `release.yml`: GitHub release, then PyPI by Trusted
  Publishing. `./publish.py` does the same and waits for PyPI.

## Rules

- Host code (`fontlab_aidus_agentus`, `.plugin`) stays Python 3.11 and imports no AI library.
  The brain (`.core`) is 3.13+.
- What the agent knows about the packages is in
  `src/fontlab_aidus_agentus/core/prompts/fontlab_api.md`. When a package is added, renamed or
  dropped, change that table and `tests/test_residue_port.py` together. Describe only APIs you
  have read in the package's README or source; never invent import names.
- Never read, copy or print `.env`, provider keys or `~/.config/aidus_agentus/config.json`.
  Tests run with an empty HOME and no `*_API_KEY`, and never load provider keys. Do not
  publish private prompts, private paths or credentials.
- Copy nothing from the retired legacy repository's `vendor/` checkouts (GPL and AGPL code
  among them). Keep third-party reference code, licences and notices as they are.
- Do not format whole directories: a formatter run in v1.1.20 broke the licence copy check.
- Read PLAN.md, TODO.md and WORK.md before work. Run graph impact analysis before changing
  source symbols and graph change analysis before a commit.
- The pre-push gate requires 80 % coverage on each changed production module. Do not bypass
  it (no `--no-verify`), do not force-push, do not rewrite history.
- Keep `install.vfpy` byte-identical in every installer repository.
- Issue 123 stays paused.

## FontLab

- Do not start FontLab, enable its MCP listener or install into its user folder from a
  development session; the owner manages those. Tests use fakes of `fontlab`, PythonQt and
  QProcess. Exception (owner, Issue 250): released, gated packages may be installed into
  `~/Library/Application Support/FontLab/FontLab 9/` and tested live. Record the previous
  installed version first. Never touch FontLab preferences, Output folders or update queues.
- Live font testing (owner, 2026-11-10): test, verify and edit in the font open in FontLab 9,
  even if the owner might be working in it. If none is open, open a VFJ from `~/Desktop`
  (those files are for agents). Add what the test needs and save. One native run at a time.
  Do not quit or restart FontLab, and do not close fonts from Python (it has crashed the host).
- FontLab 9.2 never frees strings and `fl*` objects returned to Python (Fontlab/fl#8772).
  In whole-font loops read names, unicodes and layers from `package.fgPackage`.
- Report native defects only as detailed issues in https://github.com/fontlab/fl, with
  suggested code changes. No pull requests in Proteus, FontGate or pyfontgate, and never
  edit the local C++ snapshot.

## Delivery

- Keep product work in an isolated clone or worktree of `origin/main`; never pull, switch or
  reset the owner's checkout. Merge `origin/main` again before pushing and keep both sides'
  work, including CHANGELOG, PLAN and TODO entries. Rerun the suite, lint and graph change
  analysis, push, then verify the remote SHA and CI.
- Delegation (owner, Issue 250): plan with `superpowers:subagent-driven-development`;
  send bulk, well-specified work to Codex with `codex-delegate`, and use
  `claude-delegate` or `cursor-delegate` for second opinions or independent work.
- Get an independent review before a milestone commit; the author does not approve their
  own work. Delegated workers never commit, push or tag.
- Move verified-solved TODO items to CHANGELOG, keep unverified native and artifact checks
  open, and continue with the next item.
- Before removing obsolete branches or files, prove integration, keep recoverable unique
  work and check worktree attachments. Keep sealed reports, licences and private data.
