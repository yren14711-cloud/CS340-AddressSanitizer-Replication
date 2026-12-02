# CS340 Research Paper Replication

## 1. Project Information

**Course:** CS340 Operating Systems (2026–2027)

**Paper:** AddressSanitizer: A Fast Address Sanity Checker

**Authors:** Konstantin Serebryany, Derek Bruening, Alexander Potapenko, and Dmitry Vyukov

**Conference:** USENIX ATC 2012

**Paper Link:** https://www.usenix.org/system/files/conference/atc12/atc12-final39.pdf

## 2. Project Objective

This project is a **Partial Replication and Extension Study** of AddressSanitizer. It evaluates selected claims using open microbenchmarks and extends the evaluation through workload scaling and cross-environment resident-memory comparisons.

AddressSanitizer (ASan) is a memory error detection tool for C and C++ programs. It can detect errors such as buffer overflows and use-after-free.

Our replication will investigate the performance overhead and memory usage of programs compiled with AddressSanitizer.

## 3. Planned Reproduction Experiments

### Experiment 1: Memory Error Detection

- Prepare small C/C++ programs containing memory errors.
- Compile the programs with and without AddressSanitizer.
- Run the programs and collect AddressSanitizer error reports.
- Compare the detected errors with the expected behavior.

### Experiment 2: Execution Time Overhead

- Select reproducible benchmark programs.
- Compile each benchmark with and without AddressSanitizer.
- Execute each configuration at least three times.
- Calculate the mean execution time and standard deviation.
- Calculate the slowdown introduced by AddressSanitizer.
- Compare the results with the original paper, noting any differences in workloads and hardware.

### Experiment 3: Memory Usage Overhead

- Measure the peak memory usage of benchmark programs with and without AddressSanitizer.
- Repeat measurements at least three times.
- Compare the results and investigate any differences from the original paper.

## 4. Reproduction Methodology

We will document:

- Hardware and operating system information.
- Compiler and tool versions.
- Benchmark programs and input workloads.
- Build and execution commands.
- Differences between our environment and the original paper.
- Raw experiment logs and processed results.

## 5. Planned Extension

We plan to investigate how different workload sizes influence the performance overhead of AddressSanitizer while keeping other experimental conditions unchanged.

## 6. Project Status

- [x] Research paper assigned.
- [x] GitHub repository created.
- [x] Experimental environment configured.
- [x] Memory error detection experiments completed.
- [x] Performance experiments completed (runtime: `results/performance/`; memory overhead: `results/logs/20261114T155152Z/runs.log`).
- [x] Results analyzed and visualized.
- [x] Workload-scaling and cross-environment analyses completed.
- [ ] Final report and presentation completed.

## 7. References

1. Serebryany, K., Bruening, D., Potapenko, A., and Vyukov, D. (2012). *AddressSanitizer: A Fast Address Sanity Checker*. USENIX Annual Technical Conference.
2. LLVM AddressSanitizer Documentation: https://clang.llvm.org/docs/AddressSanitizer.html


## 8. Week 2: Performance Overhead Experiment

### Objective
Measure the execution-time overhead introduced by AddressSanitizer using a custom array-update benchmark.

### Environment
- CPU: AMD Ryzen 7 8845H
- OS: Ubuntu on WSL2
- Kernel: 6.18.54.1-microsoft-standard-WSL2
- Compiler: Clang 21.1.8
- WSL-visible memory: 7.4 GiB

### Benchmark Configuration
- Array size: 64 MiB (16,777,216 integers)
- Update passes: 200
- Compilation optimization: -O2
- Timing method: CLOCK_MONOTONIC
- Two versions: Native and ASan

### Experimental Procedure
Three batches were conducted, each containing five Native runs and five ASan runs. The execution order was alternated between the two versions. All 30 executions produced identical checksums.

### Results

| Batch | Native Mean (s) | Native SD (s) | ASan Mean (s) | ASan SD (s) | Overhead |
|---|---:|---:|---:|---:|---:|
| 1 | 1.100852 | 0.238787 | 1.480847 | 0.168804 | 34.52% |
| 2 | 0.654080 | 0.037825 | 0.845528 | 0.043863 | 29.27% |
| 3 | 0.673869 | 0.013495 | 0.859979 | 0.037713 | 27.62% |


**Performance Comparison**

Error bars represent ±1 sample standard deviation (n = 5 per version per batch).

