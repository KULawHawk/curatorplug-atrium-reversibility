# `curatorplug-atrium-reversibility` — Design

**Status:** v0.2 — RATIFIED 2026-05-08. Jake ratified all 4 DMs as recommended ("continue" against the explicit `ratify`-default convention, same pattern as atrium-safety + PLUGIN_INIT + CURATOR_AUDIT_EVENT). Implementation cleared to begin. P1 lands as Curator v1.2.0; P2 lands as `curatorplug-atrium-reversibility` v0.1.0; P3 is regression sweep + doc updates.
**Date:** 2026-05-08
**Authority:** Subordinate to Atrium `CONSTITUTION.md`. Implements Constitution **Principle 3 (Reversibility)** as a *cross-cutting enforcement layer* over Curator's destructive operations — paralleling how `curatorplug-atrium-safety` implements Principle 2 (Hash-Verify-Before-Move).
**Companion documents:**
- `Atrium\CONSTITUTION.md` — supreme authority. Principle 3 is the invariant this plugin defends.
- `Atrium\NAMES.md` — establishes the `curatorplug-*` distribution / `curatorplug.*` Python namespace convention. This package follows it.
- `curatorplug-atrium-safety\DESIGN.md` v0.4 IMPLEMENTED — sibling plugin enforcing Principle 2. This design intentionally mirrors its structure (DM-driven, 3-session implementation, lax/strict mode env var, Curator-side hookspec amendment for the pre-event hook).
- `Curator\src\curator\plugins\hookspecs.py` — the file P1 of this design adds one new hookspec to.
- `Curator\src\curator\services\cleanup.py` — the file P1 wires the new hookspec into.
- `Curator\src\curator\storage\repositories\file_repo.py` — the existing repo this plugin queries to determine "bytes preserved elsewhere" reversibility status.

---

## 1. Scope

### 1.1 The problem

Atrium Constitution Principle 3 (Reversibility) requires destructive operations to have a recovery path. Curator has several destructive operations; most are already reversible by construction:

| Operation | Current Curator behavior | Principle 3 status |
|---|---|---|
| `MigrationService.move` (cross-source) | Verifies dst hash matches src before deleting src; preserves src on verify failure | ✅ Reversible (Principle 2 + audit log) |
| `TrashService.move_to_trash` | Moves file metadata to trash table; preserves bytes on disk | ✅ Reversible (intentionally) |
| File overwrite via same-name conflict | Already raises `FileExistsError` rather than overwriting | ✅ Defended |
| Index pruning (LineageService) | Affects metadata only; bytes survive on disk | ✅ Recoverable (rescan rebuilds) |
| **`CleanupService.purge_trash`** | **DELETES bytes from disk + removes trash entries** | ❌ **IRREVERSIBLE — the gap** |

`CleanupService.purge_trash` is the constitutional gap: it permanently destroys bytes without checking whether the user has any way to recover them. A user who accidentally trashed their only copy of an irreplaceable file, then runs a routine `curator cleanup purge`, has just lost that file forever — and Curator's own audit log confirms the loss but doesn't prevent it.

### 1.2 What this plugin does

When `CleanupService.purge_trash` is about to delete a file's bytes from disk, this plugin:

1. **Looks up reversibility evidence** — queries `file_repo` for FileEntities in OTHER source roots that share the same `xxh3_128` hash as the trashed file. If such a duplicate exists, the bytes survive somewhere else; the purge is reversible-by-recovery from that location.
2. **Applies enforcement based on mode:**
   - **Lax mode (default):** observes only. If no duplicate is found, emits a `reversibility.warned` audit event but allows the purge to proceed.
   - **Strict mode (env-var opt-in):** if no duplicate is found, raises `ReversibilityError`. `CleanupService.purge_trash` catches the error and converts the operation to a refused outcome (parallel to how `MigrationService` handles `ComplianceError` from atrium-safety).
