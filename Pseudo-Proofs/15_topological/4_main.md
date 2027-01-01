---
namespace: 15_topological/4_main
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../12_graph/1_main.md
  - 1_cores.md
  - 3_assembly.md
---

# Canonical labeling with an excluded topological minor

One program selects a labeled copy on every graph. Excluding a subdivision bounds the cost of this same program. It does not enter the input or the choice of the labeled copy.

<a id="15_topological/4_main::def::program"></a>`def::program` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [15_topological/3_assembly::def::answer](3_assembly.md#15_topological/3_assembly::def::answer)

**Definition (The program on one graph).**
Use the graph words of [words](../1_model/1_target.md#1_model/1_target::def::words) and the bit machine of [uniform](../1_model/1_target.md#1_model/1_target::def::uniform). On the empty graph return the empty answer. Otherwise compute $t=\tau_{\mathrm{size}}(G)$ and its forest by [threshold](1_cores.md#15_topological/1_cores::prop::threshold). Process the pieces in order of increasing interior size, computing the answer of [answer](3_assembly.md#15_topological/3_assembly::def::answer) once per occurrence of a piece. Use the same $t$ throughout the forest. Sort the labeled connected components and put them on consecutive intervals. Return the graph, a labeling and generators on the original vertices.

---

<a id="15_topological/4_main::prop::forest_cost"></a>`prop::forest_cost` << [def::program](#15_topological/4_main::def::program), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [15_topological/3_assembly::def::answer](3_assembly.md#15_topological/3_assembly::def::answer), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (One computation per piece).**
The program returns a canonical labeling and the full automorphism group. Its deterministic bit cost, counting also the explicit input and output, is

$$
                     (Q_{\tau_{\mathrm{size}}(G)}(n+2))^{O(1)} .
$$

**Proof.**

1. **Induction.** For fixed $t$ a successful marked piece depends on no ancestor data beyond the marked graph itself. Its cuts are invariant by [forest](1_cores.md#15_topological/1_cores::lem::forest). Every child has smaller interior, so [piece](3_assembly.md#15_topological/3_assembly::prop::piece) proves by induction that the answer is correct and the copy is invariant under marked isomorphisms. Leaves use the empty child list. Trials at a parent reuse the same child answers. A root has no marked vertices. Discard its constant bit.

2. **Components.** Isomorphic input graphs have the same $t$ by [threshold](1_cores.md#15_topological/1_cores::prop::threshold). Apply [components](../12_graph/1_main.md#12_graph/1_main::lem::components) at this common threshold. Exchange equal components via their labelings and use their internal generators. Equal components can be assigned their intervals in any order. The resulting graph is invariant under every input isomorphism and is reached by the returned labeling. Equality of the selected labeled graphs therefore characterizes isomorphism by [all_maps](../1_model/1_target.md#1_model/1_target::lem::all_maps). Compress the group on the input vertex set to at most $(n+1)^2$ generators by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

3. **Sizes.** A child returns an actual graph on at most $n$ vertices, the boundary bit, a bijection and a compressed list of permutations on those vertices. Its type never includes the computation tree or any alphabet introduced during a choice. There are at most $n$ pieces and the total number of trials is at most $n$ by [forest](1_cores.md#15_topological/1_cores::lem::forest). Even listing an entire child graph once per occurrence at a parent uses a polynomial in $n+2$ bits. The measured $t$ is at most $\max\{5,n\}$.

   Each use of [piece](3_assembly.md#15_topological/3_assembly::prop::piece) thus has a fresh input of length polynomial in $n+2$. Its cost includes the computations on the core, all its trials and all group lifts. It excludes the already completed child computations, each charged exactly once. Summing the costs gives $(Q_t(n+2))^{O(1)}$ by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). The threshold search costs only polynomial time.

   Apply [execution](../1_model/2_machine.md#1_model/2_machine::lem::execution) once to the entire computation. The encoding estimates in [padding](../1_model/1_target.md#1_model/1_target::lem::padding) are polynomial in $n+2$ irrespective of maximum degree. This gives the asserted bit bound including the machine simulation and the empty input graph. $\blacksquare$

---

<a id="15_topological/4_main::prop::strict"></a>`prop::strict` << [def::program](#15_topological/4_main::def::program), [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Uniform bound at every order).**
There exist absolute positive integers $C_0,a,C$ such that for every $n\ge0$, every $h\ge3$ and every presentation of an $n$-vertex graph $G$ containing no subdivision of $K_h$, the program takes at most

$$
                  C_0 2^{a\lceil\log(h+2)\rceil^2}(n+2)^C
$$

charged steps.

**Proof.**

By [threshold](1_cores.md#15_topological/1_cores::prop::threshold) there is an absolute integer $c\ge1$ with $t=\tau_{\mathrm{size}}(G)\le c h^5$. Hence

$$
        \lceil\log(t+2)\rceil
             \le \lceil\log(c+2)\rceil+5\lceil\log(h+2)\rceil
             \le (5+\lceil\log(c+2)\rceil)\lceil\log(h+2)\rceil .
$$

Substitute in [forest_cost](#15_topological/4_main::prop::forest_cost) and use $Q_t=2^{\lceil\log(t+2)\rceil^2}$. The resulting constants are independent of $n,h$ and the presentation. $\blacksquare$

---

<a id="15_topological/4_main::thm::topological"></a>`thm::topological` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform), [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion)

**Theorem (Graph canonical labeling with an excluded topological minor).**
There is a deterministic algorithm which, given one finite simple undirected graph $G$ on $n$ vertices by adjacency lists, returns a graph $C(G)$ on $[n]$, an isomorphism $\lambda_G:G\to C(G)$ and at most $(n+1)^2$ generators of $\operatorname{Aut}(G)$. For all graphs $G,G'$,

$$
                    C(G)=C(G')\quad\Longleftrightarrow\quad G\simeq G'.
$$

For every $h\ge3$, on graphs containing no subdivision of $K_h$ its worst-case bit complexity is

$$
                            h^{O(\log h)}n^{O(1)}\qquad(n\ge2).
$$

The algorithm requires neither $h$ nor a decomposition of the graph.

**Proof.**

Use [program](#15_topological/4_main::def::program) and [forest_cost](#15_topological/4_main::prop::forest_cost). For $h\ge3$ we have $\lceil\log(h+2)\rceil\le3\log h$. For $n\ge2$ use $n+2\le2n$ and absorb the absolute constant into a power of $n$ in [strict](#15_topological/4_main::prop::strict). This proves the bound for every admissible $h$ with one and the same program. $\blacksquare$

---

<a id="15_topological/4_main::cor::forbidden"></a>`cor::forbidden` << [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Corollary (An arbitrary excluded graph).**
If any simple graph on $h\ge3$ vertices is excluded as a topological minor, the same algorithm runs in $h^{O(\log h)}n^{O(1)}$ bit operations for $n\ge2$. It takes polynomial time whenever $\log h=O(\sqrt{\log n})$.

**Proof.**

A subdivision of $K_h$ contains a subdivision of every simple graph on $h$ vertices by retaining just the required paths, including all branch vertices. Apply [topological](#15_topological/4_main::thm::topological). In the stated range $\log^2 h=O(\log n)$, so the parameter factor is polynomial in $n$. $\blacksquare$

---

<a id="15_topological/4_main::cor::degree"></a>`cor::degree` << [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Corollary (Maximum degree).**
For graphs of maximum degree at most $d\ge1$, the algorithm takes $d^{O(\log d)}n^{O(1)}$ bit operations for $n\ge2$.

**Proof.**

Every branch vertex of a subdivision of $K_{d+2}$ has at least $d+1$ neighbors. Apply [topological](#15_topological/4_main::thm::topological) with $h=d+2$. For $d\ge2$ use $\log(d+2)\le2\log d$. For $d=1$ the parameter factor is absolute and $n\ge2$. This recovers the complexity of the independent degree proof in [main](../12_graph/1_main.md#12_graph/1_main::thm::main). The two algorithms may select different labeled copies. $\blacksquare$

---

<a id="15_topological/4_main::cor::colors"></a>`cor::colors` << [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [15_topological/3_assembly::def::answer](3_assembly.md#15_topological/3_assembly::def::answer), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Fixed color names).**
For graphs with named vertex colors and a named color on each orientation of every edge, the same output respecting colors is computable in $2^{O(\log^2(h+2))}N^{O(1)}$ bit operations when $K_h$ is excluded topologically. Here $N\ge2$ includes the graph and the explicit names.

**Proof.**

Run the structural tests on the underlying graph. Use the colored answers of [piece](3_assembly.md#15_topological/3_assembly::prop::piece) and sort components including their ordered arc colors. All local names can be ranked and restored by sorting. Every answer passed between pieces has length polynomial in $N$, so the counting argument of [forest_cost](#15_topological/4_main::prop::forest_cost) and the parameter estimate of [strict](#15_topological/4_main::prop::strict) apply. $\blacksquare$
