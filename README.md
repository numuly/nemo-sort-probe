# nemo-sort-probe

Technical record for Nemo performance investigation/validation work around PR #3939.

## Index

- **Phase 1/2 (sort path investigation):** `nemo-sort-probe.patch` + [`RESULTS.md`](RESULTS.md) — throwaway counters for sort comparator/getter calls, plus uninstrumented perf conclusion (no Phase 2 sort-getter patch).
- **Phase 3 (a11y path optimization/verification):** [`A11Y-RESULTS.md`](A11Y-RESULTS.md) — reviewer-reported AT-SPI O(n) hotspots, patch verification, 3-run A/B medians, perf confirmation, correctness smoke, PR outcome.

> Related: [numuly/nemo-perf-icon-index-fix](https://github.com/numuly/nemo-perf-icon-index-fix) is the separate evidence/package repo for the PR #3939 batch-only `g_list_index` fix (patch + perf/AT-SPI artifacts). This repo is the investigation log; it also records Phase 3 verification of the reviewer's follow-up index-cache patch (a different patch layered on top of the PR).

## Sort probe (Phase 1/2)

Throwaway instrumentation patch for Nemo 6.8.7 (`4aea587`) sort-pipeline investigation.

## What it counts

- `cmp`: `nemo_file_compare_for_sort_internal()` entries
- `fav_get` / `pin_get`: `nemo_file_get_is_favorite()` / `nemo_file_get_pinning()` calls at `nemo_file_compare_for_sort_internal()` call sites (sort-comparator only)
- `is_dir`: `nemo_file_is_directory()` calls inside sort_internal directory-first check
- `display_name_cmp`: `compare_by_display_name()` calls (sort/list-sort paths)
- `collation_peek` / `collation_strcmp`: display-name collation key peeks / strcmp calls inside `compare_by_display_name()`

Counters are dumped every 500000 comparisons via `g_printerr("[sort-probe] ...")` (counting probe only; do not use this build for timing/perf).

## Apply

```sh
git clone --depth 1 https://github.com/linuxmint/nemo.git
cd nemo
git checkout 4aea587
patch -p1 < /path/to/nemo-sort-probe.patch
meson setup build && meson compile -C build
```

## Note

Display-name collation key is already cached on `NemoFile` (`display_name_collation_key`, updated on name change). The probe measures peek/strcmp/getter overhead during sort, not key generation.

## License

GPL-2.0 (see `LICENSE`). This repository contains documentation/results and a throwaway patch targeting Nemo (GPL-2.0).