3. **Emits structured audit events** — `reversibility.approved`, `reversibility.refused`, `reversibility.warned` — under `actor='curatorplug.atrium_reversibility'` via the `curator_audit_event` hookspec (Curator v1.1.3+).

Like atrium-safety, this plugin is auto-discovered via setuptools entry point at Curator startup. No new infrastructure required on the user's side beyond `pip install`.

### 1.3 What this plugin is NOT

- **Not a backup tool.** This plugin doesn't *create* recoverable copies; it *checks* whether a recoverable copy exists elsewhere in Curator's index. Backup is a separate concern.
- **Not a replacement for `TrashService`.** Trashing remains the safe default; this plugin only enforces reversibility at the *purge* (post-trash) step.
- **Not enforcement for non-Curator delete operations.** Files deleted directly from disk (outside Curator) are out of scope — Curator can't intercept what happens outside its hookspec surface.
- **Not coverage for all destructive operations** in v0.1.0. Just trash-purge. Future versions may extend to migration-without-keep, lineage-prune-with-bytes-loss, etc., each as its own scoped DM cycle.
- **Not a ransomware detector.** Compromised plugins or malicious users with shell access can still permanently delete data outside Curator's enforcement boundary. The plugin defends against accidental data loss, not adversarial deletion.

---

## 2. Invariants the design must preserve

1. **Existing `CleanupService` works unchanged when this plugin is not installed.** The new Curator-side hookspec must be additive and gracefully no-op when no plugin implements it.
2. **Existing `TrashService` is untouched.** Reversibility enforcement happens at purge, not at trash; users can trash freely without invoking this plugin's logic.
3. **The plugin defaults to lax mode.** Strict mode is opt-in via `CURATORPLUG_ATRIUM_REVERSIBILITY_STRICT` env var. A first-time user installing the plugin sees no behavior change unless they explicitly opt in.
4. **Refusals don't crash.** Strict-mode `ReversibilityError` propagates only as far as `CleanupService.purge_trash`, which catches it and records the operation as refused-not-failed (parallel to how MigrationService handles ComplianceError → MigrationOutcome.FAILED with the error string preserved).
5. **No new state.** The plugin queries existing Curator state (`file_repo`, `audit_repo`) to make decisions. It doesn't introduce a new database table, schema, or sidecar file.
6. **Audit emission via `curator_audit_event`.** Every decision (approved / refused / warned) lands in Curator's audit log under `actor='curatorplug.atrium_reversibility'` for queryability and Constitution Principle 4 (No Silent Failures) compliance.

---

## 3. Decisions Jake needs to make

### DM-1 — Operational definition of "reversibility"

**Question.** What evidence counts as proof that a destructive operation is reversible?

Options:

- (a) **Audit-log presence is sufficient.** If the file's history is recorded in `migration_audit`, the user has metadata to know what was lost; that's "reversible" enough.
- (b) **Bytes-preserved-elsewhere is required.** A duplicate file (same `xxh3_128`) must exist in another Curator-indexed location. Metadata alone isn't recovery; bytes are.
- (c) **Either suffices, configurably.** Plugin accepts a config flag for which definition to enforce.

**Recommendation (mine):** (b) — **bytes-preserved-elsewhere**.

Rationale: Operational reversibility means "we can get the file back." Metadata in an audit log tells the user what they had; it doesn't give it back. Curator already maintains the hash-dup index (`lineage_hash_dup` core plugin) for deduplication purposes, so querying it costs essentially nothing. (a) is too weak — a user who only has audit-log evidence of a deleted unique file is still bereft of the file. (c) is unnecessary complexity for a v0.1.0 plugin.

**RATIFICATION STATUS:** ✅ RATIFIED 2026-05-08 by Jake. Operational reversibility is defined as bytes-preserved-elsewhere: a duplicate file (same `xxh3_128`) must exist in another Curator-indexed source. Audit-log presence alone is metadata-without-recovery and does not satisfy Principle 3.

