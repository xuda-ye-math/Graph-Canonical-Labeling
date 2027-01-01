---
namespace: 9_structure/5_propagation
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/4_strings.md
  - ../8_restriction/2_search.md
  - 1_factors.md
  - 2_individual.md
  - 3_links.md
  - 4_roots.md
---

# Realizing the rooted information by a single element

The rooted calculation permits changes of coordinates away from the root. It remains to show that when every rooted test succeeds these changes can be made by inner automorphisms coming from the same element of the selected layer.

<a id="9_structure/5_propagation::lem::propagate"></a>`lem::propagate` << [9_structure/4_roots::def::rooted](4_roots.md#9_structure/4_roots::def::rooted), [9_structure/3_links::def::links](3_links.md#9_structure/3_links::def::links), [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer)

**Lemma (Realizing all the forced maps).**
Assume $X/S$ and $Y$ are fixed, and the table $V/S$ of independent $S$-orbits of rooted objects is fixed. Then $X^G=X^S$.

**Proof.**

Fix $g\in G$. At each original row $i$ take $s^{(i)}\in S$ with $X_i^{s^{(i)}g}=X_{i^g}$ by [projection](../8_restriction/2_search.md#8_restriction/2_search::lem::projection). In particular $s^{(i)}g$ implements all the edge equations of that row, since it conjugates the row stabilizer to the required stabilizer.

Work in one connected component and choose a root $D_0$. By fixedness of $V/S$ there is an element $u\in S$ such that $ug$ realizes a match of the rooted object at $D_0$ to the one at $D_0^g$. On the skeleton $ug$ acts by $g$. Let $\phi_D$ be the maps forced by [forced](4_roots.md#9_structure/4_roots::lem::forced) for this match. Read the maps in the original coordinates, so they are group isomorphisms. At the root $\phi_{D_0}g_{D_0}^{-1}$ is inner.

For $e=(i,D,E)$ let $b_D,b_E$ be the endpoint maps of $s^{(i)}g$. Comparing the two solutions of the edge equation gives

$$
               \theta_e^X(\phi_E b_E^{-1})
                        =(\phi_D b_D^{-1})\theta_e^X .
$$

Both $b_Dg_D^{-1}$ and $b_Eg_E^{-1}$ are inner because $s^{(i)}\in S$. An isomorphism carries one inner group onto the other by conjugation. Therefore $\phi_Dg_D^{-1}$ is inner if and only if $\phi_Eg_E^{-1}$ is inner. Connectivity proves this at all vertices, including an isolated root.

Choose $n_D\in D$ inducing $\phi_Dg_D^{-1}$ at every vertex. The product of these elements followed by $g$ gives all the maps $\phi_D$ at once. The rooted match includes every edge, also parallel edges and reverse directions. The equality of letter maps implies equality of the original isomorphisms by [compute_links](3_links.md#9_structure/3_links::lem::compute_links).

The vertex sets of the components are disjoint, so all choices define one $n\in S$. By [link_test](3_links.md#9_structure/3_links::lem::link_test) we have $X^{ng}=X$. In the right action this gives

$$
                            X^{g^{-1}}=X^n.
$$

As $g^{-1}$ runs through $G$, this proves $X^G\subseteq X^S$. The reverse inclusion holds since $S\le G$. $\blacksquare$

---

<a id="9_structure/5_propagation::lem::inner_choice"></a>`lem::inner_choice` << [9_structure/3_links::def::edge](3_links.md#9_structure/3_links::def::edge), [9_structure/3_links::def::links](3_links.md#9_structure/3_links::def::links), [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Choosing the edge labels under the inner group).**
Under the fixedness assumptions on $X/S$ and $Y$, a canonical table in the $S$-orbit of $X$ and a witness in $S$ can be computed in deterministic time polynomial in $Q_dN$, with no further selection requests on large groups.

**Proof.**

The group $S$ fixes every vertex and row, and its inner actions at each vertex preserve each of its simple direct factors. For each edge the matching of simple factors and the skeleton are constant throughout this orbit. Fix an order on the edges and on the matched factors at their ends from these data.

Represent each simple isomorphism by its bijection of compact letter sets. For a fixed pair of factors the two coordinates move by the actual left and right images of the current subgroup of $S$, as follows from [link_test](3_links.md#9_structure/3_links::lem::link_test). The graph of the letter bijection has binary domain of size at most $(3d\log d)^2$. Apply [graphs](../2_groups/4_strings.md#2_groups/4_strings::lem::graphs) and [short](../2_groups/4_strings.md#2_groups/4_strings::thm::short) to choose its image, retaining the full preimage of the target stabilizer in the current subgroup. Move the original table by a witnessing element and proceed to the next pair. The choices use the actual joint image even when the two projections are dependent.

All chosen labels together determine the resulting table within the orbit, by [link_test](3_links.md#9_structure/3_links::lem::link_test) with the identity on the skeleton. If there are no edges this already holds before any move. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) this is a canonical choice in the $S$-orbit. The number of simple arrow tests is at most $|I|\,|\mathcal D|^2\log|K|$, and the actions are re-evaluated on the fixed cover, so all costs are polynomial in $Q_dN$. $\blacksquare$

---

<a id="9_structure/5_propagation::prop::nonabelian"></a>`prop::nonabelian` << [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (One step for a kernel with trivial radical).**
Suppose $K\ne1$ has trivial solvable radical. For $m=|I|$ the search uses at most one descent with a strictly larger denominator. The next row set, if needed, is $I$ or $\mathcal D$ and the action on it is through $P_0$. Apart from the descent the number of permitted local requests is $(s+m+d+2)^{O(1)}$, with other work and individual request lengths polynomial in $Q_dN$.

**Proof.**

Test first whether $X$ is fixed. If so return that fact. Take $S$ from [layer](1_factors.md#9_structure/1_factors::def::layer) and test $X/S$. If it moves, descend once by [projection](../8_restriction/2_search.md#8_restriction/2_search::lem::projection) and return the restriction. Otherwise form the individual records by [individual_records](2_individual.md#9_structure/2_individual::lem::individual_records). When their table moves, [individual_choice](2_individual.md#9_structure/2_individual::lem::individual_choice) either finishes here or uses one descent on vertices and returns.

In the remaining case [diagonals](3_links.md#9_structure/3_links::lem::diagonals) and [compute_links](3_links.md#9_structure/3_links::lem::compute_links) apply. Form the rooted records by [roots](4_roots.md#9_structure/4_roots::prop::roots). If $V/S$ moves, use [descent_rule](../8_restriction/2_search.md#8_restriction/2_search::lem::descent_rule) on it and return. If it is fixed, [propagate](#9_structure/5_propagation::lem::propagate) and [inner_choice](#9_structure/5_propagation::lem::inner_choice) give a canonical choice for the whole $G$-orbit. Recover the full restriction in $G$ by [target](../8_restriction/2_search.md#8_restriction/2_search::lem::target).

The per-stage counts just proved are polynomial in the asserted parameters because $|\mathcal D|\le\log|K|\le2\log(s!)$. The return immediately after any descent is part of the algorithm. All tests of movement are generator tests on explicit data. At a descent use [alphabet](../8_restriction/2_search.md#8_restriction/2_search::lem::alphabet) for the new table. $\blacksquare$
