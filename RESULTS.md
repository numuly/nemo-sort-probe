# Phase 2 sort probe results (Nemo 6.8.7 / 4aea587)

## Setup

- Probe: counting-only patch (`nemo-sort-probe.patch`), dumps every 500000 `compare_for_sort_internal` calls via `g_printerr`.
- 100K empty files: `/tmp/opencode/test-100k` (`f000000.txt`..`f099999.txt`), icon view, GUI run on `:0`.
- gsettings: `sort-directories-first=true`, `sort-favorites-first=true`.
- PR #3939 final commit (unprofiled probe base for perf): `80e2291` (`perf/icon-index-o1`, icon-container change only; sort code unchanged).

## Probe counts (baseline 4aea587+probe, 60s window, still climbing)

| Metric | 60s cumulative | Per comparison |
|---|---:|---:|
| `cmp` (`compare_for_sort_internal`) | 4,000,000 | 1 |
| `fav_get` | 7,999,998 | 2 |
| `pin_get` | 7,999,998 | 2 |
| `is_dir` | 7,999,998 | 2 |
| `display_name_cmp` | 3,999,999 | ~1 |
| `collation_peek` | 7,999,998 | 2 |
| `collation_strcmp` | 3,999,999 | ~1 |

Notes: counts confirm structure (2 files per compare; favorite/pinning getters called unconditionally before `favorites_first` branch). Display-name collation key is cached on `NemoFile` (peek reads pointer; no key generation during sort). Getters do GType check + cached field read after init, not metadata reads.

## Uninstrumented perf (PR final 80e2291, 30s, 100K icon view)

`perf record -g -o /tmp/opencode/perf-prfinal-100k.data -- timeout 30 nemo --no-desktop /tmp/opencode/test-100k`
(27962 samples, ~24.9G cycles)

Self (no-children, `-g none`, >= shown):

| Symbol | Self | ~samples |
|---|---:|---:|
| `g_type_check_instance_is_a` | 1.04% | ~291 |
| `g_type_check_instance_cast` | 0.97% | ~271 |
| `nemo_file_get_is_favorite` | 0.75% | ~210 |
| `g_type_check_instance_is_fundamentally_a` | 0.43% | ~120 |
| `compare_by_display_name` | 0.28% | ~78 |
| `nemo_file_compare_for_sort_internal` | 0.27% | ~75 |
| `nemo_file_compare_for_sort` | 0.18% | ~50 |
| `nemo_file_get_pinning` | 0.18% | ~50 |
| `nemo_file_is_directory` | 0.09% | ~25 |
| `__strcmp_evex` (nemo, includes non-sort) | 1.35% | ~378 |
| `g_strcmp0` / collation peek | <0.05% (not visible) | - |

For reference, larger self hotspots: `g_hash_table_lookup` 2.71%, `_int_malloc` 1.98%, mutex/locks, pango/harfbuzz/layout.

## Decision

| Item | Conclusion |
|---|---|
| Repeated getter calls | Confirmed by probe |
| Sort-path CPU share | ~1.75% self for listed sort-specific symbols (this window) |
| GType/strcmp attribution to sort | Not split |
| Repeated resort impact | Not measured independently |
| Phase 2 getter optimization | Deferred, no patch |
| PR #3939 | Keep current scope |

## Caveats

- 27,962 samples; small symbol shares (e.g. pinning ~50 samples) are noisy. Do not treat simple error bounds as strict confidence intervals.
- ~1.75% is sum of listed sort-specific symbol self costs, not full sort-callchain inclusive cost (global type checks/strcmp not attributed).
- 30s window did not settle (comparisons still climbing at 4M); represents load+repeated-resort window, not a clean post-load steady state.
- Probe counters are counting-only; do not use instrumented build for timing.

## Next (not started)

Trace `g_hash_table_lookup` call chain (2.71% self, larger than any single sort symbol) before attributing cost; also attribute `_int_malloc` / Pango-HarfBuzz by call chain.
