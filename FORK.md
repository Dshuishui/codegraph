# Maintenance fork

FM-Agent's maintenance fork of
[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph).

**Pinned base:** upstream `v1.5.0` (this fork's `main` is reset to that tag).
Upstream shipped the C macro-attribute extraction fix (issue #1211, PR #1311) in
v1.5.0, so this base carries it natively — no fork code patch is needed on top.

**Patches:** none currently — this base is byte-identical to upstream v1.5.0. The
fork is kept as standing infrastructure so an urgent fix upstream hasn't shipped
can be applied and released quickly if needed; each such fix would live as a
merged pull request here.

**Version marker:** `codegraph --version` → `1.5.0-fmagent.N` identifies a build
from this fork.

**Releases:** tagged `vX.Y.Z-fmagent.N`, each carrying self-contained per-OS
bundles (darwin/linux/windows, arm64/x64) with the native Rust extraction
kernel. FM-Agent's `install.sh` pins one via `CODEGRAPH_VERSION`.

**Policy:** pin to a base, don't chase upstream — update only when we need
something a newer upstream release carries. Upstream is tracked via the
`upstream` git remote (not a local branch).