### DM-2 — Scope of enforcement

**Question.** Which Curator operations does v0.1.0 enforce reversibility for?

Options:

- (a) **All destructive operations.** Trash purge, migration-without-keep (currently doesn't exist as a flag but might in future), lineage-prune-with-bytes-loss, anything that destroys bytes.
- (b) **Just trash purge.** The single most clearly irreversible operation; a focused MVP scope.
- (c) **Configurable scope.** Env var lists which operations to enforce.

**Recommendation (mine):** (b) — **just trash purge** for v0.1.0.

Rationale: Trash purge is the only Curator operation that *definitionally* destroys bytes with no opportunity to undo. Migration always leaves the source in place until verify succeeds; lineage-prune affects metadata not bytes; same-name conflicts already error out. Starting with the clearest gap means the plugin ships fast, the user experience is predictable, and future expansion (migration-without-keep, future delete operations) becomes its own scoped DM cycle. (a) overreaches; (c) is premature optimization.

**RATIFICATION STATUS:** ✅ RATIFIED 2026-05-08 by Jake. v0.1.0 enforces just trash purge (`CleanupService.purge_trash`). Other potentially-destructive operations (migration-without-keep, lineage-prune-with-bytes-loss) are out of scope for v0.1.0 and tracked in §7 deferrals; each is its own future DM cycle.

### DM-3 — Verification mechanism for "bytes preserved elsewhere"

**Question.** How does the plugin query whether a duplicate copy exists?

Options:

- (a) **Hash-dup index lookup.** Plugin calls `file_repo.find_by_hash(xxh3_128)` and checks whether ANY entry exists with a different `source_id` than the trashed entry.
- (b) **Lineage walk.** Plugin walks the file's lineage graph (via `LineageService`) looking for sibling FileEntities marked as duplicates.
- (c) **External backup target.** Plugin requires the user to configure a backup destination; verifies the backup contains the file.

**Recommendation (mine):** (a) — **hash-dup index lookup**.

Rationale: Curator already maintains the `lineage_hash_dup` core plugin which populates exact-match relationships at scan time. The plugin reuses this infrastructure with a one-line query. (b) is more general but slower (lineage walks can be O(file count) in pathological cases); also, (a) IS a special case of (b) since exact hash duplicates are the simplest lineage relationship. (c) imposes external configuration burden on the user and creates a dependency on infrastructure Curator doesn't currently manage. For v0.1.0, (a) is the cheapest verification with the strongest guarantee (hash equality is a real guarantee that bytes survive).

**RATIFICATION STATUS:** ✅ RATIFIED 2026-05-08 by Jake. Plugin queries `file_repo.find_by_hash(xxh3_128)` for hash-dup entries. If any entry exists with a different `source_id` than the trashed file, the bytes survive elsewhere and the purge is approved. Reuses Curator's existing `lineage_hash_dup` core-plugin index — no new state.

### DM-4 — Strict-mode opt-in mechanism

**Question.** How does a user enable strict mode (refuse purges with no recovery path) instead of the lax default (observe only)?

Options:

- (a) **Env var `CURATORPLUG_ATRIUM_REVERSIBILITY_STRICT`.** Mirrors `curatorplug-atrium-safety`'s `CURATORPLUG_ATRIUM_SAFETY_STRICT`. Read at plugin instantiation.
- (b) **CLI flag `--strict-reversibility`** on `curator cleanup purge`. Per-invocation control.
- (c) **Config file `[plugins.atrium_reversibility]` section** in `curator.toml`. Persistent per-user.

**Recommendation (mine):** (a) — **env var, mirroring atrium-safety**.

Rationale: Cross-plugin consistency. Once Jake learns the `CURATORPLUG_ATRIUM_*_STRICT` pattern from atrium-safety, every future atrium-* plugin follows it. (b) is more granular but adds CLI surface and forces every invocation to remember the flag. (c) is the right long-term answer but requires plugin-config integration that doesn't exist yet (atrium-safety's DESIGN.md also defers this to "v0.3.0+ candidate"). For v0.1.0, (a) is the simplest path and consistent with the established pattern.

