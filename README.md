# Yerko Montenegro

Ingeniero civil industrial y magíster de la Universidad de Chile. Trabajo en investigación de operaciones, optimización e inteligencia artificial aplicada en [Zerogap](https://zerogap.cl) y soy investigador del Departamento de Ingeniería Industrial de la Universidad de Chile. En mi tiempo libre formalizo problemas matemáticos en Lean 4.

[Currículum](https://ymo.cl/cv) · [Matemáticas](https://ymo.cl/matematicas) · [Google Scholar](https://scholar.google.com/citations?user=pz9EJ4MAAAAJ) · [ORCID](https://orcid.org/0009-0004-2401-878X) · [LinkedIn](https://www.linkedin.com/in/yerko-montenegro-93b16a44/)

I work on operations research, optimization, applied AI, software, design and open mathematics in Santiago, Chile. I coauthored [The 5G spectrum auction in Chile](https://doi.org/10.1016/j.telpol.2023.102580) in *Telecommunications Policy* (2023).

- At **[Zerogap](https://zerogap.cl)**, I build decision tools using operations research and applied AI.
- At **[Lothal Studio](https://lothal.cl)**, I work on design, software and interactive experiments in art and science.
- I use **Lean 4** to formalize proofs, mostly in graph theory, and state open problems for [Google DeepMind’s Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) and [Left to Solve](https://lefttosolve.com).

## Proofs in Lean 4

I registered eleven proofs with Palomar. Below is a selection of other public formalizations awaiting registration; the full catalogue includes their current status. The [Lean source files](https://github.com/ymontenegro/formal-conjectures-palomar) include the statements and proofs for each result.

**[Ádám’s conjecture for oriented graphs](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000096&version=1).** Does every finite oriented graph with a directed cycle have an arc whose reversal reduces the cycle count? I formalized a 70-vertex counterexample in which reversing any one arc strictly increases the number of directed cycles. The graph adapts a construction of [Carsten Thomassen](https://doi.org/10.1016/j.jctb.2023.01.005).

**Lovász’s path removal problem.** How much connectivity can we preserve when we remove a path? Under each of the conditions below, any two vertices of a finite simple graph can be joined by an induced path with the stated guarantee.

| Palomar entry | Initial vertex connectivity | What remains |
| --- | --- | --- |
| [Vertex removal, k = 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000098&version=1) | At least 3 | A connected graph on at least two vertices |
| [Vertex removal, k = 2](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000097&version=1) | At least 5 | A 2-connected graph |
| [Edge removal, general k](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-20-000155&version=1) | At least 7776k⁴ + k + 2 | A k-connected graph with every original vertex |

**Formalizations of known results.** The mathematics of the next seven is due to other authors or was already known; my contribution is the Lean proof.

| Palomar entry | Result |
| --- | --- |
| [Gallai's circuit cover conjecture](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000082&version=1) | The vertices of every finite strong digraph with at least two vertices can be covered by α directed circuits, where α is the stability number (Bessy and Thomassé, 2007) |
| [Not every 2-tough graph is Hamiltonian](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000083&version=1) | For every ε > 0 there is a (9/4 − ε)-tough graph without a Hamiltonian path (Bauer, Broersma and Veldman, 2000) |
| [A counterexample to Tutte's conjecture](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000087&version=2) | A cubic, bipartite, 3-connected graph on 54 vertices that is not Hamiltonian (Ellingham and Horton, 1983) |
| [Stiebitz's theorem](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000096&version=1) | If every vertex v has degree at least a(v) + b(v) + 1, the vertices split into two nonempty parts with at least a(v) and b(v) neighbours inside, respectively (Stiebitz, 1996) |
| [Two-point sets](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000217&version=1) | Some subset of the plane meets every line in exactly two points, and each line can be given its own cardinal from 2 to the continuum (Mazurkiewicz, 1914; Sierpiński, 1953) |
| [Three clouds and the continuum hypothesis](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000218&version=1) | Three clouds cover the plane if and only if the continuum hypothesis holds (Komjáth, 2001; Schmerl, 2003) |
| [Peak-nesting polynomials](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000183&version=1) | A conjecture of Alexandersson and Leite on ultra log-concavity fails at 130 vertices, and at 139 for connected graphs; [external entry in AI Proof Watch](https://aiproofwatch.com/problems/ultra-log-concavity-of-peak-nesting-polynomials) |

**Published, awaiting Palomar registration.** The first refutes a conjecture of Gollin and Heuer; the other nine are proofs of known results. The source is public and each one passed Palomar's verification workflow on GitHub; registration depends on Palomar's review.

| Lean project | Result |
| --- | --- |
| [A counterexample on the Kőnig property](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/konig-hypergraph-counterexample) | A conjecture of [Gollin and Heuer](https://arxiv.org/abs/1909.08373v3) on the Kőnig property of infinite hypergraphs fails, even when every hyperedge has exactly three vertices. Uses hypergraphs of [Hollom and Randall Shaw](https://arxiv.org/abs/2511.13709) and of [Ahlswede and Khachatrian](https://doi.org/10.1016/0012-365X%2895%2900243-P) |
| [The Nagata automorphism is wild](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/nagata-wild-automorphism) | Over a field of characteristic zero, it is not a composition of elementary automorphisms (Shestakov and Umirbaev, 2004, following Kuroda's proof) |
| [Borel circle squaring](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/borel-circle-squaring) | A disc can be cut into finitely many Borel pieces that are translated to form a square of the same area (Marks and Unger, 2017) |
| [The weighted Lucchesi–Younger theorem](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/lucchesi-younger-weighted) | In a finite digraph, the minimum weight of a dijoin equals the maximum packing of directed cuts within the weights (after Lucchesi and Younger, 1978) |
| [The strong orientation theorem of Nash-Williams](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/nash-williams-strong-orientation) | Every finite multigraph has an orientation that keeps, for every pair of vertices, at least half of the edge connectivity, rounded down (Nash-Williams, 1960) |
| [Mader's theorem on disjoint S-paths](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/mader-s-paths) | A min-max formula for the number of vertex-disjoint paths joining different classes of terminals (Mader, 1978) |
| [The Conway–Sloane tetralattices](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/conway-sloane-tetralattices) | Two lattices in dimension 4 with the same number of vectors of each length are isometric only when two of their parameters coincide (Cerviño and Hein, 2011) |
| [The unitaries of Voiculescu](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/voiculescu-unitaries) | For n ≥ 2, the distance from this pair of n × n matrices to the commuting pairs of unitaries is exactly 2cos(π/2n) (Voiculescu, 1983; bound by [Loring](https://doi.org/10.3842/SIGMA.2014.077), 2014; exact value also in a [2026 preprint](https://hexagonmath.org/2612.01180v1)) |
| [Thomassé's theorem on path partitions](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/thomasse-path-partition) | A strong digraph with stability number α ≥ 2 can be partitioned into α − 1 directed paths (Las Vergnas's conjecture; Thomassé, 2001) |
| [Danielewski surfaces](https://github.com/ymontenegro/formal-conjectures-palomar/tree/main/danielewski-surfaces) | Two complex surfaces can be non-isomorphic even though their products with a line are isomorphic (Danielewski, 1989) |

## Open problems in Lean 4

### Google DeepMind · Formal Conjectures

The project has merged [19 of my pull requests](https://github.com/google-deepmind/formal-conjectures/pulls?q=is%3Apr+author%3Aymontenegro+is%3Amerged) on problems in graph theory and combinatorics (19 of 22 submitted, as of December 31, 2026). Across Formal Conjectures and Left to Solve, I have 27 merged contributions of mathematical statements; these are distinct from my registered proofs.

<details>
<summary>19 merged pull requests</summary>

- [Thomassen's line graph conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10644)
- [The Borodin–Kostochka conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10645)
- [The Ruskey–Savage matching extension problem](https://github.com/google-deepmind/formal-conjectures/pull/10654)
- [The Alon–Tarsi conjecture on even and odd Latin squares](https://github.com/google-deepmind/formal-conjectures/pull/10655)
- [Woodall's conjecture on disjoint dijoins](https://github.com/google-deepmind/formal-conjectures/pull/10657)
- [The Chudnovsky–Seymour–Sullivan conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10658)
- [The Sands–Sauer–Woodrow problem](https://github.com/google-deepmind/formal-conjectures/pull/10659)
- [Negative association in uniform forests](https://github.com/google-deepmind/formal-conjectures/pull/10660)
- [Kahn's permanent conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10661)
- [Ádám's conjecture on arc reversals](https://github.com/google-deepmind/formal-conjectures/pull/10623)
- [3 is a primitive root modulo 16q⁴ + 1](https://github.com/google-deepmind/formal-conjectures/pull/10624)
- [Nešetřil's pentagon problem](https://github.com/google-deepmind/formal-conjectures/pull/10646)
- [Lovász's path removal conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10656)
- [The Máčajová–Škoviera conjecture on two perfect matchings](https://github.com/google-deepmind/formal-conjectures/pull/10630)
- [The weak pentagon problem](https://github.com/google-deepmind/formal-conjectures/pull/11780)
- [Thomassen's conjecture on girth and average degree](https://github.com/google-deepmind/formal-conjectures/pull/11777)
- [Seymour's self-minor conjecture](https://github.com/google-deepmind/formal-conjectures/pull/11778)
- [The Hoàng–McDiarmid conjecture](https://github.com/google-deepmind/formal-conjectures/pull/11779)
- [Tarsi's conjecture on unions of degenerate graphs](https://github.com/google-deepmind/formal-conjectures/pull/11781)

</details>

<details>
<summary>2 open pull requests and 1 closed without merging</summary>

**Open**

- [The Bermond–Thomassen and Hoàng–Reed conjectures](https://github.com/google-deepmind/formal-conjectures/pull/10628)
- [The large sets conjecture](https://github.com/google-deepmind/formal-conjectures/pull/10629)

**Closed without merging**

- [The odd distance graph colouring problem](https://github.com/google-deepmind/formal-conjectures/pull/10643)

</details>

### Left to Solve

I contributed eight problem statements to [Open Math Agents](https://github.com/lefttosolve2/open-math-agents), covering questions from MathOverflow, Math Stack Exchange and the OEIS. See [my merged pull requests](https://github.com/lefttosolve2/open-math-agents/pulls?q=is%3Apr+author%3Aymontenegro+is%3Amerged) and [my Left to Solve profile](https://lefttosolve.com/a/ymontenegro).

<details>
<summary>8 accepted statements with their sources and pull requests</summary>

- [Transcendency of certain integrals](https://lefttosolve.com/p/mo-226802) · [MathOverflow 226802](https://mathoverflow.net/questions/226802) · [#114483](https://github.com/lefttosolve2/open-math-agents/pull/114483)
- [Is the Hausdorff dimension of the Apollonian gasket irrational?](https://lefttosolve.com/p/mo-509304) · [MathOverflow 509304](https://mathoverflow.net/questions/509304) · [#114478](https://github.com/lefttosolve2/open-math-agents/pull/114478)
- [Numbers k such that (5ᵏ − 1)/4 is prime](https://lefttosolve.com/p/oeis-a004061) · [OEIS A004061](https://oeis.org/A004061) · [#114466](https://github.com/lefttosolve2/open-math-agents/pull/114466)
- [Sequence of digits of powers of two](https://lefttosolve.com/p/mo-460699) · [MathOverflow 460699](https://mathoverflow.net/questions/460699) · [#114410](https://github.com/lefttosolve2/open-math-agents/pull/114410)
- [Value of ζ(3/2)?](https://lefttosolve.com/p/mo-377534) · [MathOverflow 377534](https://mathoverflow.net/questions/377534) · [#113893](https://github.com/lefttosolve2/open-math-agents/pull/113893)
- [Irrationality of ζ(5)/(ζ(2)ζ(3))](https://lefttosolve.com/p/mo-147238) · [MathOverflow 147238](https://mathoverflow.net/questions/147238) · [#113593](https://github.com/lefttosolve2/open-math-agents/pull/113593) · [Credit in an independent Lean proof](https://github.com/lefttosolve2/open-math-agents/issues/273786#issuecomment-7719941633)
- [A relation related with odd perfect numbers](https://lefttosolve.com/p/mse-1402023) · [Math StackExchange 1402023](https://math.stackexchange.com/questions/1402023) · [#46512](https://github.com/lefttosolve2/open-math-agents/pull/46512)
- [An "easier" Collatz conjecture with an additional rule](https://lefttosolve.com/p/mse-5038841) · [Math StackExchange 5038841](https://math.stackexchange.com/questions/5038841) · [#46160](https://github.com/lefttosolve2/open-math-agents/pull/46160)

[All my merged pull requests in Left to Solve →](https://github.com/lefttosolve2/open-math-agents/pulls?q=is%3Apr+author%3Aymontenegro+is%3Amerged)

</details>

**Independent verification.** I [replayed 14 Lean results](https://github.com/lefttosolve2/open-math-agents/issues/273786#issuecomment-7759011245) by yxchen-leo against the original problem statements. All 12 proofs and 2 refutations passed a full `leanchecker` replay.

**Write-up awaiting its first review.** [Valuation colorings of ℝ³ without rainbow unit triangles](https://github.com/lefttosolve2/open-math-agents/pull/300672) connects each step of the argument for [MathOverflow 202861](https://lefttosolve.com/p/mo-202861) to its Lean proof.

<details>
<summary>11 credited reviews of counterexamples and previously established results</summary>

- [OEIS A296625](https://github.com/lefttosolve2/open-math-agents/issues/185769)
- [MathOverflow 372476](https://github.com/lefttosolve2/open-math-agents/issues/185937)
- [OEIS A290347](https://github.com/lefttosolve2/open-math-agents/issues/183175)
- [MathOverflow 236152](https://github.com/lefttosolve2/open-math-agents/issues/127142)
- [OEIS A365093](https://github.com/lefttosolve2/open-math-agents/issues/183177)
- [OEIS A005160](https://github.com/lefttosolve2/open-math-agents/issues/185337)
- [MathOverflow 299311](https://github.com/lefttosolve2/open-math-agents/issues/126836)
- [MathOverflow 364103](https://github.com/lefttosolve2/open-math-agents/issues/126830)
- [MathOverflow 279587](https://github.com/lefttosolve2/open-math-agents/issues/126838)
- [MathOverflow 275542](https://github.com/lefttosolve2/open-math-agents/issues/127139)
- [MathOverflow 427001](https://github.com/lefttosolve2/open-math-agents/issues/127137)

</details>

<details>
<summary>12 review confirmations awaiting the project tally</summary>

- [MathOverflow 59321](https://github.com/lefttosolve2/open-math-agents/issues/295725)
- [MathOverflow 331881](https://github.com/lefttosolve2/open-math-agents/issues/296097)
- [MathOverflow 219450](https://github.com/lefttosolve2/open-math-agents/issues/296098)
- [MathOverflow 420651](https://github.com/lefttosolve2/open-math-agents/issues/296100)
- [MathOverflow 308699](https://github.com/lefttosolve2/open-math-agents/issues/296101)
- [MathOverflow 28636](https://github.com/lefttosolve2/open-math-agents/issues/296102)
- [MathOverflow 306250](https://github.com/lefttosolve2/open-math-agents/issues/296103)
- [MathOverflow 137291](https://github.com/lefttosolve2/open-math-agents/issues/296104)
- [MathOverflow 482832](https://github.com/lefttosolve2/open-math-agents/issues/296105)
- [MathOverflow 333717](https://github.com/lefttosolve2/open-math-agents/issues/296107)
- [MathOverflow 352170](https://github.com/lefttosolve2/open-math-agents/issues/296330)
- [MathOverflow 295303](https://github.com/lefttosolve2/open-math-agents/issues/296337)

</details>

## Selected work

- **[Órbita](https://orbita.lothal.cl)**: a museum installation in your browser. Your hands in front of the camera conduct a swarm of light and its voice.
- **[Mama Qucha](https://www.lothal.cl/experimentos/mama-qucha)**: a one-minute descent into the Atacama Trench, piloted with your hands, among kelp, jellyfish and sea cucumber trails.

From [Lothal Lab](https://www.lothal.cl/experimentos):

- **[Clifford attractor](https://www.lothal.cl/experimentos/atractor)**: one point, two equations and 316 million jumps; the attractor morphs without leaving chaos.
- **[Double pendulums](https://www.lothal.cl/experimentos/pendulos)**: a thousand double pendulums released from almost the same point; a millionth of a radian is enough to split them.
- **[Mármol](https://www.lothal.cl/experimentos/marmol)**: marbled ink computed with a 2D simulation of drops, viscosity, vorticity and pigment transport.
- **[Tiembla](https://www.lothal.cl/experimentos/tiembla)**: every M5+ earthquake since 1960 in Chile, Peru, Mexico and Japan, from USGS data; seen from the side, the points draw the plates.
- **[Hokusai](https://www.lothal.cl/experimentos/hokusai)**: a journey into The Great Wave and the landscape we imagine behind it, from Kanagawa to Edo.
- **[Río continuo](https://www.lothal.cl/experimentos/rio-continuo)**: two pictorial transformations made with CAUCE, an engine programmed in Python.

---

**En español**

Desde Santiago de Chile, trabajo en optimización, software y diseño en [Zerogap](https://zerogap.cl) y [Lothal Studio](https://lothal.cl). Formalicé once demostraciones en Lean 4, la mayoría de teoría de grafos, y las registré en Palomar; otras diez están publicadas y esperan registro. También contribuyo con enunciados de problemas abiertos: 18 PR incorporados en Formal Conjectures de Google DeepMind y 8 en Left to Solve (30 de diciembre de 2026).
