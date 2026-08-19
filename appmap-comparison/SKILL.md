---
name: appmap-comparison
description: Build portable, view-neutral before/after AppMap comparison bundles from an existing appmap compare report.
---

# Skill: Build Interactive AppMap Comparisons

Create self-contained `*.compare.diff.sequence.json` files which a reviewer can open
in the AppMap VS Code extension. The filename remains sequence-specific for editor
compatibility, but the JSON envelope is the frozen, view-neutral
`appmap.comparison` schema version 1.

The first view payload is Sequence Diagram. Each bundle contains the diagram recorded
before the change, the diagram recorded after it, the merged semantic diff, and the
base/head event alignment used for synchronized change navigation. The same envelope
is reserved for Dependency Map, Trace View, and Flame Graph payloads.

This skill is deterministic. It does not interpret whether a change is safe; that is
`appmap-review`'s job. Run this skill **after** `appmap compare` has produced a report
with restored `base/` and `head/` directories and `change-report.json`.

## Arguments

```text
appmap-comparison <base-revision> <head-revision> [<report-directory>]
```

- `base-revision` and `head-revision` are recorded in each portable bundle.
- `report-directory` defaults to `${TMPDIR:-/tmp}/appmap-review/out/report`, the
  workspace used by `appmap-review`.

## Prerequisite

The AppMap CLI must provide:

```sh
appmap sequence-diagram-compare --help
```

When the command is not available, report that interactive comparison generation was
skipped and continue the behavioral review. Do not fail an otherwise valid review
while older CLI releases are still supported.

## Recipe

Run from the project root. The following script treats the compare report as the
source of truth and generates a bundle only for AppMaps listed as changed:

```sh
set -euo pipefail

BASE="${1:?base revision required}"
HEAD="${2:?head revision required}"
report_dir="${3:-${TMPDIR:-/tmp}/appmap-review/out/report}"
change_report="$report_dir/change-report.json"

if ! appmap sequence-diagram-compare --help >/dev/null 2>&1; then
  echo "Interactive AppMap comparison skipped: CLI command is unavailable."
  exit 0
fi

test -s "$change_report"

find_restored_appmap() { # <base|head> <appmap-id>
  local revision="$1" appmap_id="$2" expected
  expected="${appmap_id%.appmap.json}.appmap.json"
  find "$report_dir/$revision" -type f -path "*/$expected" -print -quit
}

jq -r '.changedAppMaps[].appmap' "$change_report" | while IFS= read -r appmap_id; do
  [[ -n "$appmap_id" ]] || continue
  base_appmap="$(find_restored_appmap base "$appmap_id")"
  head_appmap="$(find_restored_appmap head "$appmap_id")"

  if [[ -z "$base_appmap" || -z "$head_appmap" ]]; then
    echo "warning: cannot build interactive comparison for $appmap_id; restored AppMap missing" >&2
    continue
  fi

  output="$report_dir/diff/${appmap_id%.appmap.json}.compare.diff.sequence.json"
  mkdir -p "$(dirname "$output")"

  appmap sequence-diagram-compare \
    "$base_appmap" \
    "$head_appmap" \
    --scenario "$appmap_id" \
    --base-revision "$BASE" \
    --head-revision "$HEAD" \
    --output-file "$output"
done
```

Do not flatten the AppMap ID to a basename. Preserve its path below `diff/`; two test
runners or packages may legitimately produce the same basename.

## Frozen contract

Every generated file must satisfy the schema exported by `@appland/models` as
`appMapComparisonSchema`:

```text
kind                    = appmap.comparison
schemaVersion           = 1
scenario.id             = stable scenario id
recordings.base/head    = source recording names
capabilities.views      = per-view schema versions
changes                 = canonical BehavioralChange objects
views.sequence          = versioned base/head/diff diagrams + alignment
```

The envelope follows these compatibility rules:

- Breaking envelope changes increment top-level `schemaVersion`.
- Breaking payload changes increment only that view's `schemaVersion`.
- Additive fields are permitted and must be ignored by older consumers.
- Change IDs are opaque deterministic hashes, never positional numbers.
- Duplicate, otherwise-indistinguishable changes use suffixes beginning at `_2`.
- Unsupported views may be ignored; unsupported top-level schema versions must be
  rejected.

Validation example:

```sh
find "$report_dir/diff" -type f -name '*.compare.diff.sequence.json' -print0 |
while IFS= read -r -d '' bundle; do
  jq -e '
    .kind == "appmap.comparison" and
    .schemaVersion == 1 and
    (.scenario.id | type == "string") and
    .capabilities.views.sequence == 1 and
    (.views.sequence.base.actors | type == "array") and
    (.views.sequence.head.actors | type == "array") and
    (.views.sequence.diff.actors | type == "array") and
    (.views.sequence.alignment.actorOrder | type == "array") and
    (.changes | type == "array") and
    (all(.changes[]; .id | test("^chg_[0-9a-f]{20}(_[2-9][0-9]*|_[1-9][0-9]+)?$")))
  ' "$bundle" >/dev/null
done
```

A clean comparison can legitimately have zero bundles because `changedAppMaps` is
empty. A changed AppMap can also contain an empty `changes` list if its structural
change is outside the rendered Sequence Diagram; preserve the bundle as evidence.

## Behavioral changes

Each `BehavioralChange` has one stable ID shared by every view:

```json
{
  "id": "chg_0123456789abcdef0123",
  "kind": "call-added",
  "summary": "Added authorize",
  "head": { "eventIds": [3] },
  "views": {
    "sequence": {
      "head": { "eventIds": [3] },
      "diff": { "eventIds": [3] }
    }
  }
}
```

Future views add references to the same object rather than creating separate change
lists. This is how the comparison workspace keeps all tabs on one change cursor.

A structural action which does not own an AppMap event uses `elementIds` instead of
being dropped from `changes[]`. Consumers may navigate by event IDs when available
and retain the structural change as evidence otherwise.

## Publication contract

Leave the bundles under the compare report's `diff/` directory. The
`getappmap/review-action` packages them into a workflow artifact and adds an artifact
note to the PR review.

The files are data, not executables. A privileged publisher may copy and upload them,
but must never execute content obtained from an untrusted PR artifact.

## Viewer behavior

The companion VS Code comparison editor reads `changes[].views.sequence` to:

- navigate previous/next behavioral changes;
- highlight the corresponding action in all three panes;
- show a ghost state when an action exists on only one side;
- synchronize before/after scrolling;
- retain the merged semantic diff as the authoritative overlay.

Sequence Diagram is the first supported view. Dependency Map, Trace View, and
structural/performance Flame Graph views must attach their references to the same
`changes[]` objects and must not invent independent change identities.
