# When Does an NVIDIA GPU Pay Off for Stochastic Quantization?

This course project compares single-thread scalar C with CUDA for compressing dense FP32 vectors using norm-scaled stochastic quantization. Both implementations use the same fixed reduction order and random-number mapping, allowing their compressed records to be compared byte for byte.

On our RTX 5060 desktop, the CUDA path including host-device copies was faster than scalar C at both 4 and 8 bits at every measured size from 16,384 elements onward. At 4 bits, the crossover lay between 8,192 and 16,384 elements in both sweeps. The exact crossover depends on the machine and timing boundary; see [Results](#results).

- **Team:** Christian Joseph Bunyi, Enzo Rafael Chan, Immanuel Umali
- [Final report](final-report.pdf)
- [Final presentation](https://drive.google.com/file/d/1W4YgUk5ae65rbwvnMXMzW1oM3kEPnzmD/view?usp=drive_link) (Google Drive)

## Project overview

Stochastic quantization replaces FP32 values with compact, randomly rounded codes and reconstructs approximations using a shared scale. Each magnitude is scaled, then rounded to one of its two neighboring integers with a probability determined by its fractional part. In exact arithmetic, reconstruction equals the original value in expectation; finite-precision and empirical checks are separate questions.

The required course comparison is **single-thread scalar C versus CUDA SIMT**, at **4 and 8 bits**, on dense synthetic vectors of **nine sizes from 1,024 to 4,194,304 elements** (2^10 to 2^14, then 2^16, 2^18, 2^20, 2^22).

This repository holds the course implementation, its tests, benchmark tooling, and course reports. The code comes from [stochastic-quantization-backends](https://github.com/qu1r0ra/stochastic-quantization-backends); the publication paper is a separate project. The table below links the source comparison and the verification receipt.

| Final provenance | Evidence |
| --- | --- |
| Course candidate and upstream correspondence | Compared at candidate `a2a746f` against upstream `9ccbe03`: native, vendored, and project-configuration sources match except one comment. Four course files changed afterward and were not compared again; course-specific omissions are listed in the [verification receipt](docs/verification-receipt.md#source-correspondence-with-the-upstream-repository). Shared Python differences not yet reviewed line by line. |
| Requirement coverage | [Requirement-to-evidence checklist](docs/course-requirements.md) |
| Candidate verification | [Verification receipt](docs/verification-receipt.md): ten commands, all exit 0, with environment, skipped checks, and source correspondence |
| Co-author rerun (repeatability) | Chan completed both sweeps on a second machine. [Receipt](docs/independent-rerun-receipt.md) and [logs](docs/rerun-logs/2026-11-26-5c4e64f-chan/) |

## Input, process, and output

In the diagrams, red denotes threads, green denotes thread blocks, and blue denotes data.

**Input:** raw little-endian FP32 values, a bit width of 4 or 8, a 64-bit seed, and 32-bit tensor and invocation identifiers. Empty and all-zero vectors use scale zero. Nonfinite values and norms unrepresentable as finite FP32 are rejected. Arbitrary lengths include odd lengths and partial CUDA blocks.

1. **K1, scale:** Compute the L2 norm using max-rescaling and staged parallel reductions. CUDA spreads the work across threads while keeping the logical order of additions used by C. The resulting scale is shared by all elements.
<img width="2205" height="1479" alt="CSC612M  Simplified K1 Parallel drawio" src="https://github.com/user-attachments/assets/c6c4bba8-753e-45d2-a77f-93438eaf2474" />

2. **K2, stochastic rounding:** Each thread processes groups of up to four elements, scales their magnitudes, stochastically rounds them, and restores their signs to produce unsigned codes. Philox4x32-10 assigns random words by seed and logical identifiers, independently of launch geometry. The main output of this stage is the set of scaled codes with the same number of elements as the input vector.
<img width="1878" height="2127" alt="CSC612M  Simplified K2 Parallel drawio" src="https://github.com/user-attachments/assets/5618abaf-295b-4b42-9abc-d8e64e48c308" />

3. **K3, packing:** Each thread writes one payload byte per grid-stride iteration: one code at 8 bits or two at 4 bits. An unpaired final 4-bit code occupies the low nibble, with the high nibble set to zero. The host adds the 20-byte record header.
<img width="3267" height="2091" alt="CSC612M  Simplified K3 Parallel drawio" src="https://github.com/user-attachments/assets/43bac3b5-a3c4-4adb-a7d1-0632027b81ac" />

**Output:** a version-1 `MSQ1` record with a 20-byte header and `ceil(N*bits/8)` payload bytes. Decoding produces FP32 approximations. For nonempty input the byte compression ratio is `4*N / (20 + ceil(N*bits/8))`; tiny records can exceed input size. The [technical contract](docs/technical-contract.md) defines arithmetic, layout, and rejection rules.

### Design choices and record identity

- **Fixed reduction order.** Floating-point addition is not associative, so K1 uses one pairwise tree over 256-element blocks on both backends. The scale is then identical on CPU and CUDA, and the records can be compared byte for byte.
- **Counter-based random numbers.** Philox gives each group of four elements its random words from the seed and identifiers alone, so the rounding choices do not depend on thread scheduling or launch geometry.
- **Packing on the GPU.** K3 packs the codes before they leave the device. Copying unpacked codes back would lengthen the transfer that the host-origin path counts.
- **Scalar baseline.** The course asks for a sequential comparison, so the baseline is single-threaded, unvectorized C.

## Results

We ran two complete nine-size sweeps on an RTX 5060 desktop, using Windows 11, CUDA 13.5, and MSVC. Each sweep covered four paths, nine input sizes, and two bit widths: 72 cases, all of which passed their correctness checks. Each case used 24 independent processes, with 30 measured repetitions after warm-up. The plots below show the headline sweep; both sweeps are retained.

![Median compression time against input size for scalar C and three CUDA paths at 4 and 8 bits](results/2026-11-17-3feab89/derived/f1_time_vs_elements.png)

*Pooled median times; bands show the range of trial medians. Lines join measured sizes only.*

- **Small inputs:** At 1,024 elements, scalar C was faster than resident and host-origin CUDA at both widths. Graph replay was slower at 8 bits and inconclusive at 4 bits.
- **Host-origin crossover:** At 4 bits, the path including copies was slower at 8,192 and faster at 16,384 elements in both sweeps. At 8 bits, the second sweep gives the same bracket; the headline sweep's 8,192-element comparison was inconclusive, so it brackets the crossover between 4,096 and 16,384. No sizes between 8,192 and 16,384 were measured.
- **Largest input:** At 4,194,304 elements, scalar C took 66.5 ms at 4 bits and 67.05 ms at 8 bits. Host-origin CUDA took 3.285 and 3.593 ms, respectively: 20.2× and 18.7× faster in the headline sweep. Resident and resident-graph exclude transfers and therefore answer different timing questions.
- **Repeatability:** The desktop sweeps agreed on 53 of 54 CUDA verdicts; the remaining 8-bit host-origin case at 8,192 elements was inconclusive in the headline sweep and slower in the second. Chan's two laptop sweeps agreed on 71 of 72 verdicts; their resolved host-origin crossover was one measured size step later. See the [rerun receipt](docs/independent-rerun-receipt.md).

![Speedup over scalar C for the CUDA paths, with bootstrap intervals](results/2026-11-17-3feab89/derived/f2_speedup_vs_elements.png)

*Headline sweep; intervals are 95% bootstrap intervals over trial medians. Filled markers support direction and magnitude, hollow markers support direction only, and faded markers are inconclusive.*

Host-origin includes pageable input upload and packed payload and scale download. Resident starts and ends in device memory; resident-graph also excludes graph capture and instantiation. Allocation, input generation, file I/O, correctness checks, and host decoding are outside compression timing. These boundaries matter when comparing speedups.

Stage timings show that copies account for about half the host-origin time at 16,384 elements and most of it at larger sizes. Stage medians diagnose costs; their sum is not the measured end-to-end time. The [headline results](results/2026-11-17-3feab89/derived/report.md) and [second sweep](results/2026-11-17-fbeede0/derived/report.md) contain full timing and verdict tables, stage plots, and links to the retained data. The [benchmark protocol](docs/benchmark-protocol.md) defines timing, trial order, and evidence rules.

Two supplementary Linux A100 sweeps ([first](results/2026-11-17-9446386-hub-a100/derived/report.md), [second](results/2026-11-17-9446386-hub-a100-r2/)) passed all 72 correctness checks and agreed on all 72 verdicts. Their CPU, GPU, OS, and compiler differ from the desktop setup, so they demonstrate behavior on another platform rather than isolate a GPU comparison.

## Build, verify, and run

Use PowerShell from the repository root. Install Python 3.11 or newer, `uv`, `just`, Git, and Visual Studio's x64 C++ tools. CUDA execution needs a compatible NVIDIA GPU, driver, and toolkit. The build wrapper locates MSVC without a developer prompt. Record actual versions; the [reproduction guide](docs/reproduction.md) describes the historical environment.

```powershell
uv sync --group dev
just test-cpu
just verify

# CUDA machine only
$env:CUDA_ARCH = 'native'
just toolchain
just test-rng
just test-cuda
```

`test-cpu` builds the CPU CLI and the native tests, then runs the Python oracle and CLI suite. `test-cuda` builds a CUDA-enabled CLI and runs the CUDA acceptance tests. Both write the same `build\stoquant.exe`, so after a CPU build, rebuild CUDA before using `--backend cuda`.

Generate input, compress at both widths with both required backends, and decode:

```powershell
uv run python -c "import numpy as np; np.random.default_rng(2026).normal(size=1024).astype('<f4').tofile('input.f32')"
just build-cuda
foreach ($bits in 4, 8) {
    foreach ($backend in 'cpu', 'cuda') {
        .\build\stoquant.exe compress --input input.f32 --output "$backend-q$bits.msq" --bits $bits --seed 123 --tensor-id 7 --invocation-id 9 --backend $backend
        .\build\stoquant.exe decompress --input "$backend-q$bits.msq" --output "$backend-q$bits.f32"
    }
    Get-FileHash "cpu-q$bits.msq", "cuda-q$bits.msq" -Algorithm SHA256
}
```

Matching hashes show that C and CUDA produced the same record for this input. The decoded values are approximations of the input, so check them numerically. On a CPU-only machine, use `just build-cpu` and only `'cpu'` in the inner loop.

### Reproduce the benchmark

Graph replay repeats the captured invocation’s random stream. The [benchmark protocol](docs/benchmark-protocol.md) describes timing, trial order, and evidence eligibility.

The benchmark driver can be called directly, without the notification setup used by the `just bench-matrix` wrapper. Run the commands from a clean, committed tree. The pilot is not evidence; review it and the readiness checks before starting the course sweep.

```powershell
just build-cuda
just build-stream-probe
uv run python -m stoquant bench-matrix --pilot
# After reviewing the pilot and satisfying readiness:
uv run python -m stoquant bench-matrix --course
```

`--course` runs the nine-size grid at 4 and 8 bits on the four paths (72 cases) and cannot be combined with `--counts` or `--bits`. Keep dense inputs and default paths. Readiness checks cover memory, competing processes, clean Git state, and GPU clock-event reasons. Pilots and readiness overrides are non-evidence. Preserve manifests, build/source provenance, input hashes, correctness results, raw samples, and `summary.csv` unchanged.

Verification covers prescribed-scale/random-word cases, CPU/CUDA bytes and scales, FP64 reconstruction bounds, empirical means across seeds, Philox known-answer/mapping checks, malformed records, nonfinite/overflow rejection, saturation, zero, and tail/odd lengths at both widths. Source correspondence requires matching-input/seed comparison against the pinned upstream revision. Historical test counts do not verify a final candidate. The final candidate's results (463 CPU tests passed with 295 skipped by design, 311 CUDA tests passed, 6 of 6 record-identity cases, 8 of 8 unbiasedness cases at 4,096 seeds) are in the [verification receipt](docs/verification-receipt.md).

## Limitations and lessons

This measures synthetic-vector compression and reconstruction, without training accuracy, convergence, network transmission, or federated-learning benefit. Ideal-arithmetic unbiasedness differs from finite-precision and empirical checks. Scalar C speedups do not establish an advantage over every optimized CPU implementation. Resident timings exclude transfers; graph replay uses a different launch boundary. A rerun on another machine establishes only the behavior it exercised. The Linux A100 runs above are supplementary, and publication experiments are separate work.

### AHA moments

**Bunyi**

Admittedly, we began this project constraining our study's scope to make it feasible and practical for the group to finish on time while producing work that had a decent chance of getting published. Funnily, we ended up with a final output that I'm very proud of and would be happy to expand beyond the term to submit to PCSC 2027 and perhaps even aim higher.

This was possible due to the extensive planning we made at the start, the alignment meetings we conducted at different points, and the small improvements we proposed and incorporated along the way. In the process, we learned a lot about CUDA and gained intuition on how to optimize programs with lots of data and parallelizable operations.

As simple as our stochastic quantization algorithm was, we quickly realized that it wasn't as straightforward to implement and especially to optimize in CUDA, so there certainly was a learning curve for us. However, my greatest learning was that breaking down big things into smaller parts and decisions makes it easier to understand and approach something, and that's what we did with the stochastic quantization algorithm and the project as a whole. We had to decompose the algorithm into smaller, sequential parts and see how we could parallelize operations, making small decisions along the way. We also brainstormed with AI agents on how to use CUDA's API to optimize certain parts of our implementation, such as the idea of using the `float4` datatype in K1 to handle more values.

We also made other small decisions and improvements along the way like increasing the experiment sweep data sizes, polishing the statistical protocols, and running on other environments. Ultimately, maintaining this balance between feasibility and curiosity helped us get this far.

**Chan**

I reran the benchmark on my laptop because I wanted to see how well the desktop comparison would carry over to another machine with a similar GPU. What I took away was that a speedup tells you how two implementations compare. Even if CUDA takes exactly the same time on two machines, a faster CPU baseline on one of them can make its reported speedup smaller. So when I see the crossover shift, I’d first look at the actual times for both paths to see what changed. If I wanted to explain why it shifted, I’d follow up with a controlled test, like changing the host memory setup on the same machine and measuring what happens to the copy time.

**Umali**

My main learning from this project revolves around shifting how algorithms are written in the CUDA-paradigm of programming. Specifically, the use of parallel reduction to calculate the global maximum and global sum of squared, max-rescaled magnitudes. Initially, we had an initial K1 implementation where each thread in a thread block processes one element per iteration for the partial maximum kernel stage. Because of this, the reduction implementation is performed such that there is a larger initial number of partial aggregations. As such, we were able to make small optimizations to it, such as the use of the `float4` data type. Because of this, our optimized K1 was able to be more efficient during its initial pass through the input vector, which yielded a theoretically smaller number of partial aggregations to process.  Additionally, we were also able to improve on it by performing the parallel reduction in stages: (1) parallel reduction for warp-level maximum, (2) sequential reduction for block-level maximum because of the smaller number of elements to handle, and (3) parallel reduction for global maximum. This dynamic of further optimizing an algorithm by designing the already optimized algorithm to be applicable in a multi-threaded and multi-core paradigm is my main takeaway, which I could potentially consider in future projects.

## Execution screenshots

All six captures come from the RTX 5060 machine at revision `9f6a687`. Its source matches the measured revision `3feab89` apart from `.gitattributes`; the other changes since then are documentation and result snapshots. The input is a 1,024-element float32 vector (numpy seed 2026) with `--seed 123 --tensor-id 7 --invocation-id 9`.

![Toolchain check](docs/screenshots/01-toolchain.png)

*`just toolchain`: CUDA 13.5 compiler, MSVC 19.52, and the RTX 5060 (compute capability 12.0, driver 610.88).*

![Compression with the C and CUDA backends at both widths](docs/screenshots/02-compress-both-widths-c-and-cuda.png)

*`stoquant compress --bits {4,8} --backend {cpu,cuda}`: the records are 532 bytes at 4 bits and 1,044 bytes at 8 bits. Each width has the same SHA-256 hash from both backends.*

![Decoding and parity](docs/screenshots/03-decode-and-parity.png)

*`stoquant decompress` on the four records: the decoded files are identical across backends. The maximum absolute error is 4.649857 at 4 bits (one quantization step is 4.7071) and 0.25110057 at 8 bits (one step is 0.2594).*

![CPU test suite](docs/screenshots/04-test-cpu.png)

*`just test-cpu`: 463 passed and 295 skipped (the skipped cases need CUDA).*

![CUDA test suite](docs/screenshots/05-test-cuda.png)

*`just test-cuda`: 311 passed.*

![Reduced benchmark run](docs/screenshots/06-benchmark-run.png)

*`stoquant bench-matrix` with `--counts 1024 16384 --bits 4 8 --trials 4 --reps 10 --warmup 3`: all 16 cases pass the correctness gate. This reduced run shows the harness and the summary table only. The reported results come from the two full sweeps above.*

The team’s AI-use declaration is in the [final course report](final-report.pdf) under “AI-Use Declaration.”

---

## Checkpoint 2

- [Milestone report](checkpoint2-milestone-report.pdf): the Week 10 progress report against the proposal, with the remaining work.
- [Update video](https://drive.google.com/file/d/1zJISAswdwxyUksUcP5S6J4XF97GNEwYM/view?usp=sharing) (Google Drive): the Week 10 mid-project update.
- [Checkpoint verification and benchmark summary](CHECKPOINT-WORKING-EVIDENCE.md): test results, the correctness gate, and the timing table.
- [Benchmark snapshot](results/2026-10-29-b2f6b09/): raw records and `summary.csv` for revision `b2f6b09`, produced by `uv run python -m stoquant bench-matrix --counts 1024 262144 4194304 --bits 4 8`.

This snapshot covers three sizes at an older revision and supplies no final results. Its report lists the work left for the final: the fourth size, more decoder and edge-case checks, instructions, a demonstration, and a rerun by a co-author.

---

## Proposal

- [Proposal paper](proposal-paper.pdf): "When Does the GPU Pay Off? Stage-Level Costs of Stochastic Quantization in CUDA".
- [Proposal video](https://drive.google.com/file/d/1e7_Q2y0UL9UQ151qstnudfMYJEyBrvp0/view) (Google Drive).
