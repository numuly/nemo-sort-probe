# nemo-sort-probe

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
