---
namespace: 8_restriction/1_blocks
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../4_tables/1_records.md
---

# A double coset on a partitioned domain

First choose the induced permutation of the blocks. The information left within each block is a bijection. Independent choices of these bijections could destroy the relations between them, so the algorithm retains the full group of pairs acting on the list.

<a id="8_restriction/1_blocks::def::blocks"></a>`def::blocks` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Definition (Block action and local groups).**
Fix a faithful $H\le S_s$ in $\widehat\Gamma_d$, with $s\ge1$, a fixed $H$-invariant partition $\mathcal B$ into nonempty blocks and fixed $A,B\le H$. Let $P=\pi(H)$ be the induced permutation group on $\mathcal B$. For each block $\alpha$ let $L_\alpha$ be the image of its setwise stabilizer $H_\alpha$ on $\alpha$. It is given its inherited point order. We seek a member of $AxB$ depending only on that double coset and the fixed data.

A paired cover is a subgroup $\widetilde G\le H^2$ in which both coordinates of each pair induce the same block permutation. Let $P_0\le P$ be that common image and $K_0$ its kernel. For each $\alpha$ put

$$
      F_\alpha=\ker(K_0\longrightarrow L_\alpha^2).
$$

These are normal in $K_0$, are permuted by $\widetilde G$ according to the blocks and have trivial intersection. Indeed an element of the intersection fixes every point in both coordinates.

---

<a id="8_restriction/1_blocks::lem::reset"></a>`lem::reset` << [def::blocks](#8_restriction/1_blocks::def::blocks), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Removing the selected block permutation).**
The original task reduces to one request for $D(P)$ and canonical selection for a list of block bijections under a paired cover. The other work is polynomial in $Q_dN$.

**Proof.**

Use $D(P)$ for $\pi(A)\pi(x)\pi(B)$ and denote the selected member by $p$. Recover a pair in $A\times B$ sending $\pi(x)$ to $p$ and the whole stabilizer $L$ of $p$ there by [pairs](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pairs) and [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). These groups satisfy [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Move $x$ by that pair to $x_1$. The remaining attainable members over $p$ are exactly the orbit under $L$ by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber).

Take a fixed lift $r$ of $p$ in $H$ by choosing the least member of its fiber. Write

$$
  z=x_1r^{-1}\in\ker\pi,\qquad
  \widetilde G=\{(a,r b r^{-1}):(a,b)\in L\}.
$$

The identity $\pi(a)^{-1}p\pi(b)=p$ gives the paired condition. Multiplication on the right by $r^{-1}$ identifies the remaining action with

$$
               z\longmapsto a^{-1}z(r b r^{-1}).
$$

Thus the restrictions $z|_\alpha$ are bijections of the individual blocks, transported together by the paired action. A selected list uniquely determines the moved $z$, and multiplying by $r$ restores a member of the original double coset. The paired group, the lift $r$ and its presentation are common to all orbit inputs since $p$ is common. $\blacksquare$

---

<a id="8_restriction/1_blocks::lem::block_records"></a>`lem::block_records` << [def::blocks](#8_restriction/1_blocks::def::blocks), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Encoding a list without losing its orbit).**
For any fixed paired cover, the named restrictions $(\alpha,z|_\alpha)$ can be encoded equivariantly and injectively by a table with one record per block in $\widetilde G$. There are at most $|\mathcal B|$ requests for $D(L_\alpha^2)$ at reference blocks, and the other work is polynomial in $Q_d N$.

**Proof.**

Choose a reference $\alpha_0$ in each block orbit of $\widetilde G$. Move each named restriction to its reference using a block transporter. The result belongs to $L_{\alpha_0}$ because it is the restriction of a moved member of $\ker\pi$. Under the full stabilizer $\widetilde G_{\alpha_0}$ its action is

$$
               u\longmapsto a_0^{-1}u b_0,
                \qquad (a_0,b_0)\in P_{\alpha_0}\le L_{\alpha_0}^2,
$$

where $P_{\alpha_0}$ is the actual joint restriction image. Use [pairs](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pairs) and lift the full answer by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Include the reference block in the target $w$. A change of pretransport is absorbed by $\widetilde G_{\alpha_0}$. If $t$ was the total transporter, store

$$
                       (w,\widetilde G_w t^{-1}).
$$

By [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records) the content is lossless and right multiplication is the update. The table row moves by the common block permutation, so the table determines the original list and all its moves. These procedures use the generators of the setwise stabilizer of a single block, obtainable as a point stabilizer on the given block action. $\blacksquare$

---

<a id="8_restriction/1_blocks::lem::block_restart"></a>`lem::block_restart` << [def::blocks](#8_restriction/1_blocks::def::blocks), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table)

**Lemma (Returning to the paired cover).**
Assume a procedure for one strict restriction on a nonfixed table of [block_records](#8_restriction/1_blocks::lem::block_records) with its current paired cover. It suffices to invoke it at most $2\log|H|$ times, rebuilding the table after each restriction. With at most one additional construction of the table and polynomial work per step this solves the original selection after [reset](#8_restriction/1_blocks::lem::reset).

**Proof.**

Test whether the group fixes the table by testing its generators. By injectivity this is equivalent to fixing $z$. Otherwise move the actual $z$ by the witness for a strict restriction and replace the paired cover by the resulting target subgroup. It is again a paired cover for the same partition. The transformation rule passes from the table to $z$ by equivariance. Recompute the subgroup data by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) before forming a fresh table.

By [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart) these new problems agree on orbit inputs, and each strict step halves the order of a subgroup initially of order at most $|H|^2$. At a singleton the actual remaining $z$ is common to all such inputs. Return it multiplied by the fixed $r$ of [reset](#8_restriction/1_blocks::lem::reset). $\blacksquare$
