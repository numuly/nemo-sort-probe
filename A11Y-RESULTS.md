# Phase 3: AT-SPI accessibility path optimization (Nemo PR #3939)

Follow-up to the sort-path investigation (see `RESULTS.md`). This phase documents the a11y-path issue reported on PR #3939, the reviewer patch, local reproduction/verification, and what was pushed.

## Context

- Upstream PR: <https://github.com/linuxmint/nemo/pull/3939> (`numuly/nemo:perf/icon-index-o1` -> `linuxmint/nemo`)
- PR head at time of test: `80e2291e266a54783530dbd5a3140de8093180ff` ("icon-container: avoid O(n^2) g_list_index during bulk icon add")
- Reviewer: @Skoulikas944 (comment <https://github.com/linuxmint/nemo/pull/3939#issuecomment-8261892525>)
- Reviewer finding: with 20,000 files and an accessibility client connected, refresh remained ~16-20s CPU on master and with the PR. Two remaining O(n) list scans in the a11y path:
  - `nemo_icon_canvas_item_accessible_ref_state_set()` (~53% in reviewer profile): scans full icon list to detect "single selected icon", even for unselected icons.
  - `nemo_icon_canvas_item_accessible_get_index_in_parent()` (~29%): scans full list for icon position.
- Reviewer patch (on top of PR): store index on `NemoIcon`, mark indexes invalid on list changes, renumber once on demand (`O(n)` per invalidation, `O(1)` per query). Also skips the single-selected scan when icon is not selected. Reviewer reported 18-20s -> 3.4s in their setup.

## Patch

- Patch source: reviewer-provided diff in the PR comment (see link above); applied locally for verification.
- Apply check: extracted patch applied to a clean checkout of `80e2291` with `git apply --check` => exit 0.
- Files changed by patch: `libnemo-private/nemo-icon-canvas-item.c`, `libnemo-private/nemo-icon-container.c`, `libnemo-private/nemo-icon-private.h`, `libnemo-private/nemo-icon.h`, `src/nemo-icon-view-container.c`, `src/nemo-icon-view-grid-container.c`.
- Prepared local commit (not guessed email, no Co-authored-by): `dd7b940` "icon-container: cache icon indexes for a11y lookups" (credits @Skoulikas944 in body), pushed to PR branch as `80e2291..dd7b940`.

## Test setup

- Machine: Linux Mint 27, X11 (`DISPLAY=:0`), built-from-source nemo binaries (`meson`+`ninja`, `-j4`), run as `nemo --no-desktop /tmp/opencode/test-20k`.
- Test dir: 20,000 empty files (`f00000.txt`..`f19999.txt`).
- CPU metric: process `utime+stime+cutime+cstime` from `/proc/<pid>/stat` (clk_tck=100), sampled until CPU stable for 3s.
- Reload: Ctrl+R via xdotool (F5 via `--window` did not trigger reload in this env; Ctrl+R did; reload confirmed by CPU delta). Wall includes idle-detection window.
- A11y client: custom Python AT-SPI stress walker (`atspi-stress.py`) registered as AT-SPI listener; every 200ms walked Nemo accessible tree calling `get_index_in_parent()`, `get_state_set()`, and state checks. **Not Orca/Accerciser** (likely under-approximates real screen-reader query pattern/intensity).

## A/B results (3 runs each, alternating, a11y stress client)

| Case | Load CPU (runs 1-3) | Load median | Reload CPU (runs 1-3) | Reload median |
|---|---:|---:|---:|---:|
| PR baseline (80e2291) | 4.82 / 4.84 / 5.08 s | 4.84 s | 6.38 / 6.48 / 6.27 s | 6.38 s |
| + reviewer patch (dd7b940) | 3.22 / 3.17 / 3.31 s | 3.22 s | 4.32 / 4.43 / 5.05 s | 4.43 s |

Reference (1 run, no a11y client): baseline load 1.77s / reload 2.41s.

Direction matches reviewer report (a11y adds CPU; patch reduces it). Magnitude is smaller than reviewer’s 16-20s -> 3.4s (likely different a11y client/query pattern and environment).

## Perf confirmation (PR baseline, a11y stress, during reload)

`perf record -F 999 -g -p <pid>` showed the two reviewer-named hotspots:

| Symbol | Self |
|---|---:|
| `nemo_icon_canvas_item_accessible_ref_state_set` | 20.69% |
| `nemo_icon_canvas_item_accessible_get_index_in_parent` | 9.58% |

## Correctness smoke (patched build)

AT-SPI index checks (`get_index_in_parent()`, all children): contiguous `0..n-1`, no duplicates, no None/errors.

| Check | Result |
|---|---|
| Initial load (n=20000) | PASS |
| Ctrl+R reload (n=20000) | PASS |
| Add file + refresh (n=20001) | PASS |
| Delete files + refresh (n=19999) | PASS |
| Switch to list view and back to icon view (n=20000) | PASS |
| Selection/focus smoke (no selection, arrow focus move, Ctrl+A multi-select, delete attempt) | PASS (no crash; Selection interface reflected selection; `ref_state_set` exercised without crash) |

## Caveats

- Did not reproduce reviewer’s 16-20s -> 3.4s magnitude; custom AT-SPI walker is not a real screen reader.
- Reload automated with Ctrl+R (not F5) due xdotool/window behavior in this env.
- Single machine; 3 alternating runs (not a large statistical campaign).
- Quick check did not observe individual child AT-SPI `SELECTED` state bit; Selection interface and no-crash/ref_state_set exercise were confirmed.
- No Nemo source changes beyond the reviewer patch applied on top of PR #3939.

## Outcome

- Patch applied cleanly on `80e2291`, verified locally (directional perf + correctness smoke), pushed to PR branch as `dd7b940`.
- PR comment posted with honest numbers/limitations: <https://github.com/linuxmint/nemo/pull/3939#issuecomment-8288882906>
