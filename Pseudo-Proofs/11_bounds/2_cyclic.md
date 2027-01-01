---
namespace: 11_bounds/2_cyclic
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../2_groups/4_strings.md
  - 1_local.md
---

# Irreducible linear images and the cyclic kernel

A small irreducible dimension does not give a short list of all group elements. We use a permutation action with an explicitly controlled kernel, followed by a sequence of binary strings whose lengths are controlled by the dimension, the number of copies and the degree parameter. All moves are made by pairs in the original group.

<a id="11_bounds/2_cyclic::def::small_linear"></a>`def::small_linear` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product)

**Definition (The linear input and its wreath product).**
Let $\Lambda\in\widehat\Gamma_d$ be an explicit permutation quotient supplied with a faithful irreducible linear action of dimension $m\ge1$ over $\mathbb F_p$, with $p\le d$. Take $W\le S_q$ in $\widehat\Gamma_d$ with $q\ge1$, and put $H=\Lambda\wr W$. Use the original covers of $\Lambda$ at each position and markers for the top action. We consider selection for $x\mapsto a^{-1}xb$ with a fixed subgroup of pairs $(a,b)\in P\le H^2$.

---

<a id="11_bounds/2_cyclic::lem::split"></a>`lem::split` << [def::small_linear](#11_bounds/2_cyclic::def::small_linear), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A permutation image with a structured kernel).**
One can find positive integers $b,u$ with $bu=m$, a permutation quotient $J\in\widehat\Gamma_d$ acting faithfully on a summand of dimension $u$, and an explicit embedding $\Lambda\hookrightarrow J\wr S_b$. There are normal subgroups $A\le C$ of $J$ with $A$ cyclic and $|C/A|\le u^2$. A permutation action of $J$ with kernel $C$ has degree at most

$$
                     u+u^2+3d(\log d)u^2\log p+1 .
$$

The constructions have cost polynomial in $Q_dN$ and depend only on the fixed group data.

**Proof.**

Use the cyclic splitting lemma of [YCL_11](../references.md#references::ref::YCL_11). On a faithful irreducible permutation quotient over the prime field it gives either the stated kernel and action or a transitive direct sum of at least two summands each irreducible for its stabilizer. In the latter case take the actual linear image of the stabilizer of one summand, quotienting its permutation cover by the linear kernel using [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). This image is a section of $\Lambda$ and stays in the class by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Continue on that image.

Transport each new decomposition to all current summands. It is independent as a set of the choice of transporter, since the stabilizer permutes the smaller summands. A stabilizer of a smaller summand preserves its parent, since two distinct parents intersect trivially. Thus the inductive irreducibility hypothesis holds at each split. The representative dimension at least halves each time. Use the original permutation cover restricted to the appropriate stabilizer and recompute matrices on the current subspaces. The data remain polynomial in the original dimensions, so the total cost is as stated.

At termination identify each summand with the first by a fixed transporter $r_i$ from the first to $i$. The transition of $g$ out of $i$ is the element of $J$ obtained by restricting $r_i g r_{i^g}^{-1}$ to the first summand. These transitions multiply by [product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product). Together with the permutation of summands they determine the matrix of $g$ and hence $g$. The constructed embedding uses the actual transitions. No order or composition bound on $S_b$ is required. $\blacksquare$

---

<a id="11_bounds/2_cyclic::lem::tuple"></a>`lem::tuple` << [def::small_linear](#11_bounds/2_cyclic::def::small_linear), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Lemma (Refining a tuple in a normal layer).**
Suppose the remaining variable is written in $B^t$ with $t\ge1$, for a normal subgroup $B\trianglelefteq J$. The current pairs act on this full product by

$$
            k\longmapsto a^{-1}k\widehat b=k^a e,\qquad
            e=a^{-1}\widehat b\in B^t ,
$$

where $a,\widehat b$ are in an ambient wreath product on the $t$ copies of $J$ and the two coordinates are homomorphisms of the allowed pair group. For a normal subgroup $B'\trianglelefteq J$ contained in $B$, one binary string choice on $t|B/B'|$ points fixes the tuple modulo $(B')^t$. For the full remaining subgroup one may reset the origin in $B^t$ to get the same form with $B'$ in place of $B$.

**Proof.**

Conjugation by $a$ permutes the $t$ copies and induces a bijection $\theta_{i,a}$ of the quotient values from position $i$ to $j=i^a$. Right translation then multiplies by $\bar e_j$ at the destination. Encode a tuple by the subset containing one pair $(i,v_i)$ for each position in the disjoint union of copies of $B/B'$. The point action is

$$
                     (i,v)\longmapsto (j,v^{\theta_{i,a}}\bar e_j).
$$

All levels and quotients are preserved by the linear part of the formula, namely conjugation on the product. The formula for two successive pair actions is that of their product on $B^t$. Each individual quotient value occurs in a full tuple, and the index permutation composes, so it is a genuine action on this point set. It is defined even on tuples outside the subset realized by the original group.

Enumerate quotient values with lifts by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) and [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The string domain has $t|B/B'|$ points. Select the indicator string and lift its full transporter to the original pair group. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) retain the full target stabilizer. Move the actual member by that transporter, thereby updating its tuple $k$.

Choose a fixed lift $k_0\in B^t$ of the selected residue tuple. Write $w=k k_0^{-1}\in(B')^t$. The remaining action on $w$ is

$$
                w\longmapsto a^{-1}w(k_0\widehat b k_0^{-1}).
$$

Stabilization of the residue tuple means $a^{-1}k_0\widehat b k_0^{-1}\in(B')^t$. This gives the same form for the next step. The lift only changes coordinates in the ambient product. The witness that moved the original member was in the allowed pair group. $\blacksquare$

---

<a id="11_bounds/2_cyclic::prop::direct"></a>`prop::direct` << [def::small_linear](#11_bounds/2_cyclic::def::small_linear), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string), [11_bounds/1_local::def::scale](1_local.md#11_bounds/1_local::def::scale)

**Proposition (Binary strings for an irreducible linear image).**
A canonical image under the pairs of the linear input and all maps to it reduce to at most $2+m^2\log p$ binary string requests under groups in $\widehat\Gamma_d$. The domains have size polynomial in $m+q+d+2$. The local work and individual request lengths are polynomial in $Q_dN$. For short $m,q$ the entire calculation takes $(Q_dN)^{O(1)}$ time, including for $D(H)$ and double coset selection on sections.

**Proof.**

1. **The first projection.** Adapt the tuple calculation and summand embedding of [YCL_11](../references.md#references::ref::YCL_11), choosing every residue and retaining all maps. Use [split](#11_bounds/2_cyclic::lem::split) and view $H$ inside a wreath product on $t=bq$ copies of $J$ with the induced permutation of these copies. The action on direct summands and outer positions, together with the indicated action of $J$ at each summand, gives a permutation domain of size at most

   $$
       q+bq\big(2+u+u^2+3d(\log d)u^2\log p\big).
   $$

   The markers record all position moves, so its kernel in $H$ is $H\cap C^t$. Canonize the induced permutation by [graphs](../2_groups/4_strings.md#2_groups/4_strings::lem::graphs) for the actual projected pairs and keep the full preimage of the target stabilizer in $P$.

2. **The first reset.** Choose $x_0\in H$ as a fixed lift of the target permutation using [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). For the actual, now moved member $x$ put $k=x x_0^{-1}\in C^t$. For a retained pair $(a,b')$ define $\widehat b=x_0 b' x_0^{-1}$. The induced action on $k$ is $k\mapsto a^{-1}k\widehat b$. Its offset $a^{-1}\widehat b$ is in $C^t$ since these pairs preserve the first projection. Apply [tuple](#11_bounds/2_cyclic::lem::tuple) with $(B,B')=(C,A)$, using $|C/A|\le u^2$.

3. **Cyclic quotients.** At each subsequent step with nontrivial cyclic $B$ choose the least prime $\ell$ dividing $|B|$ and use $B'=B^\ell$. This subgroup is characteristic in $B$, normal in $J$ and of index $\ell$. The prime is at most $d$ since $J\in\widehat\Gamma_d$. Compute it by trial division.

   On the cover of $J$ take the $\ell$th powers of lifts of generators of $B$ and adjoin the denominator. Apply [tuple](#11_bounds/2_cyclic::lem::tuple) and repeat until the subgroup is trivial. There are at most $\log|A|\le u^2\log p$ such steps since $J$ embeds in $\operatorname{GL}_u(p)$.

4. **Return to the actual group.** The final residue is the identity. The earlier fixed lifts determine every coordinate in the ambient product, so injectivity makes the moved member unique. All successive choices were on actual orbits in the preceding fibers, giving a canonical member and its complete pair transporter. Combine the successive origins into a single element of the ambient product by multiplication, always storing lifts on the same covers of $J$. Recompute the actual subgroup of pairs on the original cover after each step. No general intersection in the ambient wreath product is used.

   There is one permutation graph, one layer $C/A$ and at most $u^2\log p$ cyclic layers. Their point sets have polynomial size in $m+q+d+2$ by the degree bound and the indices above. Each action is given by a subgroup of $H^2$, so its image belongs to the class by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) and [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath).

   For short $m,q$ apply [short_cost](1_local.md#11_bounds/1_local::lem::short_cost) on each domain. The data for the projected actions, fixed lifts and pair groups have size polynomial in $Q_dN$ throughout. For independent sides this gives $D(H)$, and [pullback](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pullback) handles sections. $\blacksquare$