**RATIFICATION STATUS:** ✅ RATIFIED 2026-05-08 by Jake. Strict mode is enabled by setting `CURATORPLUG_ATRIUM_REVERSIBILITY_STRICT=1` (or `true`/`yes`/`on`, case-insensitive). Read at plugin instantiation, mirrors `CURATORPLUG_ATRIUM_SAFETY_STRICT`.

---

## 4. Module structure (DMs ratified: DM-1 = b, DM-3 = a, DM-4 = a)

Mirrors `curatorplug-atrium-safety`'s structure for consistency:

```
curatorplug-atrium-reversibility/
├── pyproject.toml                                  # entry-point declaration
├── README.md                                       # status + usage + refusal examples
├── DESIGN.md                                       # this file
├── CHANGELOG.md                                    # release history
├── src/
│   └── curatorplug/
│       └── atrium_reversibility/
│           ├── __init__.py                         # __version__, public exports
│           ├── exceptions.py                       # ReversibilityError
│           ├── verifier.py                         # find_duplicates_elsewhere helper
│           ├── enforcer.py                         # decide()/enforce() pure logic
│           └── plugin.py                           # AtriumReversibilityPlugin
└── tests/
    ├── unit/                                       # pure-logic tests
    └── integration/                                # real-Curator tests
```

Entry point in `pyproject.toml`:

```toml
[project.entry-points.curator]
atrium_reversibility = "curatorplug.atrium_reversibility.plugin:plugin"
```

Module-level `plugin` instance (same pattern as atrium-safety's class-vs-instance entry-point fix).

---

## 5. Hook surface

| Hook | Status | Direction | Purpose |
|---|---|---|---|
| `curator_pre_purge` | **NEW hookspec proposed in Curator (P1)** | Plugin implements; Curator calls | Called by `CleanupService.purge_trash` BEFORE deleting bytes. Receives `(trash_id, file_id, source_id, dst_path, src_xxhash)`. Plugin queries `file_repo.find_by_hash(src_xxhash)` for duplicates in other sources. On no-duplicate strict mode: raises `ReversibilityError`. CleanupService catches and converts to refused outcome. |
| `curator_audit_event` | Curator v1.1.3+ (existing) | Plugin calls; core writer persists | Plugin emits `reversibility.approved` / `reversibility.refused` / `reversibility.warned` events with structured `details` (mode, reason, found_duplicates_count, dst_path). |
| `curator_plugin_init` | Curator v1.1.2+ (existing) | Plugin implements; Curator calls at startup | Plugin saves `self.pm = pm` to enable later `pm.hook.curator_audit_event(...)` calls and `pm.hook.curator_source_read_bytes(...)` queries via the file_repo (which it accesses via the pm singleton). |

The single new hookspec required (`curator_pre_purge`) is the analogue of atrium-safety's `curator_source_write_post`, except:
- Fires BEFORE the operation (not after) so it can refuse via raised exception
- Specific to `CleanupService.purge_trash` (one call site) rather than every cross-source migration
- Pluggy default `firstresult=False` applies; multiple plugins can implement it; refusal from ANY plugin propagates

---

## 6. Implementation plan

Three sessions, ~3.0h total — same shape as atrium-safety's three plans:

### P1 — Curator v1.2.0 (~45 min)

**Why minor (1.1.3 → 1.2.0)?** New hookspec adds a real public-API surface. Patch would be dishonest.

* Add `curator_pre_purge(trash_id, file_id, source_id, dst_path, src_xxhash)` hookspec to `src/curator/plugins/hookspecs.py` under a new "Trash lifecycle (v1.2.0+)" section.
* Modify `CleanupService.purge_trash` to fire the hookspec before each file's `os.unlink` / equivalent. Wrap in try/except for `ReversibilityError` (newly imported from this plugin's package — soft dependency via `try: from curatorplug.atrium_reversibility import ReversibilityError except ImportError: ReversibilityError = None`). Convert raised refusal to a `purge_outcome=REFUSED` with the error message preserved.
* Add 4-5 unit tests in `tests/unit/test_cleanup.py`:
  - Hookspec exists and is callable via `pm.hook.curator_pre_purge(...)`
  - Pre-purge hook fires for every file in a multi-file purge batch
  - Refusal from hookimpl converts purge to REFUSED outcome with reason preserved
  - Files refused are NOT deleted from disk (bytes survive)
  - Files approved (no hookimpl OR hookimpl returns None) ARE deleted (regression guard)
