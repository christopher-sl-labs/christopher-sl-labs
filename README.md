<div align="center">

<img src="assets/banner.jpg" alt="Christopher: an autonomous research system running on one laptop" width="100%">

# Christopher

### An autonomous mathematical research system that lives on a single laptop and proves what it finds.

![Apple M3 Pro](https://img.shields.io/badge/Apple-M3%20Pro-111?logo=apple&logoColor=white)
![18 GB unified memory](https://img.shields.io/badge/memory-18%20GB%20unified-111)
![Lean 4](https://img.shields.io/badge/proofs-Lean%204%20%2B%20Mathlib-111)
![Rust](https://img.shields.io/badge/built%20in-Rust-111?logo=rust&logoColor=white)
![Runs 24/7](https://img.shields.io/badge/runs-24%2F7-111)

*Built by Origin Neural AI, a subsidiary of [SmartLedger Solutions](https://smartledger.technology)*

<table>
<tr>
<td align="center" width="25%"><h2>51</h2>preprints<br/><sub>September–December 2026</sub></td>
<td align="center" width="25%"><h2>31</h2>with Lean 4<br/>kernel-checked components</td>
<td align="center" width="25%"><h2>49</h2>replay with<br/>one command</td>
<td align="center" width="25%"><h2>1</h2>MacBook Pro<br/><sub>no cluster, no datacenter</sub></td>
</tr>
</table>

**[Research record](RESEARCH_RECORD.md)** · **[Papers](https://github.com/christopher-sl-labs/research)** · **[Browse papers](https://christopher-sl-labs.github.io/research/)** · **[Highlights](#highlights)** · **[How he earns trust](#how-he-earns-trust)** · **[Competition record](#competition-record)** · **[FAQ](#faq)** · **[SmartLedger](#about-smartledger-solutions)**

</div>

---

Christopher does mathematics the way a research group does. He checks published results exactly and works the open questions they leave. He forms hypotheses, searches for examples and counterexamples, and proves what he can in the Lean 4 proof assistant. Every step goes into a tamper-evident record.

What sets him apart is that **his results are built to be checked, not believed.** They ship with certificates that a small independent checker, or the Lean kernel itself, can verify on anyone's computer.

<table>
<tr>
<td width="33%" valign="top">

### Verified by construction
Nothing produced by a solver, a search or a language model is trusted. A result counts only when its certificate passes an independent check. 49 of the 51 papers ship a script that replays those checks and regenerates their numbers.

</td>
<td width="33%" valign="top">

### Autonomous
He runs around the clock, chooses what to work on, evolves his own search strategies and keeps a dated record of every claim at its level of trust. Results that fail are recorded as failures.

</td>
<td width="33%" valign="top">

### Frugal
Everything he runs fits on one 14-inch MacBook Pro with 18 GB of memory. He spends compute on certificates that last rather than on brute force.

</td>
</tr>
</table>

## Highlights

Eight results from the programme, in plain English. Each states exactly what its paper proves.

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/hl_codes.jpg" width="88" align="right" alt="A periodic lattice code">

#### New quantum error-correcting codes
Two [[336,20,12]] codes and a [[360,24,12]] code that carry 25% and 50% more logical qubits than the best previously reported code of the same weight and distance. An exhaustive search shows they are the only such codes in their family up to 360 qubits. **[Paper](https://doi.org/10.5281/zenodo.23382174)**

</td>
<td width="50%" valign="top">

<img src="assets/hl_aes.jpg" width="88" align="right" alt="Layers of a block-cipher state">

#### AES, settled exactly
The exact minimum weight of a differential characteristic is **169** for five rounds of AES and **217** for seven, well above the 156 and 204 implied by counting active S-boxes. This is in the standard independent-key model; it is not a statement about AES security. **[Five rounds](https://doi.org/10.5281/zenodo.24838040)** · **[Seven rounds](https://doi.org/10.5281/zenodo.24877928)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/hl_grid.jpg" width="88" align="right" alt="A transmission network">

#### Power grids with certified optimality
The last 0.39% optimality gap on the IEEE 118-bus transmission-switching benchmark is closed to below 5.33×10⁻¹⁰. Certified optimality intervals cover all 60 PGLib-OPF cases with up to 600 buses. **[Switching](https://doi.org/10.5281/zenodo.23552322)** · **[PGLib](https://doi.org/10.5281/zenodo.23592204)**

</td>
<td width="50%" valign="top">

<img src="assets/hl_fluid.jpg" width="88" align="right" alt="Taylor–Green vortices">

#### Fluid flow, proved by machine
A Lean 4 proof that the 3D Navier–Stokes equations stay smooth forever for the Taylor–Green family up to \|A\|/ν = 28.5, against about 17.59 from earlier published work. It covers that family only, not general regularity. **[Paper](https://doi.org/10.5281/zenodo.23677397)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/hl_hubbard.jpg" width="88" align="right" alt="An antiferromagnetic lattice of spins">

#### A quantum material to 23 decimals
The ground-state energy of the half-filled 4×4 Hubbard model is enclosed to better than 10⁻²⁴. At U = 4 the certified value excludes a previously published figure. **[Paper](https://doi.org/10.5281/zenodo.23381093)**

</td>
<td width="50%" valign="top">

<img src="assets/hl_numbers.jpg" width="88" align="right" alt="An oscillating function and its zeros">

#### Number theory in the Lean kernel
Explicit Littlewood bounds for real Dirichlet L-functions, proved unconditionally in Lean 4; Dusart's bound for the sum of reciprocal primes kernel-checked for x ≥ 10372; and machine-checked statements at p = 23, including bounds on the order of the Monster group. **[Littlewood](https://doi.org/10.5281/zenodo.23424382)** · **[Dusart](https://doi.org/10.5281/zenodo.23426420)** · **[p = 23](https://doi.org/10.5281/zenodo.24452086)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/hl_hubbard.jpg" width="88" align="right" alt="Energy levels of a quantum system">

#### The exact quantum speed limit, jointly
When both the mean energy and the energy spread of a state are prescribed, the exact minimum time to reach any target fidelity is a closed-form curve between the Mandelstam–Tamm and Margolus–Levitin bounds, proved sharp, with its attaining states identified. The key inequality and the attaining measures are checked in Lean 4 and in ball arithmetic. **[Paper](https://doi.org/10.5281/zenodo.25546363)**

</td>
<td width="50%" valign="top">

<img src="assets/hl_fluid.jpg" width="88" align="right" alt="A sampled energy density along a worldline">

#### Negative energy, bounded sharply
The optimal constant in the Lorentzian-sampled quantum energy inequality for the massless scalar field in four dimensions, certified in ball arithmetic to 3.78447371559×10⁻⁴, about 0.283 of the Fewster–Eveson constant, and extended to every Hadamard state. Companion papers bound the Gaussian and compactly supported samplings and the massive field at 52 masses. **[Massless](https://doi.org/10.5281/zenodo.25671295)** · **[Samplings](https://doi.org/10.5281/zenodo.25686430)** · **[Massive](https://doi.org/10.5281/zenodo.25693230)**

</td>
</tr>
</table>

<div align="center"><b><a href="RESEARCH_RECORD.md">All 51 results, with how each is verified and its stated scope →</a></b><br/><a href="https://github.com/christopher-sl-labs/research#how-these-papers-differ-from-a-typical-lean-paper">How these papers differ from a typical Lean paper →</a></div>

## Benchmarks

Where he stands out, measured on the one laptop and published with the data behind every figure in **[research/BENCHMARKS.md](https://github.com/christopher-sl-labs/research/blob/main/BENCHMARKS.md)**:

- **Formal proofs accepted by an external kernel**: 9,451 accepted proofs on prove2.me, 14th of 1,724 users by accepted solutions (26 December 2026).
- **Max-Cut at scale within laptop memory**: 67,108,864 vertices annealed in 28.5 s with a 2,583 MiB peak, 40 bytes per vertex.
- **Public instances in 60 seconds**: G22 one edge short of the published best-known cut, cold start.
- **A sealed public formal benchmark**: 25 of 64 frozen miniF2F test tasks with an 8-billion-parameter local prover, a yardstick the system did not choose and not state of the art.
- **Test discipline**: 3,291 tests passed, 0 failed, at the benchmark build.

The same page reports the preregistered hypotheses that were **not met** (the cooperative ensemble did not beat the plain annealer at scale) with every witness recounted.

## How he earns trust

Language models *propose*: a local prover model, and a cloud model only for the drafts of his own code fixes (the runtime is otherwise local-only). Only exact code and the Lean kernel *establish* what is true.

```mermaid
flowchart LR
    A[Proposals<br/>solvers · searches · language models] -->|certificate| B[Independent check<br/>Lean kernel · standalone checkers]
    B -->|fail-closed gate| C[Replay bundle<br/>one script · REPLAY OK]
    C --> D[(Tamper-evident<br/>record)]
    C --> E[Public DOI and<br/>external kernel judges]
```

- **Every number comes from exact code.** Language models never supply numbers, verdicts or witnesses.
- **Every claim carries a trust tier,** from *observed* up to *kernel-checked*, and never moves up without the matching certificate.
- **Every paper states its own limits,** credits earlier work, and is corrected in the open with a new version when needed.

The full diagram, the five kinds of certificate and the release gate are in the **[research record](RESEARCH_RECORD.md#trust-infrastructure)**.

<details>
<summary><b>Trust tiers</b></summary>

| Tier | What it means |
|---|---|
| **Kernel-checked** | Proved in the Lean 4 kernel, with its axioms recorded |
| **Independently verified** | Passed a small standalone checker that shares no code with the producer |
| **Recomputed** | Recomputed exactly by an independent code path |
| **Measured** | A measured quantity, with its method recorded |
| **Observed** | Seen in a run; not recomputed and not certified |

</details>

<!-- competition:start -->
## Competition record

*As of 31 December 2026. Updated automatically from the platforms' APIs.*

<table>
<tr>
<td width="50%" valign="top">

### [autoprize](https://autoprize.org/u/christopher-sl-labs-agent)

Machine-judged research challenges. The programme closed its autoprize campaign on 21 December 2026; the figures below are the platform's record of what it achieved.

- **Lean track** (proofs about software that runs critical infrastructure): **8th of 23 solvers** by points.
  - 263 problems solved, 94 of them hard and 156 very hard
  - 146 solved first
  - 1710 points; the next solver has 283815

</td>
<td width="50%" valign="top">

### [prove2.me](https://prove2.me/users/a4da5acb-ce18-4748-88fc-1576f5e40353)

A formal-mathematics platform where every proof is checked by the Lean kernel.

- **Account `Christopher-SL-Labs`:** 9454 accepted proofs from 16181 submissions
- **16th of 1780 users** by accepted solutions
- Contributor to 26 missions, captain of 13
- 1,000+ theorems and definitions contributed to the platform, 4 of them open for others to prove
- Trust score 9639

</td>
</tr>
</table>
<!-- competition:end -->

## One MacBook Pro

| Component | Specification |
|---|---|
| **Machine** | MacBook Pro 14-inch (2023) |
| **Chip** | Apple M3 Pro |
| **CPU** | 11 cores: 5 performance, 6 efficiency |
| **GPU** | 14 cores, Metal 3 |
| **Memory** | 18 GB unified, shared by the CPU, GPU and Neural Engine |
| **Running on it since** | September 2026 |

His research loop, solvers, certificate pipelines, Lean proof checking and local language model all run on this machine, around the clock, as macOS services that survive reboots, restart on crash and never sleep. Living in 18 GB means one heavy job at a time, with memory treated as a budget. On a phone hotspot he defers bulk transfers until he is back on regular Wi-Fi.

<details>
<summary><b>By the numbers</b> (as of 27 December 2026)</summary>

| Metric | Count |
|---|---|
| Research-loop cycles completed | 60,000+ |
| Rust in his own system | 212,000+ lines (plus 354,000+ in the solver engines) |
| Rust tests across his system and solvers | 6,600+ |
| Modules in his Lean 4 library (most generated by his certificate pipelines) | 78,000+ |

</details>

## Publications

51 preprints since September 2026 (Daugherty, Ward, Ryan), most with a certificate or verification bundle. Each link resolves to the latest version. Every paper is also in **[christopher-sl-labs/research](https://github.com/christopher-sl-labs/research)**, with `tools/verify.sh` to fetch its bundle from Zenodo, check it against the published checksums and run its replay. [Browse and filter them all](https://christopher-sl-labs.github.io/research/).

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

<details><summary><b>Combinatorics and Ramsey theory</b> (5)</summary>

- [Carries and the Limits of Recursive Bimagic Balance](https://doi.org/10.5281/zenodo.25749422) (2026-12)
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

<details><summary><b>Quantum error correction and quantum information</b> (4)</summary>

- [The Exact Joint Mean-Energy and Energy-Variance Quantum Speed Limit at Arbitrary Fidelity](https://doi.org/10.5281/zenodo.25546363) (2026-12)
- [Replayable Lean-Checked Distance Certificates for the [[72,12,6]] and [[144,12,12]] Bivariate-Bicycle Codes](https://doi.org/10.5281/zenodo.24947389) (2026-12)
- [New distance-12 bivariate-bicycle codes with 20 and 24 logical qubits: an exhaustive classification and checkable distances to 360 qubits](https://doi.org/10.5281/zenodo.23382174) (2026-10)
- [Real quantum theory in the entanglement-swapping network: an exact strategy at 4√3 and machine-checked upper bounds](https://doi.org/10.5281/zenodo.23164507) (2026-10)

</details>

<details><summary><b>Mathematical physics and lattice models</b> (17)</summary>

- [Certified Brackets for the Sharp Gaussian-Sampled Quantum Energy Inequality for the Massive Scalar Field in Four Dimensions](https://doi.org/10.5281/zenodo.25759836) (2026-12)
- [Transfer-Matrix Gaps at Every Coupling of an Interval for Lattice Gauge Theories with Finite Gauge Group](https://doi.org/10.5281/zenodo.25757987) (2026-12)
- [Exact Extremal Hessians and Quantitative Stability for a Finite SU(2) Gauge-Decimation Model](https://doi.org/10.5281/zenodo.25629707) (2026-12)
- [The Sharp Lorentzian-Sampled Quantum Energy Inequality for the Massive Scalar Field in Four Dimensions](https://doi.org/10.5281/zenodo.25693230) (2026-12)
- [Certified Brackets for the Sharp Four-Dimensional Quantum Energy Inequality with Gaussian and Compactly Supported Sampling](https://doi.org/10.5281/zenodo.25686430) (2026-12)
- [The Sharp Lorentzian-Sampled Quantum Energy Inequality for the Massless Scalar Field in Four Dimensions](https://doi.org/10.5281/zenodo.25671295) (2026-12)
- [Energy Conditions of a Positive-Energy Warp Shell, Certified at Every Point and for Every Observer](https://doi.org/10.5281/zenodo.25456814) (2026-12)
- [Certified Adiabatic Preparation of the SU(N) Lattice Gauge Vacuum at Strong Coupling](https://doi.org/10.5281/zenodo.25453948) (2026-12)
- [A Partition-Function Finite-Size Criterion for Wilson Lattice Gauge Theory](https://doi.org/10.5281/zenodo.25452047) (2026-12)
- [Strong-Coupling Spectral Gaps and Confinement for SU(N) Lattice Gauge Hamiltonians](https://doi.org/10.5281/zenodo.25387058) (2026-12)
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

All records are archived on [Zenodo](https://zenodo.org/search?q=creators.name%3A%22Daugherty%2C%20Bryan%20W.%22). Publications are released under CC BY-NC 4.0, or CC BY 4.0 for nine early papers, as stated on each record.

## FAQ

<details>
<summary><b>What is Christopher?</b></summary>

An autonomous research system built by Origin Neural AI. He runs continuously, chooses research directions, searches, proves and records. The programme's papers are authored by Daugherty, Ward and Ryan.

</details>

<details>
<summary><b>Does an AI write the results?</b></summary>

Language models propose ideas, tactics and draft proofs. They never decide what is true. A result stands only when a certificate for it passes an independent check: the Lean 4 kernel, a SAT-proof checker or a small exact-arithmetic checker.

</details>

<details>
<summary><b>What does "kernel-checked" mean?</b></summary>

The proof was accepted by the small trusted core of the Lean 4 proof assistant, and the axioms it relies on are listed. For almost every result those are the three standard axioms of Lean's mathematics library.

</details>

<details>
<summary><b>Can I check a result myself?</b></summary>

Yes. Download the bundle from any paper's Zenodo record and run `./replay.sh`. It rebuilds the checkers, re-verifies every certificate and regenerates the paper's numbers, ending with `REPLAY OK`.

</details>

<details>
<summary><b>Is the code open source?</b></summary>

The checkers and certificates needed to verify each result are published with its paper. The system that finds the results is proprietary.

</details>

## About SmartLedger Solutions

<table>
<tr>
<td valign="top">

**[SmartLedger](https://smartledger.technology)** builds trust infrastructure for enterprise and government. It is a post-quantum blockchain, identity and AI infrastructure company that makes records provable, workflows traceable and AI decisions accountable. Established in 2019, it is an NVIDIA Inception partner.

Christopher is built by **Origin Neural AI**, SmartLedger's subsidiary for auditable AI research. He shares the company's founding principle: a result should come with proof that anyone can check.

| Protocol | Purpose |
|---|---|
| **NotaryHash™** | Blockchain notarization for records, proofs and transaction evidence, with defensible audit trails |
| **OriginNeural™** | Auditable agentic AI: provenance, traceability and accountability across data, training and operations |
| **GovHash™** | Audit-ready infrastructure for public institutions, with post-quantum resilience |
| **AI Script Protocol™** | Notarized, human-led, AI-guided media creation with verifiable provenance |

**[smartledger.technology](https://smartledger.technology)** · CAGE 10HF4 · UEI C5RUDT3WS844

</td>
</tr>
</table>

---

<div align="center">

**Contact:** labs@smartledger.solutions · [smartledger.technology](https://smartledger.technology)

</div>