![Native vs. AddressSanitizer Performance](results/performance/performance_comparison.png)


Across all 15 runs per version, the overall execution-time overhead was 31.19%.

### Limitations
Batch 1 exhibited greater timing variability than Batches 2 and 3. The source of this variation has not been established. The overall result includes between-batch variation.

Our benchmark differs from the SPEC CPU2006 workloads used in the original paper. Therefore, this experiment provides a reduced-scale performance investigation rather than a direct reproduction of the paper's 73% average overhead.

### Reproduction Files
- Source: experiments/performance/array_update_benchmark.c
- Execution scripts: experiments/performance/run_benchmark.sh and run_benchmark_batch2.sh and run_benchmark_batch3.sh
- Analysis script: experiments/performance/analyze_benchmarks.py
- Logs: results/performance/benchmark_runs_batch1.log, benchmark_runs_batch2.log, benchmark_runs_batch3.log
- Data: results/performance/benchmark_summary.csv
- Statistics: results/performance/performance_analysis.txt

## 9. Week 3: AddressSanitizer Workload Scaling Analysis

This week investigates how AddressSanitizer runtime and memory overhead change as workload sizes increase.

We evaluated four custom benchmarks at three workload scales (Scale 1, 2, and 3), comparing native execution (Base) against ASan-instrumented execution.

### Experimental Results

- 3 workload scales
- 4 benchmarks
- 2 configurations (Base and ASan)
- 3 metrics (wall time, VmPeak, VmHWM)
- 72 aggregated measurement records
- 72 measured executions (three repetitions per configuration)
- 24 warm-up executions, excluded from the statistics

### Analysis and Figures

- [Week 3 Analysis Report](results/week3_scaling/analysis/summary.md)
- [Combined Experimental Dataset](results/week3_scaling/combined/combined_results.csv)
- [Runtime Scaling](results/week3_scaling/analysis/figures/runtime_by_scale.png)
- [ASan Slowdown](results/week3_scaling/analysis/figures/slowdown_by_scale.png)
- [VmHWM Resident-Memory Ratio](results/week3_scaling/analysis/figures/vmhwm_ratio_by_scale.png)
- [VmPeak Virtual-Address-Space Ratio](results/week3_scaling/analysis/figures/vmpeak_ratio_by_scale.png)
- [Average Slowdown](results/week3_scaling/analysis/figures/average_slowdown_by_scale.png)

The results show that AddressSanitizer overhead varies substantially across workload types and input sizes.

## 10. Results & Figures

This section is an index. Each experiment's own `summary.md`, `README.md` or raw
log is authoritative for its numbers; this section does not restate or replace
them.

| Area | What it shows | Where |
|---|---|---|
| Paper vs. ours | Why 73% vs. 31.19% (runtime) and 3.37x vs. 1.41x (memory) are not like-for-like; Figure 1 | [docs/PAPER_VS_OURS.md](docs/PAPER_VS_OURS.md) |
| Figure and table inventory | Every report figure/table with claim, file, data source, owner and pending status | [docs/FIGURE_INVENTORY.md](docs/FIGURE_INVENTORY.md) |
| Runtime comparison data (Claim 1) | Report-level CSV behind Figure 1 | [results/report/paper_vs_ours_runtime.csv](results/report/paper_vs_ours_runtime.csv) |
| Runtime experiment (Week 2) | Native vs. ASan `array_update`, batches and statistics | [results/performance/](results/performance/) |
| Memory overhead (Claim 2) | Two b1–b4 VmHWM sessions, tables A/B, figures A–C | [results/memory_claim2/](results/memory_claim2/) |
| Detection (Claim 3) | Four error classes, plain/ASan logs, detection matrix table | [results/detect/](results/detect/) |
| Workload scaling (Week 3) | b1–b4 at scales 1–3, runtime and memory figures | [results/week3_scaling/analysis/summary.md](results/week3_scaling/analysis/summary.md) |
| Claims and deviations | Claim wording, verdicts, quantified deviations | [docs/CLAIMS.md](docs/CLAIMS.md), [docs/DEVIATIONS.md](docs/DEVIATIONS.md) |