* Update `CHANGELOG.md` `[1.2.0]` entry.
* Bump version 1.1.3 → 1.2.0.
* Commit, tag `v1.2.0`, push.

### P2 — `curatorplug-atrium-reversibility` v0.1.0 (~1.5h)

* `pyproject.toml` with name, version `0.1.0`, entry point pointing at `curatorplug.atrium_reversibility.plugin:plugin`.
* `src/curatorplug/atrium_reversibility/__init__.py` exposing `__version__`, `ReversibilityError`, `AtriumReversibilityPlugin`.
* `exceptions.py` — `ReversibilityError(Exception)`.
* `verifier.py` — pure helper `find_duplicates_elsewhere(file_repo, src_xxhash, exclude_source_id) -> list[FileEntity]`.
* `enforcer.py` — `EnforcementVerdict` enum + `EnforcementDecision` dataclass + `decide(trash_id, src_xxhash, duplicates, strict_mode) -> EnforcementDecision` + `enforce(decision)` raising `ReversibilityError` on REFUSE.
* `plugin.py` — `AtriumReversibilityPlugin` class with:
  - `__init__(strict_mode=None)` reading env var
  - `curator_plugin_init(pm)` saving `self.pm`
  - `curator_pre_purge(trash_id, file_id, source_id, dst_path, src_xxhash)` orchestrating: fetch duplicates → call decide → emit audit → call enforce
  - `_fire_audit_event(...)` helper mirroring atrium-safety's
  - Module-level `plugin = AtriumReversibilityPlugin()` for entry-point auto-discovery
* `tests/unit/` — ~8 unit tests covering: env-var parsing, decide()'s 4 verdict paths (no-dups + strict = REFUSE; no-dups + lax = WARN; dups-found = OK; trash_id None = OK fallback), enforce() raising on REFUSE only.
* `tests/integration/test_curator_runtime.py` — ~4 integration tests against a real `build_runtime`:
  - `test_purge_with_duplicates_proceeds_in_strict` (compliant case)
  - `test_purge_without_duplicates_refused_in_strict` (headline test)
  - `test_purge_without_duplicates_warned_in_lax` (advisory mode)
  - `test_audit_events_persist_under_correct_actor` (Constitution Principle 4)
* Update `CHANGELOG.md` `[0.1.0]` entry.
* Commit, tag `v0.1.0`, push.

### P3 — Regression sweep + doc stamps (~30 min)

* Run Curator's full slice with v0.1.0 plugin auto-discovered: confirm 357+/357+ still pass plus new cleanup tests.
* Run plugin's full suite: ~12 tests passing.
* Update this DESIGN.md v0.1 → v0.3 IMPLEMENTED with full implementation history under §10 revision log (skipping v0.2 RATIFIED since DRAFT → RATIFIED → IMPLEMENTED is the same-day collapse pattern atrium-safety used; v0.2 is the ratification-only stamp before P1 starts).
* Final commits + push.

---

## 7. Explicit v0.1.0 deferrals

These capabilities are intentionally OUT of scope for this design. Each is its own future design+ratification cycle if pursued.

