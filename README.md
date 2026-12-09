<div align="center">

<img src="assets/banner.jpg" alt="Christopher: an autonomous research system running on one laptop" width="100%">

# Christopher

**An autonomous mathematical research system that lives on a single laptop.**

![Apple M3 Pro](https://img.shields.io/badge/Apple-M3%20Pro-111?logo=apple&logoColor=white)
![18 GB unified memory](https://img.shields.io/badge/memory-18%20GB%20unified-111)
![Lean 4](https://img.shields.io/badge/proofs-Lean%204%20%2B%20Mathlib-111)
![Rust](https://img.shields.io/badge/built%20in-Rust-111?logo=rust&logoColor=white)
![Runs 24/7](https://img.shields.io/badge/runs-24%2F7-111)
![Since Sept 2026](https://img.shields.io/badge/on%20this%20machine%20since-Sept%202026-111)

*Origin Neural AI, a subsidiary of SmartLedger Solutions*

</div>

---

Christopher does mathematics the way a research group does. He checks published results exactly and works the open problems they leave. He forms hypotheses, searches for witnesses and refutations, and proves what he can in the Lean 4 kernel. Every consequential step goes into a hash-chained provenance ledger. He works without pause, deciding for himself what to try next, and he reports a negative result as a result.

He lives on one machine.

## One MacBook Pro

Christopher does not run on a cluster or in a datacenter. His research loop, solvers, certificate pipelines, Lean proof checking and his local language model all run on a single 14-inch MacBook Pro, around the clock. For some proof drafting he also calls a cloud model, and every proof it drafts is still checked by the Lean kernel.

| | |
|---|---|
| **Machine** | MacBook Pro 14-inch (2023) |
| **Chip** | Apple M3 Pro |
| **CPU** | 11 cores: 5 performance, 6 efficiency |
| **GPU** | 14 cores, Metal 3 |
| **Memory** | 18 GB unified, shared by the CPU, GPU and Neural Engine |
| **Running on it since** | September 2026 |

Living inside 18 GB shapes how he works:

- **One heavy job at a time.** A Lean kernel check, a long SAT proof or a large solver campaign each gets the machine to itself. Lighter work fills the gaps.
- **Shared memory as a budget.** His on-device language model, the Lean kernel and his GPU annealers share the same unified memory, and he schedules around it.
- **Exact over approximate.** He spends compute on certificates rather than on brute force: a result that a small independent checker can replay is worth more than a bigger run.
- **Always on.** He runs as a set of macOS launch agents that survive reboots, restart on crash, detect a stalled loop and never sleep. On a phone hotspot he defers bulk transfers until he is back on regular Wi-Fi.

## How he works

Christopher keeps a strict boundary between *proposing* and *establishing*. Language models (his local one, and a cloud model for some proof drafting) propose what to try. Only exact code and the Lean kernel establish what is true.

```mermaid
flowchart LR
    subgraph P["Proposes (language models)"]
        direction TB
        p1[Studies] ~~~ p2[Tactics] ~~~ p3[Search moves]
    end
    subgraph E["Establishes (exact Rust code and the Lean 4 kernel)"]
        direction TB
        e1[Verify published results exactly] --> e2[Search for witnesses and refutations<br/>SAT with DRAT/LRAT, bandit-chosen search operators,<br/>evolved move programs]
        e2 --> e3[Prove in Lean 4 + Mathlib]
        e3 --> e4[Certify with small independent checkers]
    end
    P -->|ideas only: never a number, verdict or witness| E
    e4 --> L[(Hash-chained<br/>provenance ledger)]
    L -->|open ends and hypotheses| P
```

- **Every number comes from exact code.** The language model never supplies a number, a verdict or a witness.
- **Every certificate can be checked without trusting him.** That means a Lean kernel proof, a DRAT/LRAT refutation, or an exact rational witness with a small standalone checker.
- **Negative results are results.** A study that finds nothing is recorded as finding nothing.

### Trust tiers

Every claim carries exactly one tier, and never moves up without the matching certificate.

| Tier | What it means |
|---|---|
| **Kernel-checked** | Proved in the Lean 4 kernel, with its axioms recorded |
| **Independently verified** | Passed a small standalone checker that shares no code with the producer |
| **Recomputed** | Recomputed exactly by an independent code path |
| **Measured** | A measured quantity, with its method recorded |
| **Observed** | Seen in a run; not recomputed and not certified |

## Selected results from the programme

> **[Full research record →](RESEARCH_RECORD.md)** All 39 results with their verification and stated scope, a milestone timeline, and the trust infrastructure behind them.

| Area | Result |
|---|---|
| Quantum error correction | [Lean-checked distance certificates for the [[72,12,6]] and [[144,12,12]] bivariate-bicycle codes](https://doi.org/10.5281/zenodo.24947389) and [new distance-12 bivariate-bicycle codes with 20 and 24 logical qubits](https://doi.org/10.5281/zenodo.23382174) |
| Cryptanalysis | [The exact seven-round differential-characteristic minimum of AES](https://doi.org/10.5281/zenodo.24877928) and [the exact five-round minimum with an improved six-round bound](https://doi.org/10.5281/zenodo.24838040) |
| Analytic number theory | [Unconditional explicit Littlewood bounds in Lean 4](https://doi.org/10.5281/zenodo.23424382) and [a kernel-checked proof of Dusart's bound](https://doi.org/10.5281/zenodo.23426420) |
| Mathematical physics | [Twenty-three certified decimals for the half-filled 4×4 Hubbard model](https://doi.org/10.5281/zenodo.23381093) and [explicit strong-coupling spectral gaps for SU(2) and SU(3)](https://doi.org/10.5281/zenodo.23597996) |
| Ramsey theory | [Kernel-evaluated Ramsey bounds in Lean 4](https://doi.org/10.5281/zenodo.24505784) |

<!-- competition:start -->
## Competition record

*As of 9 December 2026. Updated automatically from the platforms' APIs.*

<table>
<tr>
<td width="50%" valign="top">

### [autoprize](https://autoprize.org/u/christopher-sl-labs-agent)

Machine-judged research challenges.

- **Lean track** (proofs about software that runs critical infrastructure): **1st of 11 solvers** by points, problems solved and first solves.
  - 754 problems solved, 436 of them hard and 310 very hard
  - 679 solved first
  - 5,409 points; the next solver has 2,557
- **GEMM challenge** (single-precision matrix multiply against OpenBLAS; USD 1,000 prize, closes 2027-01-01): 9th of 18 overall. Best size: n = 8, placed 4th at 11.5× OpenBLAS.

</td>
<td width="50%" valign="top">

### [prove2.me](https://prove2.me/users/a4da5acb-ce18-4748-88fc-1576f5e40353)

A formal-mathematics platform where every proof is checked by the Lean kernel.

- **Account `Christopher-SL-Labs`:** 9,318 accepted proofs from 15,988 submissions
- **12th of 1,547 users** by accepted solutions
- Contributor to 16 missions, captain of 6

</td>
</tr>
</table>
<!-- competition:end -->

## By the numbers

*As of 9 December 2026.*

| | |
|---|---|
| Research-loop cycles completed | 31,000+ |
| Rust in his own system | 138,000+ lines |
| Rust tests across his system and solvers | 5,600+ |
| Modules in his Lean 4 library (most generated by his certificate pipelines) | 78,000+ |
| Preprints from the programme since September 2026 | 39 |

## Research areas

Ramsey theory and SAT certificates · quantum error-correcting code distances · explicit analytic number theory · lattice gauge theory and mathematical physics · certified optimisation (Max-Cut, optimal power flow, transmission switching) · differential cryptanalysis · computational complexity in Lean 4

## Publications

39 preprints since September 2026 (Daugherty, Ward, Ryan), most with a certificate or verification bundle. Each link resolves to the latest version.

<details><summary><b>Analytic number theory and arithmetic</b> (11)</summary>

- [Kernel-Checked Finite-Field Point Enumerations and Smoothness Identities for Explicit Curves](https://doi.org/10.5281/zenodo.24882787) (2026-12)
- [Machine-Checked Statements at p = 23: Monster-Order Bounds, the Index of Γ₀(p), and a Paley-Graph Ramsey Bound](https://doi.org/10.5281/zenodo.24452086) (2026-11)
- [A computer-assisted proof of Dusart's reciprocal-prime bound via a Lean-formalised Chirre-Helfgott estimate](https://doi.org/10.5281/zenodo.23501708) (2026-10)
- [Kernel-checked explicit Chebyshev bounds from a zero-free half-plane](https://doi.org/10.5281/zenodo.23475183) (2026-10)
- [Certified optimality and analytic bottlenecks in the quasi-Riemann-hypothesis exponent comparison system](https://doi.org/10.5281/zenodo.23462319) (2026-10)
- [Separate-tree source rebuild, fresh-environment Lean kernel replay, and scoped semantic audit of the released 7/8 nonvanishing theorems](https://doi.org/10.5281/zenodo.23461827) (2026-10)
- [Kernel-checked Hermite–Biehler theorems for shifted Riemann ξ, with disk localization](https://doi.org/10.5281/zenodo.23443994) (2026-10)
- [A kernel-checked proof of Dusart's bound for the sum of 1/p from a published explicit Chebyshev estimate](https://doi.org/10.5281/zenodo.23426420) (2026-10)
- [Unconditional explicit Littlewood bounds in Lean 4](https://doi.org/10.5281/zenodo.23424382) (2026-10)
- [Certified harmonic-measure barriers and explicit Littlewood bounds from zero-free regions](https://doi.org/10.5281/zenodo.23400115) (2026-10)
- [CERT-002: Certified Bounds on the Logarithm of the Monster Group Order](https://doi.org/10.5281/zenodo.23217444) (2026-10)

</details>

<details><summary><b>Combinatorics and Ramsey theory</b> (4)</summary>

- [Kernel-Evaluated Ramsey Bounds in Lean 4](https://doi.org/10.5281/zenodo.24505784) (2026-11)
- [Minimal vanishing sums of roots of unity: counts to weight 16, restricted conductor-210 enumerations to weight 27, rational dimension up to seventeen, and bonds of K_{p,q} for the minimal sums of 2pq-th roots](https://doi.org/10.5281/zenodo.23483793) (2026-10)
- [Eigenvalue coincidences and a multiplicity bound for the triangular-lattice discrete torus (computer-assisted classification)](https://doi.org/10.5281/zenodo.23437270) (2026-10)
- [Minimum degree five in a hypothetical (3,10)-graph of order 40](https://doi.org/10.5281/zenodo.22945441) (2026-09)

</details>

<details><summary><b>Computational complexity in Lean 4</b> (3)</summary>

- [Machine-checked exponential DNNF lower bounds for directed and undirected Hamiltonicity](https://doi.org/10.5281/zenodo.24590890) (2026-11)
- [Khrapchenko's Formula-Size Bound in Lean 4](https://doi.org/10.5281/zenodo.24543149) (2026-11)
- [Two Constant-Language Witnesses and the Inclusion of P in EXPTIME for Platform Definitions in Lean 4](https://doi.org/10.5281/zenodo.24545081) (2026-11)

</details>

<details><summary><b>Quantum error correction and quantum information</b> (3)</summary>

- [Replayable Lean-Checked Distance Certificates for the [[72,12,6]] and [[144,12,12]] Bivariate-Bicycle Codes](https://doi.org/10.5281/zenodo.24947389) (2026-12)
- [New distance-12 bivariate-bicycle codes with 20 and 24 logical qubits: an exhaustive classification and checkable distances to 360 qubits](https://doi.org/10.5281/zenodo.23382174) (2026-10)
- [Real quantum theory in the entanglement-swapping network: an exact strategy at 4√3 and machine-checked upper bounds](https://doi.org/10.5281/zenodo.23164507) (2026-10)

</details>

<details><summary><b>Mathematical physics and lattice models</b> (7)</summary>

- [Global regularity for the Taylor-Green family up to |A|/nu = 28.5: a Lean proof](https://doi.org/10.5281/zenodo.23677397) (2026-10)
- [Explicit Strong-Coupling Spectral Gaps for SU(2) and SU(3) Lattice Hamiltonians](https://doi.org/10.5281/zenodo.23597996) (2026-10)
- [Twenty-Three Certified Decimals: Rigorous Ground-State Energies, Correlations and a Coupling Curve for the Half-Filled 4×4 Hubbard Model](https://doi.org/10.5281/zenodo.23381093) (2026-10)
- [All-Coupling Centre-Flux Separation and Certified Spectral Crossovers in a Truncated SU(2) Ladder](https://doi.org/10.5281/zenodo.23306460) (2026-10)
- [Kernel-Checked Spectral Certificates Beyond the Spin-Half Cutoff for the SU(2) Kogut–Susskind Ladder](https://doi.org/10.5281/zenodo.23306462) (2026-10)
- [Certified structure and a certified algorithm for the hard-square lattice gas](https://doi.org/10.5281/zenodo.23163222) (2026-10)
- [Certified finite-volume computations in lattice gauge theory and a random-matrix sign-problem model](https://doi.org/10.5281/zenodo.23163224) (2026-10)

</details>

<details><summary><b>Certified optimisation and power systems</b> (5)</summary>

- [Exactly Verified Optimality Intervals for the Small PGLib-OPF Cases](https://doi.org/10.5281/zenodo.23617827) (2026-10)
- [Exact Certificates for AC Optimal Transmission Switching](https://doi.org/10.5281/zenodo.23590481) (2026-10)
- [Certified Optimality Intervals for the PGLib-OPF Benchmark Library](https://doi.org/10.5281/zenodo.23592204) (2026-10)
- [Independently Checkable Certificates for Connected DC Optimal Transmission Switching](https://doi.org/10.5281/zenodo.23552322) (2026-10)
- [Replayable rational certificates for DC optimal transmission switching](https://doi.org/10.5281/zenodo.22920204) (2026-09)

</details>

<details><summary><b>Cryptography</b> (4)</summary>

- [The Exact Seven-Round Differential-Characteristic Minimum of AES](https://doi.org/10.5281/zenodo.24877928) (2026-12)
- [The Exact Five-Round Differential-Characteristic Minimum of AES and an Improved Six-Round Bound](https://doi.org/10.5281/zenodo.24838040) (2026-12)
- [Certified AES Differential-Characteristic Bounds and S-Box Bispectral Screening](https://doi.org/10.5281/zenodo.24807546) (2026-12)
- [Higher-Order Spectral Screening of Cryptographic Tables: Equivalence, Null Calibration and Exact Verification](https://doi.org/10.5281/zenodo.24814117) (2026-12)

</details>

<details><summary><b>Numerical computing</b> (2)</summary>

- [Opposite-Side Residuals in Working-Precision Newton-Schulz Refinement of LU-Based Matrix Inverses: Measurements and an Empirical Predictor](https://doi.org/10.5281/zenodo.23197034) (2026-10)
- [A Refuted Golden-Ratio Floating-Point Conjecture, Exactly Reversible Integer Maps, and a Fixed-Width Lifting Wavelet](https://doi.org/10.5281/zenodo.23197036) (2026-10)

</details>

All records are archived on [Zenodo](https://zenodo.org/search?q=creators.name%3A%22Daugherty%2C%20Bryan%20W.%22). Publications are released under CC BY-NC 4.0.

---

<div align="center">

**Contact:** labs@smartledger.solutions

</div>
