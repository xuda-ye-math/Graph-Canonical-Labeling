---
namespace: 10_abelian/1_translations
imports:
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
  - ../4_tables/1_records.md
  - ../7_vectors/6_affine.md
  - ../8_restriction/1_blocks.md
  - ../8_restriction/2_search.md
---

# Independent row translations and the common shift

When the block kernel has a nontrivial solvable radical we use an elementary abelian layer. Its separate actions on the rows give a linear space of coordinates. Taking the quotient by the common action leaves one affine point.

<a id="10_abelian/1_translations::def::translations"></a>`def::translations` << [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Definition (An elementary abelian layer).**
Suppose the solvable radical of $K$ is nontrivial. It is characteristic in $K$ and therefore normal in $G$. By [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) choose a minimal nontrivial $G$-normal subgroup $S$ contained in this radical. Use a fixed choice from the group data. It is abelian since its derived subgroup is proper and characteristic, and elementary abelian since its primary subgroups and its subgroup of elements killed by the prime are characteristic. Write $S$ additively over $\mathbb F_p$, where $p\le d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure).

Apply [projection](../8_restriction/2_search.md#8_restriction/2_search::lem::projection) first. If $X/S$ moves, descend once on that table and return. For the rest of this construction assume $X/S$ fixed. Thus at each index $i$ the set of records obtainable from $X_i$ using $S$ is fixed across the whole input orbit.

---

<a id="10_abelian/1_translations::lem::origins"></a>`lem::origins` << [def::translations](#10_abelian/1_translations::def::translations), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Common origins in every row).**
Choose one origin $o_i$ in each of the fixed row orbits and write $J_i=\operatorname{Stab}_S(o_i)$. The coordinates of the table in

$$
               U=\bigoplus_{i\in I}S/J_i
$$

are uniquely specified by $X_i=o_i^{s_i}$ and $v_X=(s_i+J_i)_i$. The group $G$ acts affinely on $U$ and its restriction to $S$ is the common translation by

$$
                  \delta(s)=(s+J_i)_{i\in I}.
$$

The origins, coordinates and generator actions are computable in time polynomial in $Q_dN$.

**Proof.**

For an original row $U_\tau a$, take the least lifted permutation of the coset $U_\tau S a=U_\tau a S$ and let its image be $r_i$. Set $o_i=(\tau,U_\tau r_i)$. This is an actual row in the given orbit and depends only on the projected row. Compute

$$
    J_i=S\cap r_i^{-1}U_\tau r_i,\qquad
    s_i\in S\cap r_i^{-1}U_\tau a
$$

by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport), using the multiplicative group notation for these operations. The possible $s_i$ are exactly one coset of $J_i$, giving the asserted coordinate. Obtain elementary abelian coordinates by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations).

For $g\in G$ put $j=i^g$. Fixedness of the projected table gives $o_i^g=o_j^{u_i(g)}$ for some $u_i(g)\in S$. Compute such a row translation by the same intersection. Since $S$ is abelian, the stabilizer in $S$ of every member of a row orbit is the same. Thus $J_i^g=J_j$ and the update is

$$
                   s_i+J_i\ \longmapsto\
                         s_i^g+u_i(g)+J_j .
$$

Here $s_i^g=g^{-1}s_i g$ denotes conjugation on $S$. The updates compose because the coordinates identify the product of the row orbits bijectively with $U$ and the row action composes. Every $s\in S$ fixes indices and acts by $\delta(s)$. $\blacksquare$

---

<a id="10_abelian/1_translations::lem::common"></a>`lem::common` << [def::translations](#10_abelian/1_translations::def::translations), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (The point that remembers a common translation).**
On $W=U/\delta(S)$ the affine action factors through $\bar G=G/S$. The point $w_X=v_X+\delta(S)$ distinguishes precisely the common $S$-orbits of tables with the fixed row orbits. If $w_X$ is fixed then a canonical table and a witness are obtained by linear equations, and the full restriction for a moving $X$ needs no further selection requests.

**Proof.**

The linear action on $U$ carries $\delta(s)$ to $\delta(s^g)$ by [origins](#10_abelian/1_translations::lem::origins). The action on $W$ is therefore defined and $S$ acts trivially. Two coordinate vectors differ by a member of $\delta(S)$ exactly when a single $s$ moves one table to the other. This proves the assertion.

When $w_X$ is fixed the whole $G$-orbit equals the $S$-orbit. Choose a fixed lift $v_*$ of the given point in $U$ using a linear section from the fixed coordinates. Solve $\delta(s)=v_*-v_X$. The table moved by $s$ has the prescribed coordinates and is canonical. Use [target](../8_restriction/2_search.md#8_restriction/2_search::lem::target) in $G$ for its full stabilizer. Empty rows or zero spaces cause no difficulty. $\blacksquare$

---

<a id="10_abelian/1_translations::lem::moving_source"></a>`lem::moving_source` << [def::translations](#10_abelian/1_translations::def::translations), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks)

**Lemma (The source of the linear part).**
For nonempty $I$ the linear part on $W$ has a permutation source on $2s|I|$ points. The same bound holds under taking linear subquotients, subgroup restrictions and passage to acting images through which the linear representation factors.

**Proof.**

Use the construction of [YCL_10](../references.md#references::ref::YCL_10). Let $E$ be the preimage of $S$ in the original paired cover $\widetilde G$, so $R\le E\le K_0$ and $E/R=S$. Let $\Omega$ be the disjoint union of the two faithful point sets. On $I\times\Omega$ use the independent group $E^I$ and the simultaneous permutations

$$
                      (i,a)^h=(i^h,a^h)
                               \quad(h\in\widetilde G).
$$

The simultaneous group is a copy of $\widetilde G$ since $I$ is nonempty. Both $E^I$ and $R^I$ are normal in the group generated by it and $E^I$. The section $E^I/R^I$ is elementary abelian. The simultaneous group acts by moving the indices and conjugating values, giving the desired sum $S^I$.

Quotient first by $\bigoplus_i J_i$ and then by $\delta(S)$. The indicated subspaces are invariant at the respective stages by [origins](#10_abelian/1_translations::lem::origins) and [common](#10_abelian/1_translations::lem::common). The resulting action factors through $\bar G$ and all further operations in the claim are allowed by [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source). This construction is needed for the linear part alone. $\blacksquare$

---

<a id="10_abelian/1_translations::lem::moving_point"></a>`lem::moving_point` << [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Preserving a nonfixed affine feature).**
Suppose a point in an affine action of $\bar G$ on a prime-field space moves, and the linear part has a given permutation source. One may find an equivariant moving feature on a nonzero simple linear subquotient with the same source bound, with polynomial work in the explicit data and $p$. The new affine action and the map on this orbit are fixed across orbit inputs.

**Proof.**

When the module is reducible choose a nonzero proper invariant subspace $B$ from the fixed linear representation by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Test the image of the point in the quotient by $B$ on generators. If it moves, use that quotient and its affine action. Otherwise the orbit lies in a fixed fiber $b+B$. Choose $b$ by a fixed section of the common quotient point and replace the point $x$ by $x-b$. The action on $B$ is

$$
                          z\longmapsto(b+z)^g-b .
$$

It is affine, and the translated point still moves. All choices use the common action and fixed values. The dimension decreases in either case. Recompute each affine map on a fixed basis of the current subquotient. There are at most the starting dimension many reductions and the linear source is preserved by [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source). $\blacksquare$
