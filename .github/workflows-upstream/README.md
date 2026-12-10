# Upstream workflows (paused in this fork)

These are storytold/vectorcraft's own CI and release workflows (ci.yml stays in workflows/ with manual-only runs, because the build tooling reads it). They are moved here so that
pushes to this fork don't start the full test matrix, nightly or signing jobs (which need the
upstream project's secrets). GitHub only runs files in `.github/workflows/`; move a file back
there to turn it on again.