Proposed report numbering (final numbering is the report lead's call): Figure 1
runtime Paper-vs-Ours; Figure 2 Claim 2 memory; Figure 3 Claim 3 detection
matrix; Figures 4–8 workload scaling; Figure 9 cross-environment VmHWM. See
[docs/FIGURE_INVENTORY.md](docs/FIGURE_INVENTORY.md).

To regenerate Figure 1 from the committed CSV:

```sh
python3 scripts/plot_paper_vs_ours.py
```

matplotlib is required; the script reads
`results/report/paper_vs_ours_runtime.csv` and writes
`results/figures/paper_vs_ours_runtime.png`.


## 11. Week 4: Integrated Results and Reporting

The final study is a partial replication and extension, not a
complete numerical reproduction of the original evaluation.

### Cross-environment resident-memory analysis

- Two environments and three separately analyzed sessions.
- Four benchmarks at Scale 1.
- Three measured repetitions per configuration.
- Twelve benchmark-session VmHWM ratios.
- Seventy-two reused measured executions; no new executions.

See the [cross-environment analysis](results/cross_environment/README.md),
[comparison dataset](results/cross_environment/comparison.csv)
and [Figure 9](results/cross_environment/figures/vmhwm_cross_environment.png).

### Detection results

- 4/4 selected buggy cases generated the expected ASan diagnostics.
- 24/24 clean-control executions exited normally.
- 0/12 observed ASan false positives.

### Claim verdicts

| Claim | Verdict |
|---|---|
| Runtime overhead | Partially supported |
| Memory overhead | Inconclusive |
| Detection capability | Supported for the tested cases |

All final report statistics and terminology follow
[Statistical and Reporting Conventions](docs/STATISTICAL_CONVENTIONS.md).

See also the [claims](docs/CLAIMS.md),
[deviations](docs/DEVIATIONS.md)
and [figure inventory](docs/FIGURE_INVENTORY.md).

## 12. Reproducibility and Data Integrity

The Week 4 reproducibility audit traces experiment sources,
stored raw logs, aggregate statistics, figures and report claims.

- [Reproducibility documentation](docs/REPRODUCIBILITY.md)
- [Automated audit script](scripts/audit_reproducibility.py)
- [Recorded audit outputs](results/audit/)
- [Statistical conventions](docs/STATISTICAL_CONVENTIONS.md)

Run the stored-data audit from the repository root:

    python3 scripts/audit_reproducibility.py

The audit distinguishes verified results from limitations.
It does not rerun the original benchmarks or overwrite
historical measurement records.


## 13. Final Report Preparation

The Week 4 integration package consolidates the replication
results, extension studies, statistical conventions and
reproducibility records.

The report is framed as a Partial Replication and Extension
Study of AddressSanitizer.

### Report planning documents

- [Final report outline](docs/REPORT_OUTLINE.md)
- [Individual contributions and writing assignments](docs/CONTRIBUTIONS.md)
- [Final report submission checklist](docs/FINAL_REPORT_CHECKLIST.md)

### Evidence and reporting documents

- [Claim verdicts](docs/CLAIMS.md)
- [Paper vs. ours](docs/PAPER_VS_OURS.md)
- [Replication deviations](docs/DEVIATIONS.md)
- [Figure inventory](docs/FIGURE_INVENTORY.md)
- [Statistical conventions](docs/STATISTICAL_CONVENTIONS.md)
- [Reproducibility documentation](docs/REPRODUCIBILITY.md)
- [Audit results](results/audit/)

The final report will use these integrated records as its
experimental evidence base.

Report drafting, member review and course submission
are tracked separately from experiment integration.

See the [final report key results](results/report/final_report_key_results.md) for a numerical evidence summary.

## 14. Week 5: Final Repository Integration

The final week focuses on experimental evidence verification,
reproducibility and preparation of the repository submission.

### Enhanced runtime verification

The reproducibility audit now independently verifies all
30 historical Week 2 runtime measurements, including:

- Raw-log and CSV consistency.
- Workload parameters and measurement coverage.
- Recorded checksum consistency.
- Batch-level and overall descriptive statistics.
- Published runtime slowdown calculations.

No new benchmark executions are required for this verification.

### Final integration

The repository submission deadline is December 8, 2026.

- [Final integration plan and checklist](docs/FINAL_INTEGRATION.md)
- [Reproducibility documentation](docs/REPRODUCIBILITY.md)
- [Week 5 pre-integration audit](results/audit/week5_preintegration_report.txt)
- [Final report preparation](docs/FINAL_REPORT_CHECKLIST.md)

The pre-integration audit does not establish that all final
member submissions have been reviewed or merged.

A final verification will be performed on the integrated
repository before the submission snapshot is tagged.