- **Migration-without-keep enforcement.** Currently `MigrationService` always preserves src until verify; if a future flag enables "delete src immediately for performance," this plugin would extend to enforce reversibility there. No such flag exists today.
- **Lineage-prune with bytes-loss enforcement.** Currently lineage prune is metadata-only. If a future op trims bytes, this plugin extends.
- **Backup-target-based verification.** A user-configured backup directory whose presence proves reversibility. Requires Curator-side config integration which doesn't exist yet.
- **Whitelist of "safe to purge anyway" file types.** Some users may want to purge build artifacts, cache files, etc., without requiring duplicates. Requires per-user config; deferred until plugin config infrastructure (atrium-safety also deferred).
- **Bulk "I accept the risk" override.** A way to say "purge these N files even though no duplicate exists." Currently the only override is to switch from strict to lax mode; per-file overrides require richer interaction model.
- **Cross-instance reversibility checks.** "Is this file backed up to my OTHER Curator instance on machine X?" — requires multi-instance coordination, which Curator doesn't have today.

---

## 8. Cross-references

- `Atrium\CONSTITUTION.md` Principle 3 (Reversibility) — the constitutional invariant.
- `Atrium\CONSTITUTION.md` Principle 4 (No Silent Failures) — satisfied via `curator_audit_event` emission once P2 lands.
- `curatorplug-atrium-safety\DESIGN.md` v0.4 IMPLEMENTED — sibling design proving out the pattern this design mirrors.
- `Curator\src\curator\services\cleanup.py` — the file P1 modifies to fire `curator_pre_purge`.
- `Curator\src\curator\storage\repositories\file_repo.py` — the repo P2 queries for hash-duplicates.
- `Curator\docs\CURATOR_AUDIT_EVENT_HOOKSPEC_DESIGN.md` v0.3 IMPLEMENTED — the audit channel this plugin will consume.

---

## 9. Revision log

- **2026-05-08 v0.1** — first issued. Captures: §1 scope (the gap CleanupService.purge_trash represents in Constitution Principle 3 enforcement; what the plugin DOES via hash-dup index lookup; what it's NOT), §2 six invariants (additive Curator-side, TrashService untouched, lax default, refusals-not-crashes, no new state, audit-via-existing-hookspec), §3 four DMs (operational definition, scope, verification mechanism, strict-mode opt-in) with recommendations awaiting Jake's ratification, §4 module structure mirroring atrium-safety, §5 hook surface (one new Curator-side hookspec required as prerequisite), §6 ~3.0h three-session implementation plan (P1 Curator v1.2.0, P2 plugin v0.1.0, P3 regression + docs), §7 explicit v0.1.0 deferrals (6 items), §8 cross-references. Project directory created at `C:\Users\jmlee\Desktop\AL\curatorplug-atrium-reversibility\` with this DESIGN.md as the only file (no `pyproject.toml`, no `src/`, no git repo yet). Next step: Jake reviews DMs → ratifies (or modifies) → doc flips to v0.2 RATIFIED → P1 (Curator v1.2.0) lands → P2 (plugin v0.1.0) lands → P3 (regression + docs) lands.
- **2026-05-08 v0.2** — RATIFIED. Jake ratified all 4 DM recommendations (DM-1 through DM-4) as written without modification (same `ratify`-default-on-`continue` convention used by all prior atrium-* + PLUGIN_INIT + CURATOR_AUDIT_EVENT plans). Doc status flips from "design proposal" to "approved spec"; P1 implementation cleared to begin. SPOF-mitigation: at this point the project's directory was promoted from a flat folder to a local `git init`'d repository (commit 3f10d0e was the first commit — DESIGN.md v0.1 + .gitignore). GitHub remote will be added during P2 once `pyproject.toml` + `src/` are scaffolded. No structural changes to the design — only ratification-status flips on each DM, the §4 header (now reads "DMs ratified"), and this revision-log entry.
