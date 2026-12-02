# Detection Coverage and Limitations

## Evidence
Source files: results/detect/summary.md, results/detect/false_positive/summary.csv, results/detect/false_positive/environment.txt, docs/DETECTION.md, scripts/run_false_positive.sh, results/detect/heap_buffer_overflow_asan.log, results/detect/stack_buffer_overflow_asan.log, results/detect/global_buffer_overflow_asan.log, results/detect/use_after_free_asan.log
Test configuration: clang with AddressSanitizer (-fsanitize=address) for detection logs; false-positive check uses OPT=-O2 and ASAN_OPTIONS=detect_leaks=0 (see results/detect/false_positive/environment.txt)

## Selected error cases
| Error type | Trigger | Observed diagnostic |
|---|---|---|
| Heap buffer overflow | `experiments/memory_errors/heap_buffer_overflow.c` (`main` at line 28) | `ERROR: AddressSanitizer: heap-buffer-overflow` (`SUMMARY: AddressSanitizer: heap-buffer-overflow .../experiments/memory_errors/heap_buffer_overflow.c:28:17 in main`) |
| Stack buffer overflow | `experiments/memory_errors/stack_buffer_overflow.c` (`main` at line 31) | `ERROR: AddressSanitizer: stack-buffer-overflow` (`SUMMARY: AddressSanitizer: stack-buffer-overflow .../experiments/memory_errors/stack_buffer_overflow.c:31:19 in main`) |
| Global buffer overflow | `experiments/memory_errors/global_buffer_overflow.c` (`main` at line 29) | `ERROR: AddressSanitizer: global-buffer-overflow` (`SUMMARY: AddressSanitizer: global-buffer-overflow .../experiments/memory_errors/global_buffer_overflow.c:29:21 in main`) |
| Heap use-after-free | `experiments/memory_errors/use_after_free.c` (`main` at line 31; exit 0 plain vs exit 1 ASan) | `ERROR: AddressSanitizer: heap-use-after-free` (`SUMMARY: AddressSanitizer: heap-use-after-free .../experiments/memory_errors/use_after_free.c:31:14 in main`) |

## Clean controls
4/4 buggy cases caught under ASan, 24/24 clean executions succeeded across build variants, and 0/12 ASan false positives observed across `b1_malloc_text`, `b2_pointer_chase`, `b3_matmul`, and `b4_string_scan` (3 runs each; see `results/detect/summary.md`, `results/detect/false_positive/summary.csv`, and `docs/DETECTION.md`).

## Coverage and limitations
These results support detection and clean-control behavior on the tested benchmark programs and memory-error cases under the configured clang/ASan runs, but do not prove absence of bugs across all code paths, inputs, compiler/ASan flags, or production software.
