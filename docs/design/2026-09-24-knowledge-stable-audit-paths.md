# Stable knowledge identity in Read paths

## Problem

The control plane supplies an immutable repository ID, but the single-library
AgentBox materializer unpacked its archive directly into the knowledge root.
Ordinary Read audit retained a file path and outcome without the repository
identity. Looking up the Agent's current bindings later cannot establish its
historical mount. This affects failed reads as well as successful reads.

## Decision

Use the existing `repos/<slug>--<sha256(repo_id)[:12]>/` layout for every non-empty
Gateway-managed knowledge mount, including one library. The root index links
to each library's intact index. Citation roots, verified routes, library
discovery and label search use the same materialized paths. The prompt catalog
explains the extra level even when only one library is mounted.

This reuses ordinary Read audit: no new event, metadata hook, database table,
model call for attribution or per-read network request is introduced. A nonexistent page still
has an attributable attempted path when the caller uses the library prefix.
The shared root index has no individual library owner. Single-library access
may require one additional index Read before reaching a page.

Names are presentation; audit attribution uses the ID suffix. The path stays
the same when another library is added or removed. A rename changes the slug
but retains the identity suffix. No flat-path alias is installed: rebinding
must not silently redirect a remembered legacy path into another library.

## Compatibility and rollout

- Bundle and archive formats are unchanged. Relative links inside a library
  retain their directory context; published page bodies are not rewritten.
- Sync keeps existing staging validation, authoritative empty-bundle cleanup,
  per-Agent LocalSpawner isolation and reload session invalidation. Failed
  package validation preserves the previous materialization.
- K8s needs AgentBoxes running the updated image and a knowledge sync. Changing
  the Gateway image or reloading an old AgentBox alone does not update its
  materializer. Replace existing instances at an appropriate idle boundary.
  LocalSpawner needs the updated runtime process.
- Restored conversations may remember old flat links. New catalog paths are
  authoritative; stale links can fail and should be resolved from the catalog.
- Historical audit rows are not rewritten. Consumers may count stable paths
  already present, but must not infer old flat paths from current bindings.
- The standalone CLI's Portal snapshot materializer is a separate read-only
  flow, outside this Gateway/AgentBox audit change.

## Verification

Regression tests exercise single/multiple/single transitions, rebinding, legacy
file removal and failed-sync preservation; an integrated single-library test
materializes a real archive, discovers a page through label search, reads it
and verifies the citation retains the repository ID and stable page path.
Verified-route projection is checked for a single nested root. Existing
multi-library, citation, label routing, LocalSpawner isolation and resource
sync tests remain applicable. Deployment smoke is a separate acceptance step.
