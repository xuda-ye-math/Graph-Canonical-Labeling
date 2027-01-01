---
namespace: 15_topological/5_extensions
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../13_refinement/2_moments.md
  - ../13_refinement/4_parameter.md
  - ../14_attachments/3_orbits.md
  - 1_cores.md
  - 2_closure.md
  - 3_assembly.md
  - 4_main.md
---

# Boundary orbits and relational structures

The bound for an excluded subdivision used only the total boundary size. We give two further consequences. The first allows long boundaries. The second applies to relation symbols of arbitrary arity and uses only the original size test.

<a id="15_topological/5_extensions::def::blocks"></a>`def::blocks` << [15_topological/1_cores::def::piece](1_cores.md#15_topological/1_cores::def::piece), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule)

**Definition (Boundary classes of the marked piece).**
In each piece $(P,S)$ start ordinary color refinement with just the boundary bit. Refine to stability without splitting, ranking the signatures at each round in lexicographic order. Write $\mathcal B(P,S)$ for the resulting ordered list of classes inside $S$. Use the empty list when $S=\varnothing$.

Replace the test $|S|\le t$ in [rule](1_cores.md#15_topological/1_cores::def::rule) by the requirement that every member of $\mathcal B(P,S)$ have size at most $t$. Keep all other choices unchanged. Write $\tau(G)$ for the least successful $t\ge5$ in this version.

---

<a id="15_topological/5_extensions::thm::boundary"></a>`thm::boundary` << [def::blocks](#15_topological/5_extensions::def::blocks), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [15_topological/3_assembly::def::attachment](3_assembly.md#15_topological/3_assembly::def::attachment), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (A bound using boundary classes).**
The parameter $\tau(G)$ is a polynomial-time computable isomorphism invariant satisfying $\tau(G)\le\tau_{\mathrm{size}}(G)$. On every graph a canonical copy, a labeling and generators of the full automorphism group can be found in

$$
                           (Q_{\tau(G)}(n+2))^{O(1)}
$$

deterministic bit operations.

**Proof.**

The new test depends only on the marked piece. At a fixed threshold the cuts are unchanged wherever both tests pass, and every success for the size test gives success for the class test. Thus the search and counting proofs of [forest](1_cores.md#15_topological/1_cores::lem::forest) and [threshold](1_cores.md#15_topological/1_cores::prop::threshold) apply.

For the core numberings of [trials](2_closure.md#15_topological/2_closure::prop::trials), use consecutive intervals for the ordered boundary classes. Allow all permutations within each class and no exchange between classes. This is covariant because marked isomorphisms respect the ordered partition. The group belongs to $\widehat\Gamma_t$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure), even when $|S|>t$.

For a child with marked copy $T$ its actual boundary group $\Theta_T$ preserves every member of $\mathcal B(T,S_T)$ in the corresponding position coordinates. Its orbits therefore have size at most $t$. Keep the **actual** group $\Theta_T$ in each record. Apply [orbits](../14_attachments/3_orbits.md#14_attachments/3_orbits::thm::orbits) to the full trial data in place of the short-injection bound. Its cost is $(Q_tN)^{O(1)}$. The extension criterion of [extension](3_assembly.md#15_topological/3_assembly::lem::extension), the group recovery of [kernel](3_assembly.md#15_topological/3_assembly::lem::kernel) and the unpointing in [piece](3_assembly.md#15_topological/3_assembly::prop::piece) use only the exact record action. The count in [forest_cost](4_main.md#15_topological/4_main::prop::forest_cost) now proves the assertion. $\blacksquare$

---

<a id="15_topological/5_extensions::prop::example"></a>`prop::example` << [def::blocks](#15_topological/5_extensions::def::blocks), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [13_refinement/4_parameter::def::residual](../13_refinement/4_parameter.md#13_refinement/4_parameter::def::residual), [13_refinement/4_parameter::def::parameter](../13_refinement/4_parameter.md#13_refinement/4_parameter::def::parameter)

**Proposition (A strict separation).**
Let $m\ge8$. Join every vertex of a path $P_m$ to every vertex of an independent set $U$ of size $m$. Add two nonadjacent vertices $a,b$, each adjacent to the entire path and to its own $m$ private leaves. In the resulting graph $G_m$,

$$
      \tau(G_m)=5,\qquad
      \tau_{\mathrm{size}}(G_m)\ge m-1,\qquad t(G_m)\ge m-1.
$$

Both $G_m$ and its complement contain subdivisions of complete graphs of unbounded order as $m$ increases.

**Proof.**

1. **The root piece.** The path degrees are $m+3,m+4$. The other degrees are $m$ on $U$, $2m$ at the two centers and one on the leaves. Ordinary refinement separates the path by distance to its nearer endpoint, peeling successive pairs from the ends. The two centers form a class of size two. The diagonal colors of [diagonal](1_cores.md#15_topological/1_cores::def::diagonal) distinguish degrees by counting adjacent replacements. The centers are also equivalent by an automorphism, so their diagonal class is eligible. With either center as seed its pair closure contains both.

   For $5\le t<m-1$ any one seed leaves at least $m-1$ freely interchangeable vertices in $U$ and in each private leaf set. They remain together within each such set throughout pair closure. Indeed their transpositions preserve the initial pair colors and fix every vertex outside that set. As long as the twins remain together their class cannot be split at this threshold. Thus the whole interior fails, and no diagonal class containing leaves or vertices of $U$ can be chosen.

   Consequently the selected $X$ consists of path vertices or centers. The ordinary core consists exactly of the path and the centers. Individualizing $X$ can only refine the path and center classes just described. The untouched twin sets cannot split. Each vertex of $U$ now gives a child with the entire path as boundary. Each leaf gives one with its center as boundary.

2. **Two boundary tests.** At $t=5$ the path in each marked child is distinguished by its boundary bit. Its stable classes again have size at most two. Every child has a single interior vertex, so the class test succeeds. In contrast, at every $5\le t<m-1$ a boundary of size $m$ fails the size test.

3. **The earlier threshold and clique subdivisions.** Under the complementation rule of [residual](../13_refinement/4_parameter.md#13_refinement/4_parameter::def::residual), all center-to-path pairs disappear. All leaves have the same stable color by symmetry. The density between the centers and the leaves is exactly one half, so these edges remain. Thus two components are isolated stars. Every root choice in either star leaves at least $m-1$ indistinguishable leaves, proving the lower bound for [parameter](../13_refinement/4_parameter.md#13_refinement/4_parameter::def::parameter).

   For $q\le m$ with $\binom q2\le m$, choose $q$ path vertices and join each pair by a length-two path through a distinct vertex of $U$. These paths witness a subdivision of $K_q$. In the complement $U$ itself is a clique. $\blacksquare$

---

<a id="15_topological/5_extensions::def::relations"></a>`def::relations` << [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Listed relational structures).**
A finite relational structure has an explicitly given universe and a fixed ordered signature of named relations with arities. Each relation is a set of explicitly listed tuples. Isomorphisms preserve the names and all tuple positions. The Gaifman graph on the universe joins distinct elements that occur together in a tuple. Include the universe, the signature even for empty relations, all tuple entries and nullary data in the input length $N\ge2$. A canonical copy uses the universe $[n]$ and retains the full signature.

---

<a id="15_topological/5_extensions::cor::relations"></a>`cor::relations` << [def::relations](#15_topological/5_extensions::def::relations), [15_topological/1_cores::def::exclusion](1_cores.md#15_topological/1_cores::def::exclusion), [15_topological/3_assembly::def::answer](3_assembly.md#15_topological/3_assembly::def::answer), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Unbounded arity).**
On an explicitly listed finite relational structure whose Gaifman graph contains no subdivision of $K_h$, one can compute a canonical copy, a labeling onto it and generators of the full automorphism group in $2^{O(\log^2(h+2))}N^{O(1)}$ deterministic bit operations. The algorithm is independent of $h$.

**Proof.**

1. **Data in each piece.** Build the Gaifman graph in polynomial time. Keep the signature and the truth values of nullary relations globally. Apply [threshold](1_cores.md#15_topological/1_cores::prop::threshold) to the graph. As in [Ganz_topological](../references.md#references::ref::Ganz_topological), retain the induced subgraph of this original graph at every piece, even when some edges would disappear on forming the Gaifman graph from the retained tuples alone. Keep the nonnullary tuples supported in the piece. A child type now includes this marked graph and these relations. Its group preserves both kinds of data.

2. **Choosing the tuples.** Use [data](3_assembly.md#15_topological/3_assembly::def::data) with these richer child types. After choosing the graph and attachment records, take all tuples supported in the core, encoded in the selected core coordinates. Encode $(x_1,\ldots,x_l)$ by the subset $\{(i,x_i):1\le i\le l\}$ with the relation name fixed as a color. The position coordinate is fixed. Use only the maximum length of a tuple occurring in the core for this domain. Repeated entries cause no ambiguity.

   If there are no such tuples, skip this choice and keep the existing stabilizer. Otherwise normalize its generators on the ordered core by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Apply [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families) in this group, which belongs to $\widehat\Gamma_t$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Apply the witness also to the core numbering and all previous data. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) the new target stabilizer is exact for the combined data.

3. **Extension and cost.** Each nonempty tuple support is a clique. If it meets an interior $Z$ outside the core, the rest of its vertices lie in $Z\cup U_Z$. Otherwise it lies in the core. Thus the proof of [extension](3_assembly.md#15_topological/3_assembly::lem::extension) applies to the combined data, in both directions. On overlaps take the union of the copied tuple sets. Duplicates agree since each piece retained all tuples supported there. Use the new stabilizer for [trial](3_assembly.md#15_topological/3_assembly::lem::trial) and [kernel](3_assembly.md#15_topological/3_assembly::lem::kernel). Compare the complete relational data in [piece](3_assembly.md#15_topological/3_assembly::prop::piece) and when sorting connected components.

   Every automorphism of the original structure preserves its Gaifman graph, so discarding the auxiliary graph at the end leaves the full required group. Append the global nullary data even on an empty universe. Each stored answer has length polynomial in $N$, and the extra choice costs $(Q_tN)^{O(1)}$ per trial. The count of [forest_cost](4_main.md#15_topological/4_main::prop::forest_cost) and bound of [strict](4_main.md#15_topological/4_main::prop::strict) give the result. $\blacksquare$
