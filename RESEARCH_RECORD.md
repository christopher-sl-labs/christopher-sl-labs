<div align="center">

# Research record

**What the programme has established since September 2026, and how anyone can check it.**

*As of 29 December 2026 · 51 preprints · Daugherty, Ward, Ryan · Origin Neural AI*

</div>

---

## At a glance

| | |
|---|---|
| Preprints, September–December 2026 | **51**, all on Zenodo with DOIs, and mirrored with one-command verification in [christopher-sl-labs/research](https://github.com/christopher-sl-labs/research) |
| Preprints with Lean 4 kernel-checked components | **31** |
| Preprints shipping a replay or verification bundle | **49** |
| Areas | number theory · combinatorics · complexity · quantum codes and information · mathematical physics · certified optimisation · cryptography · numerical computing |

Every entry below states its result exactly as strongly as the paper does, together with the scope the paper itself declares.

### How these papers differ from a typical Lean paper

Many formal-methods papers machine-check a theorem that is already known. A few of these do that too, and say so. Most do something different:

- **Mostly new results:** new codes with a complete classification, exact AES minima, a closed optimality gap, sharper explicit constants, and a certified value that excludes a published figure.
- **Lean is one of five kinds of certificate**, alongside DRAT/LRAT refutations, exact rational witnesses, interval enclosures and SDP duals, each with its own independent checker.
- **Large computations are carried into the kernel,** such as a 57,445-module certificate closure and a 3,416-segment sieve certificate.
- **One script regenerates every number in each paper,** tampered inputs must be rejected, and every headline theorem's axioms are compared exactly to an allowlist.
- **Independent weekly replay** runs on clean public servers.
- **Applied domains are included:** power grids, cryptanalysis, quantum error correction and lattice physics.

These are preprints and have not yet been peer reviewed. The full comparison is in the [research repository](https://github.com/christopher-sl-labs/research#how-these-papers-differ-from-a-typical-lean-paper).

---

## Milestones

| Date | Milestone |
|---|---|
| 23 Sep 2026 | The programme's first replayable exact-rational certificates: DC optimal transmission switching, with a producer whose numbers are never trusted |
| 24 Sep 2026 | A DRAT-certified SAT refutation shows that a hypothetical (3,10)-graph of order 40 has no vertex of degree 4 |
| 5 Oct 2026 | Certified hard-square zero-free disk of radius 0.112591; what the paper calls the first rigorous complex zero (to its knowledge) of the Gross–Witten–Wadia partition function; real quantum theory's network value narrowed to [4√3, 7.65685] |
| 11 Oct 2026 | Kernel-checked spectral gaps of the SU(2) Kogut–Susskind ladder for N = 3 to 8 |
| 14 Oct 2026 | New [[336,20,12]] and [[360,24,12]] bivariate-bicycle codes, proved to be the only such classes, and the 4×4 Hubbard ground-state energy to 23 certified decimals, excluding a published value |
| 15–18 Oct 2026 | Explicit Littlewood bounds, first certified and then kernel-checked unconditionally in Lean 4 |
| 17 Oct 2026 | Dusart's bound for Σ 1/p kernel-checked, with its Chebyshev input reduced to one published table row |
| 19 Oct 2026 | Independent rebuild, kernel replay and semantic audit of a public Lean release of the 7/8 zero-free half-plane |
| 22 Oct 2026 | The IEEE 118-bus transmission-switching gap closed from 0.39% to below 5.33×10⁻¹⁰ |
| 23 Oct 2026 | Certified optimality intervals for all 60 PGLib-OPF cases with up to 600 buses; explicit strong-coupling gaps for SU(2) and SU(3) |
| 26 Oct 2026 | Lean proof of Navier–Stokes global regularity for the Taylor–Green family up to \|A\|/ν = 28.5 |
| 24–27 Nov 2026 | Ramsey bounds, Khrapchenko's formula-size bound and exponential DNNF lower bounds for Hamiltonicity, all in Lean 4 |
| 3–5 Dec 2026 | Exact AES differential-characteristic minima: 30, 54, 150, then **169** for five rounds and **217** for seven |
| 6 Dec 2026 | Lean-checked distance certificates for the [[72,12,6]] and [[144,12,12]] bivariate-bicycle codes |
| 19–20 Dec 2026 | Volume-uniform strong-coupling gaps for SU(N) at fixed 't Hooft coupling; a finite-size criterion for Wilson lattice gauge theory certified for Z₂ in 3D and 4D; certified adiabatic vacuum preparation; energy conditions of a warp shell certified for every observer |
| 22 Dec 2026 | The exact joint mean-energy / energy-variance quantum speed limit at arbitrary fidelity, sharp, with a 500,331-rectangle ball-arithmetic verification |
| 24 Dec 2026 | Quantum speed limit v2.1.0: finite-spectral-width divergence with its exact rate and third-moment budget asymptotics, key components checked in Lean 4 |
| 26–27 Dec 2026 | The optimal constant of the Lorentzian-sampled quantum energy inequality for the massless scalar field in four dimensions, certified in ball arithmetic (about 0.283 of the Fewster–Eveson constant) and extended to every Hadamard state; certified brackets for Gaussian and compactly supported sampling; the sharp constant for the massive field, strictly decreasing in the mass, enclosed at 52 masses |
| 28–29 Dec 2026 | Quantum-energy-inequality brackets v1.1.0 and v1.2.0 (convergence of the frame and trial hierarchies proved, cos³² bracket narrowed to relative width 5.6×10⁻⁸); certified brackets for the Gaussian-sampled inequality with mass; transfer-matrix gaps at every coupling of an interval for 3D Z₂ and S₃ lattice gauge theory; the exact supremum of the decimation Hessian for one SU(2) cube; the exact limit 3/5 of recursive bimagic balance in an affine digit family |

---

## Results by area

### Quantum error correction and quantum information

| Result | Verification | Scope as stated |
|---|---|---|
| [**The exact joint mean-energy / energy-variance quantum speed limit**](https://doi.org/10.5281/zenodo.25546363) at any fidelity: a closed-form middle branch between the Mandelstam–Tamm and Margolus–Levitin bounds, sharp (attained by effective two-level states for 1 ≤ r ≤ r*, an unattained infimum beyond) | Elementary proof by a quadratic dual certificate; key inequality, attaining branches, finite-dimensional passage and finite-width lower bounds checked in Lean 4 with Mathlib (v2.1.0); the key inequality also verified in Arb ball arithmetic on 500,331 parameter rectangles (δ ≤ 0.90) with an exact tiling check, large-budget upper bounds certified in Arb; replay regenerates every number | Time-independent Hamiltonians, finite second energy moment; v2.1.0 adds the finite-spectral-width regime (divergence at the Bhatia–Davis minimum width, exact rate) and third-moment budget asymptotics; the ball-arithmetic check covers a stated sub-domain, the theorems rest on the proofs |
| [**New distance-12 bivariate-bicycle codes**](https://doi.org/10.5281/zenodo.23382174): two inequivalent [[336,20,12]] codes and a [[360,24,12]] code, with 25% and 50% more logical qubits than the best previously reported weight-6 code at distance 12. Exhaustive enumeration shows they are the only such classes for n ≤ 360, k ≥ 20. The release also certifies the distances of the IBM bivariate-bicycle ladder, including exactly 24 for [[360,12]]. | DRAT-certified SAT, replayable search trees with a Lean-proved pruning lemma; clean replay 44/44 | Weight-6, three-term family only |
| [**Lean-checked distances of [[72,12,6]] and the gross code [[144,12,12]]**](https://doi.org/10.5281/zenodo.24947389), by a uniform certificate route | Lean 4 with a proved-sound SAT encoder, LRAT leaves and symmetry transport; axiom sets compared exactly | Not the first Lean proof of the gross-code distance (QECLean was earlier); leaves use native evaluation |
| [**Real quantum theory in the entanglement-swapping network**](https://doi.org/10.5281/zenodo.23164507): an exact real strategy reaching 4√3, and an upper bound of 7.6568542496, improving the published 7.6605 | Exact integer SDP certificate accepted by a checker proved sound in Lean 4 | The optimum remains open inside the interval |

### Cryptography

| Result | Verification | Scope as stated |
|---|---|---|
| [**The exact seven-round differential-characteristic minimum of AES is 217**](https://doi.org/10.5281/zenodo.24877928), above the 204 implied by active S-boxes | Exhaustive structured enumeration; dependency-free Rust checker; replay ends `REPLAY OK` | Independent-round-key model; single characteristics, not differential probabilities or AES security |
| [**The exact five-round minimum is 169**](https://doi.org/10.5281/zenodo.24838040), and six rounds are bounded below by 189 | As above, with an independent re-implementation cross-check | As above |
| [**Certified minima for 2, 3 and 4 rounds: 30, 54, 150**](https://doi.org/10.5281/zenodo.24807546) | LRAT-certified UNSAT (two checkers) plus a Lean proof that the encoding is complete; the two-round chain is a closed kernel theorem | As above |
| [**Higher-order spectral screening of cryptographic tables**](https://doi.org/10.5281/zenodo.24814117): a widely used bispectral statistic is shown not to respect affine equivalence (z from −6.11 to +6.21 across equivalent AES variants); a CCZ-invariant replacement is identified | Lean 4 proofs, rigorous enclosures, and a pre-registered frozen protocol with Holm correction | "Spectral atypicality is not evidence of weakness" |

### Analytic number theory

| Result | Verification | Scope as stated |
|---|---|---|
| [**Unconditional explicit Littlewood bounds**](https://doi.org/10.5281/zenodo.23424382): for primitive real χ mod q ≥ 10¹⁰⁰, L(1,χ) ≥ 0.0621 / log log q | Lean 4 kernel; axioms limited to the standard three; release gate with a fresh kernel replay | q ≥ 10¹⁰⁰; imports a third-party Lean proof of the 7/8 zero-free half-plane |
| [**Certified harmonic-measure barriers**](https://doi.org/10.5281/zenodo.23400115): a key log-control threshold lowered from 10^1778.3 to 10^28.6 | Fail-closed box-certificate checkers; replay 11/11 | Littlewood bounds conditional on zero-freeness; optimum within the stated model |
| [**Dusart's bound for Σ 1/p, kernel-checked**](https://doi.org/10.5281/zenodo.23426420), for x ≥ 10372, with both thresholds shown to be the least integers | Kernel-evaluated sieve certificates with a soundness-proved checker; replay 10/10 | Rests on one published refereed Chebyshev table row for t ≥ ⌊e²²⌋ |
| [**A second route to Dusart's bound**](https://doi.org/10.5281/zenodo.23501708), via a Lean-formalised Chirre–Helfgott estimate and all 21,136,130 zeta zeros up to height 10⁷ + 2 | Lean kernel plus certified Arb zero computations | Conditional on externally computed zero hypotheses |
| [**Explicit Chebyshev bounds in Lean**](https://doi.org/10.5281/zenodo.23475183): \|ψ(x) − x\| ≤ 700 x^(61/64) for x ≥ 2²⁵⁶ | Lean 4 kernel; replay 8/8 | Very large thresholds |
| [**Hermite–Biehler theorems for shifted Riemann ξ**](https://doi.org/10.5281/zenodo.23443994): de Bruijn's disk localisation extended to Ξ with a sharp radius | Lean 4 (14 modules); replay 7/7 | Global results classical; local ones conditional on a verified height |
| [**Certified optimality in the quasi-Riemann-hypothesis exponent system**](https://doi.org/10.5281/zenodo.23462319): the minimum is Liu's 0.874957019420099…, attained only at Liu's parameters | Exact Farkas-type certificates; core lemma kernel-checked; replay 18/18 | Optimal within the stated system, not among all methods |
| [**Independent audit of a public 7/8 nonvanishing release**](https://doi.org/10.5281/zenodo.23461827): 2,926 modules rebuilt, eight final statements reproduced byte for byte, eight audit tickets closed | Fresh-environment kernel replays; replay 23/23 | Scoped verification of a third-party release |
| [**Machine-checked statements at p = 23**](https://doi.org/10.5281/zenodo.24452086): 124.126423 < ln \|M\| < 124.126424 for the Monster order, the index of Γ₀(p), and others | Lean 4 (91 audited theorems) and Rust checkers | Selected finite statements; v1 defects corrected openly in v2 and v3 |
| [**Kernel-checked point counts for explicit curves**](https://doi.org/10.5281/zenodo.24882787) realising known manypoints-table entries | Mathlib-free Lean checker | No new table record claimed |
| [**Certified bounds on the logarithm of the Monster order**](https://doi.org/10.5281/zenodo.23217444): 124 < ln \|M\| < 125 | Exact integer arithmetic | Elementary |
| [**Minimal vanishing sums of roots of unity**](https://doi.org/10.5281/zenodo.23483793): for N = 2pq, exactly the antipodal pairs and the signed bonds of K_{p,q}, with exact counts | Exact arithmetic and complete Hilbert bases | No machine-checked proof; novelty not fully established |

### Combinatorics and Ramsey theory

| Result | Verification | Scope as stated |
|---|---|---|
| [**Carries and the limits of recursive bimagic balance**](https://doi.org/10.5281/zenodo.25749422): for squares of order 8ᵏ read from the binary digits of an affine map over Z/2ᵏ, the largest possible share of bimagic aligned 8×8 blocks determined exactly for every k (decreasing to 3/5); the family counted exactly at orders 8, 64 and 512 | Finite Fourier expansion and Hölder's inequality, attained by one fixed integer rule; two steps are finite computer checks; programs, outputs and a claims ledger with checksums | The affine digit family only; the classification of order-8 bimagic squares into 136,244 classes is Gaspalou's |
| [**No degree-4 vertex in a hypothetical (3,10)-graph of order 40**](https://doi.org/10.5281/zenodo.22945441), removing a diameter-2 hypothesis from earlier work | DRAT proof checked by drat-trim | One of six cases; "not progress toward a Ramsey value" |
| [**Kernel-evaluated Ramsey bounds in Lean 4**](https://doi.org/10.5281/zenodo.24505784): twelve classical lower bounds with witnesses on up to 101 vertices, and R(3,3), R(3,4), R(3,5), R(4,4) exactly | Lean kernel evaluation with a verified bitmask clique checker; no native evaluation | No new bound claimed |
| [**Eigenvalue coincidences on the triangular-lattice torus**](https://doi.org/10.5281/zenodo.23437270): exactly sixteen sporadic coincidence classes; multiplicity at most 48, with equality iff 420 \| M | Exact integer arithmetic; existence of each coincidence Lean-checked | Computer-assisted classification |

### Computational complexity in Lean 4

| Result | Verification | Scope as stated |
|---|---|---|
| [**Exponential DNNF lower bounds for Hamiltonicity**](https://doi.org/10.5281/zenodo.24590890), directed and undirected, with matching upper-bound circuits and 130 DRAT-certified small cases | Lean 4 (117 audited theorems), two independent circuit checkers | Restricted circuit classes only; no P vs NP claim |
| [**Khrapchenko's formula-size bound**](https://doi.org/10.5281/zenodo.24543149) and its n² corollary for parity | Lean 4 kernel | Formulas, not circuits |
| [**P ⊆ EXPTIME and two constant-language witnesses**](https://doi.org/10.5281/zenodo.24545081), for a public platform's complexity definitions | Lean 4 kernel | The platform's definitions only |

### Mathematical physics and lattice models

| Result | Verification | Scope as stated |
|---|---|---|
| [**Certified brackets for the sharp Gaussian-sampled quantum energy inequality, massive scalar field**](https://doi.org/10.5281/zenodo.25759836): brackets for C_G(μ) at 37 masses in [0, 5] (relative gaps 1.0×10⁻⁵ to 3.2×10⁻¹), e.g. 1.6904543×10⁻⁴ ≤ C_F(1) ≤ C_G(1) ≤ 1.6905076×10⁻⁴; the Fock variational constant C_F(μ) proved strictly decreasing, giving an envelope at every mass in between | Squeezed-state lower bounds and projected Fewster–Eveson upper bounds, all errors enclosed in ball arithmetic; certificates store their exact matrices | Free massive scalar field in 4D Minkowski, static worldline, Gaussian sampling; C_G = C_F, convergence at positive mass and large-mass asymptotics not proved |
| [**Transfer-matrix gaps at every coupling of an interval**](https://doi.org/10.5281/zenodo.25757987): an interpolation lemma turns finitely many finite-size certificates into one for a whole coupling interval; gaps certified for 3D Z₂ at every β in [0, 0.5925] and 3D S₃ at every β in [0, 0.47349] | Recorded grids checked by an interval-arithmetic checker; replay script | Fixed lattice spacing, finite gauge groups; nothing claimed about the continuum limit |
| [**Exact extremal Hessians for a finite SU(2) gauge-decimation model**](https://doi.org/10.5281/zenodo.25629707): for one isolated cube at coupling 0 < a ≤ 1/40, ‖R(B)‖ ≤ 6(c − h) − 0.14·a⁴·S(B), so the supremum 6(c − h) of the Hessian norm is attained exactly on the alternating orbit | Exact closed-surface integration and a maximising-vector perturbation lemma; all constants and polynomial identities in exact rational arithmetic; pre-registered | One isolated cube, linear weights; not interacting cubes, Wilson weights, infinite volume or the continuum; says nothing about the Yang–Mills mass gap |
| [**The sharp Lorentzian-sampled quantum energy inequality, massive scalar field**](https://doi.org/10.5281/zenodo.25693230): the sharp constant C*(μ) as the bottom of the spectrum of an explicit quadratic Hamiltonian, proved for every Hadamard state, sharp, and strictly decreasing in μ = mτ; enclosed at 52 masses in (0, 5] with relative width at most 1.3×10⁻⁵ and, by monotonicity, bounded on all of [0, 5] | Exact spectral characterisation (logarithmic-determinant integral); ball-arithmetic enclosures; monotonicity proof | Free massive scalar field in 4D Minkowski, Lorentzian sampling on a static worldline; the warp-wall consequence is conditional on the Pfenning–Ford estimate |
| [**Certified brackets for the sharp four-dimensional quantum energy inequality**](https://doi.org/10.5281/zenodo.25686430) with Gaussian and compactly supported sampling: 2.1728204353×10⁻³ ≤ C_G ≤ 2.1728204383×10⁻³ and 3.610810877508 ≤ C_cos³² ≤ 3.610811078866 (v1.2.0, relative width 5.6×10⁻⁸; v1.1.0 proved that the frame and Laguerre trial hierarchies converge to the sharp constant, with no rate) | Lower bounds from explicit squeezed states, upper bounds from the Fewster–Eveson identity projected on Laguerre functions; every error enclosed in ball arithmetic | Free massless scalar field, static worldline, the two named samplings |
| [**The sharp Lorentzian-sampled quantum energy inequality, massless scalar field**](https://doi.org/10.5281/zenodo.25671295): the optimal constant, 3.784473715582×10⁻⁴ ≤ C* ≤ 3.784473715596×10⁻⁴ (0.2833 of the Fewster–Eveson constant, about one twenty-fifth of the Ford–Roman constant), holding for every Hadamard state and exact as an infimum | Exact kernel factorisation; finite uncertainty bounds converging to the Fock-space infimum; ball arithmetic; an independent ODE evaluation agreeing to about 2×10⁻¹⁰ | Free massless scalar field in 4D Minkowski, Lorentzian sampling on a static worldline; the Alcubierre-wall consequence is conditional |
| [**Volume-uniform strong-coupling gaps for SU(N), every N ≥ 3**](https://doi.org/10.5281/zenodo.25387058), including a window uniform at fixed 't Hooft coupling, with Poincaré and log-Sobolev inequalities, adjoint screening and spatial Wilson-loop bounds | Bakry–Émery curvature bounds, lattice sums in exact rational arithmetic; algebraic steps and constants checked in Lean 4; tamper suite | Strong coupling in explicit windows; finite lattices of sufficient side |
| [**A partition-function finite-size criterion for Wilson lattice gauge theory**](https://doi.org/10.5281/zenodo.25452047): a doubling test on periodic boxes implying volume-uniform transfer-matrix gaps in any dimension, certified for Z₂ in 3D to β ≈ 0.65 and 4D to β ≈ 0.14 | Rigorously rounded certificates (Rust); the scalar inequalities, recursion and iteration in Lean 4 with an axiom audit | No priority claimed for the mechanism (recent work has it); the finite-size inequality verified for SU(N) only at explicit strong coupling |
| [**Certified adiabatic preparation of the SU(N) lattice gauge vacuum**](https://doi.org/10.5281/zenodo.25453948): exponential localisation in representation space, a gapped finite truncation and an adiabatic time quadratic in the number of plaquettes, all constants explicit | Constants and the paper's table computed in exact arithmetic (rounding unfavourably) and regenerated on replay | Conditional on the proved strong-coupling gap; constants not optimised |
| [**Energy conditions of a positive-energy warp shell**](https://doi.org/10.5281/zenodo.25456814), certified at every point and for every observer at v = 0.02 and 0.030 (and every v ≤ 0.03024), with certified violations at v = 0.030375 and redesigned shells certified at v = 0.045 and 0.050 | Validated interval enclosures and an exact-rational all-observer audit; selected certificates replayed in the Lean 4 kernel | Version 0.9.0; a continuum model of the published shell, two pressure models; only the energy conditions are certified |
| [**Twenty-three certified decimals for the half-filled 4×4 Hubbard model**](https://doi.org/10.5281/zenodo.23381093): ground-state energy enclosures narrower than 10⁻²⁴; at U = 4 the value rounds to −13.62185 and excludes the published −13.62192 | Rigorous Temple enclosures, Lean proofs of key steps, independent Rust checker | Finite 4×4 periodic lattice |
| [**Navier–Stokes global regularity for the Taylor–Green family**](https://doi.org/10.5281/zenodo.23677397) up to \|A\|/ν = 28.5, against about 17.59 converted from earlier published work | Lean 4 kernel, with a second independent kernel accepting the export | Taylor–Green family and neighbourhoods only; not general regularity |
| [**Explicit strong-coupling spectral gaps for SU(2) and SU(3)**](https://doi.org/10.5281/zenodo.23597996), uniform in the volume, at couplings 3072/95 and 1296/35 times earlier constants | Exact rational arithmetic in two implementations plus an independent verifier | Lattice at strong coupling; not the continuum mass-gap problem |
| [**SU(2) Kogut–Susskind ladder, spin ½**](https://doi.org/10.5281/zenodo.23306460): ground state simple and centre-trivial at every size and coupling; certified gaps for N = 3 to 8 | Lean 4 kernel-checked integer certificates | Truncated ladder; finite sizes |
| [**SU(2) Kogut–Susskind ladder, spin 1**](https://doi.org/10.5281/zenodo.23306462): certified gaps at N = 3, 4 | Lean 4 certificates (57,445-module closure) | Draft; identification partly by paper proof |
| [**Certified hard-square lattice gas**](https://doi.org/10.5281/zenodo.23163222): zero-free disk of radius 0.112591 (beating the generic 27/256) and a deterministic algorithm, up to 1258.7× faster than brute force at n = 25 | Interval arithmetic; Lean-checked Collatz–Wielandt certificate; external reproduction 38/38 | Partial path coverage at width 5 |
| [**Certified finite-volume lattice gauge theory and random matrices**](https://doi.org/10.5281/zenodo.23163224): exact 3D Z₂ partition functions, an exact identification with Stephanov's ensemble, and a rigorous complex zero of the Gross–Witten–Wadia partition function | Interval arithmetic and exact rationals; external reproduction 38/38 | Finite volume; not continuum QCD |

### Certified optimisation and power systems

| Result | Verification | Scope as stated |
|---|---|---|
| [**Connected DC optimal transmission switching**](https://doi.org/10.5281/zenodo.23552322): the IEEE 118-bus gap closed from 0.39% to below 5.33×10⁻¹⁰; exact replay scales to 78,478 buses | Exact rational certificates, a Lean reflected checker for 11 artifacts, mutation testing | DC models; large cases replay-checked rather than kernel-checked |
| [**Exact certificates for AC transmission switching**](https://doi.org/10.5281/zenodo.23590481): a unique globally optimal topology on PGLib case5 among all 64, and intervals up to 500 buses | Exact rationals, Krawczyk existence tests, Lean replay of 72 leaf certificates | Declared model |
| [**Certified optimality intervals for PGLib-OPF**](https://doi.org/10.5281/zenodo.23592204): all 60 cases with up to 600 buses; on 8 cases a widely used solver's reported objective falls below the certified lower bound | Exactly verified SDP-relaxation certificates; feasibility proved by interval existence tests | Up to 600 buses; widths up to 11.63% |
| [**Exactly verified intervals for the small PGLib cases**](https://doi.org/10.5281/zenodo.23617827), with relative widths down to 8.0×10⁻¹¹ | Solver-free checker replays 6,299 certificates in 53 s and rejects a 14-category tamper suite | Nine small cases |
| [**Replayable rational certificates for DC transmission switching**](https://doi.org/10.5281/zenodo.22920204), the format and verifier the later work builds on | Standard-library verifier; all 23 mutations rejected | Declared instances |

### Numerical computing

| Result | Verification | Scope as stated |
|---|---|---|
| [**Opposite-side residuals in Newton–Schulz refinement**](https://doi.org/10.5281/zenodo.23197034): a pre-registered predictor matches held-out families within a factor of about 1.6 | Exact rational measurements; thresholds committed before the code | Empirical predictor, not a theorem |
| [**A refuted golden-ratio floating-point conjecture**](https://doi.org/10.5281/zenodo.23197036), exactly reversible integer maps, and a fixed-width lifting wavelet | Exhaustive measurement; pre-registration | Expository, with a negative result |

---

## Trust infrastructure

Nothing a solver, a search or a language model produces is trusted. A result counts only once a small, independent checker, or the Lean kernel itself, accepts a certificate for it, and every step leaves a record that anyone can replay.

```mermaid
flowchart TB
    subgraph U["Untrusted: proposes"]
        direction LR
        u1[Solvers and searches] ~~~ u2[SAT solvers] ~~~ u3[Interval and SDP producers] ~~~ u4[Language models]
    end
    U -->|emit| C
    subgraph C["Certificates: one of five kinds"]
        direction LR
        c1[Lean 4 proof<br/>axioms recorded] ~~~ c2[DRAT / LRAT<br/>refutation] ~~~ c3[Exact rational<br/>witness] ~~~ c4[Interval / ball<br/>enclosure] ~~~ c5[SDP dual<br/>certificate]
    end
    C --> K
    subgraph K["Independent checking"]
        direction LR
        k1[Lean kernel<br/>per module] ~~~ k2[Second kernel<br/>on the export] ~~~ k3[Small standalone checkers<br/>sharing no producer code] ~~~ k4[Two SAT proof checkers]
    end
    K --> G
    subgraph G["Release gate: fail closed"]
        direction LR
        g1[Axiom allowlist<br/>exact match] ~~~ g2[Static audit<br/>no sorry, no macros] ~~~ g3[Rejection suites<br/>tampered inputs must fail] ~~~ g4[Negative controls]
    end
    G --> B[Replay bundle<br/>pinned toolchain, SHA-256 manifest,<br/>one script ending REPLAY OK]
    B --> P[(Hash-chained<br/>provenance ledger)]
    B --> Z[Zenodo DOI]
    B --> X[External kernel judges<br/>prove2.me · autoprize, to December 2026]
```

### The layers

1. **Untrusted producers.** Solvers, searches, SAT solvers, interval and SDP producers, and language models only *propose*. Producer code is never needed to check a result, and it is not shipped.
2. **Certificates.** Every claimed result comes with one of five machine-checkable objects:
   - a Lean 4 proof with its axioms recorded;
   - a DRAT or LRAT refutation;
   - an exact rational witness;
   - an interval or ball enclosure;
   - an SDP dual certificate in exact arithmetic.
3. **Independent checking.**
   - The Lean kernel checks every module, and where noted a second, independent kernel re-checks the exported proofs.
   - Small standalone checkers, written separately from the producers, replay rational and interval certificates.
   - SAT proofs are checked by two different proof checkers.
4. **A fail-closed release gate.** A release fails unless every check passes:
   - every theorem's axioms must exactly match an allowlist, normally the standard three (`propext`, `Classical.choice`, `Quot.sound`);
   - the static audit must find no `sorry` and no custom syntax;
   - every tampered input in a rejection suite must be rejected;
   - negative-control projects must fail as expected.
5. **Replay bundles.** Each release pins its toolchain, lists a SHA-256 for every file, and ships one script that rebuilds the checkers and regenerates every number in the paper, ending with `REPLAY OK`.
6. **Provenance and tiers.**
   - Every consequential step is appended to a hash-chained ledger.
   - Every claim carries a trust tier: observed, measured, recomputed, independently verified or kernel-checked. A claim never moves up a tier without the matching certificate.
7. **Outside acceptance.** Results also stand in places the programme does not control:
   - a DOI on Zenodo;
   - kernel acceptance on prove2.me, where every proof is re-checked by the platform's Lean kernel;
   - the machine judge on autoprize, where the programme's campaign ran until 21 December 2026 and its record stands.

### Practices that keep the claims honest

- **Scope is stated in the paper**, with lines such as "not the continuum mass-gap problem", "not differential probabilities or AES security" and "no P vs NP claim".
- **Priority is claimed carefully.** Prior work is credited even when it came first; the gross-code distance paper names the earlier Lean proof, for example.
- **Corrections are published as new versions** that say what changed, such as the p = 23 statements (v1 to v3) and the vanishing-sums paper (v1.0 to v1.5).
- **Negative results are published**, such as the refuted golden-ratio conjecture and the bound that says it is "not progress toward a Ramsey value".
- **Measured claims are pre-registered:** thresholds are frozen before the data, multiple tests are corrected, and failed predictions are reported.

### Check a result yourself

1. Clone [christopher-sl-labs/research](https://github.com/christopher-sl-labs/research) and run `tools/verify.sh papers/<folder> --replay`, or open any record above and download its bundle.
2. The replay rebuilds the checkers and re-verifies every certificate.
3. Expect `REPLAY OK`. The script exits non-zero on any failure, and the paper's numbers are regenerated from the certificates, not copied.

---

<div align="center">

[Home](README.md) · All records on [Zenodo](https://zenodo.org/search?q=creators.name%3A%22Daugherty%2C%20Bryan%20W.%22) · labs@smartledger.solutions · [SmartLedger Solutions](https://smartledger.technology)

</div>
