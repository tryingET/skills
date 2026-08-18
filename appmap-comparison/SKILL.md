---
name: appmap-comparison
description: Build portable before/after/merged AppMap comparison bundles from an existing appmap compare report.
---

# Skill: Build Interactive AppMap Comparisons

Create self-contained `*.compare.diff.sequence.json` files which a reviewer can open
in the AppMap VS Code extension. Each bundle contains the sequence diagram recorded
before the change, the diagram recorded after it, the merged semantic diff, and the
base/head event alignment used for synchronized change navigation.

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

## Validate the output

Every generated file must satisfy:

```text
kind          = appmap.sequence-comparison
schemaVersion = 1
base          = serialized sequence Diagram
head          = serialized sequence Diagram
diff          = serialized merged diff Diagram
changes       = ordered list of semantic changes
```

Validation example:

```sh
find "$report_dir/diff" -type f -name '*.compare.diff.sequence.json' -print0 |
while IFS= read -r -d '' bundle; do
  jq -e '
    .kind == "appmap.sequence-comparison" and
    .schemaVersion == 1 and
    (.base.actors | type == "array") and
    (.head.actors | type == "array") and
    (.diff.actors | type == "array") and
    (.changes | type == "array")
  ' "$bundle" >/dev/null
done
```

A clean comparison can legitimately have zero bundles because `changedAppMaps` is
empty. A changed AppMap can also contain an empty `changes` list if its structural
change is outside the rendered sequence diagram; preserve the bundle as evidence.

## Publication contract

Leave the bundles under the compare report's `diff/` directory. The
`getappmap/review-action` packages them into a workflow artifact and adds an artifact
note to the PR review.

The files are data, not executables. A privileged publisher may copy and upload them,
but must never execute content obtained from an untrusted PR artifact.

## Viewer behavior

The companion VS Code comparison editor uses each change's stable ID and its
`baseEventIds`, `headEventIds`, and `diffEventIds` to:

- navigate previous/next behavioral changes;
- highlight the corresponding action in all three panes;
- show a ghost state when an action exists on only one side;
- synchronize before/after scrolling;
- retain the merged semantic diff as the authoritative overlay.

Sequence Diagram is the first supported view. The same portable comparison envelope
can later add aligned Dependency Map, Trace View, and structural/performance Flame
Graph representations without changing the recording lifecycle.
