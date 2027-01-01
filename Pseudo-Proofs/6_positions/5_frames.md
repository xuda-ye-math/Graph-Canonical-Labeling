---
namespace: 6_positions/5_frames
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/4_separation.md
  - 1_problem.md
  - 4_rows.md
---

# Frames and the remaining labels

A collection of batches can be canonized independently before the requirement of a common label is imposed. We choose enough batches that their common stabilizer fixes the cyclic subspace under every perfect subgroup of sufficiently small movement. This leaves a single further problem at the current positions.

<a id="6_positions/5_frames::def::frame"></a>`def::frame` << [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/4_rows::def::batch](4_rows.md#6_positions/4_rows::def::batch)

**Definition (Active positions and frame rows).**
In the label model choose a set $I$ of active listed positions. The other listed positions and the solvable domain are passive. Give each active position a matrix representation

$$
       \eta_i:G_i\to\mathrm{GL}(V_i),\qquad
       V_i=\mathbb F_{Q_i}^{\,n_i},\qquad
       \ker\eta_i\le Z(G_i),
$$

where each $Q_i$ is a power of $p$ and $n_i\ge1$. For fixed positive integers $r_0,t$ and an absolute constant $C_*$ require

$$
 \begin{aligned}
       r_0&\ge\max(3,\lceil\log(s+2)\rceil),&1&\le t\le r_0,\\
       n_i\lceil\log Q_i\rceil&\le r_0,&
       \log|G_i|&\le C_* n_i^2\log Q_i .
 \end{aligned}
$$

For any batch $B\subseteq I$, a frame is an ordered list of at most $4t$ marks. A mark specifies a position $i\in B$, a choice of $V_i$ or its dual, and an element of that space. On a form $\lambda$ the matrix $g$ acts by $\lambda^g(v)=\lambda(vg^{-1})$. Allow zero marks, repetitions and the empty list. A row consists of a frame followed by an empty test or an ordered tuple of at most fourteen additional vectors in one position of $B$, specifying that position. Use every such row, as in [YCL_18](../references.md#references::ref::YCL_18). The test may be in a position not used by the frame.

---

<a id="6_positions/5_frames::def::gap"></a>`def::gap` << [def::frame](#6_positions/5_frames::def::frame)

**Definition (Movement gap).**
Write $[V,Y]$ for the span of the differences $vy-v$ and $V^Y$ for the common fixed space in a matrix action. For $Y$ on the current labels with projections $Y_i$, put

$$
 \begin{aligned}
      \operatorname{mov}_V(Y)&=\dim[V,Y]+\operatorname{codim}_V V^Y,\\
      g_I(Y)&=\sum_{i\in I}\operatorname{mov}_{V_i}(\eta_i(Y_i)).
 \end{aligned}
$$

Use each space's own field. Call $Y$ eligible if it is perfect, is trivial on all passive positions including the solvable domain, and has $g_I(Y)\le4t$. A label group has the **movement gap** if its only eligible subgroup is trivial.

---

<a id="6_positions/5_frames::lem::separation"></a>`lem::separation` << [def::frame](#6_positions/5_frames::def::frame), [def::gap](#6_positions/5_frames::def::gap), [6_positions/4_rows::def::rows](4_rows.md#6_positions/4_rows::def::rows), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Lemma (What the selected batches fix).**
Take a fixed family of nonempty batches containing, between them, every nonempty set of at most $4t$ active positions as a subset of some batch. Canonize their batch objects under a common label. Suppose $a$ transports the family to its selected target and $S$ is the full target stabilizer in $H$. Then every eligible $Y\le S$ fixes $X'=(xC)^a$.

**Proof.**

Put $x'=x\rho(a)$, so $X'=x'C$. The family at $x'$ represents the selected target by equivariance of [action](4_rows.md#6_positions/4_rows::lem::action). At any active position with trivial matrix image, the perfect group $Y_i$ lies in a central kernel and is therefore trivial. Every other position contributes at least one to $g_I(Y)$. A nontrivial $Y$ consequently has its entire support in some batch $B$ of the family.

Use the span $U=U_{x'}$ and the corrected data for this one batch. Its first entry is preserved by $Y$, giving $Y\le H_1\cap K_B$. For each $y\in Y$ and each row $\xi$, stability of the complete object gives

$$
               (x'A_\xi)s(y)=x'A_{\xi^y},\qquad
               x's(y)\in x'A_{\xi^y}.
$$

Select an operator in $A_{\xi^y}$ agreeing with $s(y)$ on $x'$. Both operators commute literally with the original lifts of $D_B^0$ on $U$, by [align](4_rows.md#6_positions/4_rows::lem::align) and the definition of the row algebras. Agreement on $x'$ implies agreement on the spanning family $x'\rho(D_B^0)$. Since $y$ permutes the rows, this proves

$$
                         s(Y)\subseteq\bigcap_\xi A_\xi .
$$

We give the separation argument of [YCL_20](../references.md#references::ref::YCL_20) to specify which hypotheses remain valid after canonizing the family. Work in $\Pi=H_1\cap K_B$. Mark bases of the difference spaces $[V_i,\eta_i(Y_i)]$ and of the annihilators of the fixed spaces $V_i^{\eta_i(Y_i)}$. Their total length is $g_I(Y)$. Let $L$ be the frame stabilizer in $\Pi$. For the matrices $y_i,\ell_i$ at one position of $y\in Y,\ell\in L$, the vector and form conditions give respectively

$$
                   (y_i-1)(\ell_i-1)=0,\qquad
                   (\ell_i-1)(y_i-1)=0 .
$$

Indeed $\ell_i$ fixes all differences, and the image of $\ell_i-1$ is in the fixed space of $Y_i$. The matrix images commute. The common kernel of these matrix actions on $\Pi$ is central, since all complementary labels are trivial there. Thus the label commutator with each $\ell$ is a homomorphism on $Y$ into an abelian group. Perfection gives actual commutation of $Y$ and $L$.

For the given frame let $\mathcal L$ be the family of stabilizers in $\Pi$ after the additional tests, including $L$. If a subgroup $D\le L$ maps onto a nonabelian simple group, its intersection with the common matrix kernel is killed. The resulting map factors through one matrix projection. In fact if every projection kernel had full image, their intersection would too, by repeatedly taking commutators of normal subgroups with full image. The intersection is trivial on the matrix image.

The fourteen-vector lemma of [YCL_18](../references.md#references::ref::YCL_18) gives a test in that position for which the image of the pointwise stabilizer is proper. Pulling back gives $L'\in\mathcal L$ cutting down the image of $D\cap L'$.

Apply [separate_units](../3_algebra/4_separation.md#3_algebra/4_separation::prop::separate_units). Its group hypotheses are a perfect subgroup commuting with $L$ and the preceding proper-image test on every **nonabelian** simple quotient of every subgroup of $L$. A nontrivial perfect image has such a quotient, which is why no test for cyclic simple quotients is needed.

The lifts must normalize a unital algebra and multiply modulo its units. They do so here for $A_0$. For each $L'\in\mathcal L$ the algebra $\sum_{\ell\in L'}s(\ell)A_0$ is exactly the corresponding row algebra, containing $s(Y)$. The conclusion is $s(Y)\subseteq A_0^\times$.

Each unit obtained in this way lifts to a preserving $C$-unit by [align](4_rows.md#6_positions/4_rows::lem::align). Undoing its correction shows $x'\rho(y)\in x'C^\times$ and proves the assertion. The argument is performed on the span at $x'$ of just the chosen batch. There is no need for a common correcting unit across distinct batches. $\blacksquare$

---

<a id="6_positions/5_frames::lem::residual"></a>`lem::residual` << [def::frame](#6_positions/5_frames::def::frame), [def::gap](#6_positions/5_frames::def::gap), [6_positions/4_rows::def::rows](4_rows.md#6_positions/4_rows::def::rows), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Lemma (A single residual problem).**
Under the hypotheses and notation of [separation](#6_positions/5_frames::lem::separation), assume that the family target is chosen canonically. Let $K$ be generated by all eligible subgroups of $S$. In $2^{O(r_0(t+1))}N^{O(1)}$ bit operations one can compute $K\trianglelefteq S$ and $J\le S$ with $S=KJ$ and $K\cap J$ nilpotent. Then $J$ has the movement gap. One cyclic answer for $X'$ in $J$ suffices for the full answer at the current node.

**Proof.**

The set of eligible subgroups is closed under conjugation in $S$ by the movement formula and the passive kernel condition. Its generated group $K$ is normal and perfect. Compute the passive kernel $S_0$ in $S$ and its image $\bar S_0$ under the active matrices. The projection has central kernel. In $\bar S_0$ consider the following groups for every frame $\xi$ of length at most $4t$ on all the active positions. Let $U_i$ be the span of the marked vectors and $A_i$ the annihilator of the marked forms at $i$. Take

$$
       \bar S_0[\xi]=
          \{g\in\bar S_0: V_i(g_i-1)\subseteq U_i,\
                           A_i(g_i-1)=0\text{ for every }i\}.
$$

These are point stabilizer conditions on bases of $U_i^\perp$ in the dual and $A_i$ in the original space. Their terminal derived subgroups, the stable terms of the derived series, are perfect and have movement at most the frame length. Conversely, marking the two bases used in the separation argument puts each perfect subgroup of movement at most $4t$ in some $\bar S_0[\xi]$, hence in its terminal derived subgroup. This gives the desired generated group in the matrix image.

Each such perfect subgroup lifts to a perfect subgroup of the same movement by taking the terminal derived subgroup of its preimage in $S_0$. Thus $K$ maps onto the generated group in the matrix image. Its full preimage modulo $K$ is abelian, being an image of the central kernel. Taking the terminal derived subgroup of that full preimage gives exactly $K$.

The vector and dual domains at one position have size at most $2^{r_0}$. There are at most $2^{O(r_0(t+1))}$ frames, since a mark including its position uses $O(r_0)$ bits. The image computation, point stabilizers and derived groups use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). Apply the nilpotent-intersection supplement algorithm of [YCL_4](../references.md#references::ref::YCL_4) to the normal subgroup $K$ of $S$. This gives the asserted $J$ within the cost. Every eligible subgroup of $J$ is contained in $K\cap J$, so is a nilpotent perfect group and must be trivial.

By [separation](#6_positions/5_frames::lem::separation), $K\le S_{X'}$. Hence for $Z$ in the remaining orbit

$$
              (X')^S=(X')^J,\qquad
              T_H(xC,Z)=aK T_J(X',Z).
$$

The transporter formula uses [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) for the batch family. The product on the right is computed by adjoining $K$ to the source stabilizer in $J$, since $K$ is normal in $S$. Choose the supplement deterministically from the fixed encoding of $S$ and $K$. Two possible alignment labels $a$ give the same orbit in $S$ and therefore in $J$. Recover a generator and unit again on the original module by [coordinates](1_problem.md#6_positions/1_problem::lem::coordinates). $\blacksquare$


---

<a id="6_positions/5_frames::def::tree"></a>`def::tree` << [def::frame](#6_positions/5_frames::def::frame), [def::gap](#6_positions/5_frames::def::gap), [6_positions/4_rows::def::batch](4_rows.md#6_positions/4_rows::def::batch), [1_model/2_machine::def::request](../1_model/2_machine.md#1_model/2_machine::def::request)

**Definition (One frame tree).**
Use $u_i,b_i$ from [batch](4_rows.md#6_positions/4_rows::def::batch). At the root with active set $I_{\mathrm{in}}$ fix

$$
 \begin{aligned}
     A&=\sum_{i\in I_{\mathrm{in}}}u_i,&
     e&=\max\bigl(\{0\}\cup\{u_i:i\in I_{\mathrm{in}}\}\bigr),\\
     v&=r_0(t+1),&
     M_0&=\max(1,2e,\lceil\sqrt{Av}\rceil).
 \end{aligned}
$$

Throughout the tree keep these parameters and the individual position lists fixed. At a node the active set $I$ is the part of $I_{\mathrm{in}}$ still present. Keep all passive positions. Write $m$ for the node's prime dimension.

If $\sum_{i\in I}u_i\le M_0$, the node is terminal. Otherwise, in fixed order accumulate positions until their total mass first reaches $M_0/2$. This seed has mass at most $M_0$ because $e\le M_0/2$. Form all batches consisting of the seed and at most $4t$ more active positions. Use the frame rows of [frame](#6_positions/5_frames::def::frame). The complementary calls made in canonizing these batches are the children in the tree. A call with zero prime dimension is settled directly. A residual call or a call on passive positions alone at a terminal is charged outside this tree.

---

<a id="6_positions/5_frames::prop::weight"></a>`prop::weight` << [def::tree](#6_positions/5_frames::def::tree), [def::frame](#6_positions/5_frames::def::frame), [def::gap](#6_positions/5_frames::def::gap), [6_positions/4_rows::def::batch](4_rows.md#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Cost and outputs of one tree).**
Give every positive-dimensional node weight

$$
        \Psi=m 2^{c_0+\sum_{i\in I}c_i},
                 \qquad c_0\ge0,\qquad c_i\ge2b_i ,
$$

with the coefficients fixed throughout the tree. The cyclic problem reduces to at most one residual call of the same weight with the movement gap at each nonterminal node, and at most $2^{M_0}$ passive calls at each terminal. The sum of node weights satisfies

$$
               \sum_{\text{nodes}}\Psi
                   \le\Psi_{\mathrm{in}}\,2^{O(v+Av/M_0)} .
$$

No child has larger prime dimension than the parent. Apart from the indicated calls and the children, the cost at a node with its own explicit description of size $N_{\mathrm{node}}$ is

$$
                     2^{O(M_0+te+v)}N_{\mathrm{node}}^{O(1)} .
$$

All calls ask for canonical images and full transporters.

**Proof.**

At a terminal enumerate the actual image on the active labels, of order at most $2^{M_0}$. Its kernel embeds faithfully in the passive product. Use one joint lift per image value to move the input, then ask for a cyclic answer in the kernel on the passive domains. Restore all tied answers by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). This includes the empty active set.

At any other node compute the batch objects by [batch](4_rows.md#6_positions/4_rows::prop::batch). Apply [lists](1_problem.md#6_positions/1_problem::lem::lists) with trivial permutation of the batch names. This uses the actual group $H$ to act on every record by the **same** label. The unit choices within distinct records are independent because each record already denotes an orbit by one simultaneous unit for that batch.

Obtain a joint transporter $a$ and the entire stabilizer $S$ of the selected records. The batch family covers every support required by [separation](#6_positions/5_frames::lem::separation). Apply [residual](#6_positions/5_frames::lem::residual) to obtain one residual call on the same module and algebra. For successive choices, recompute the common group descriptions from their fixed ordered domains as in [coordinates](1_problem.md#6_positions/1_problem::lem::coordinates).

There are at most $(s+1)^{4t}$ ways to add positions to the seed, using padding in an ordered list. A row has at most $4t$ marks and at most fourteen additional vectors, each specified with $O(r_0)$ bits. Thus there are $2^{O(v)}$ batches and source rows in total. Each batch has $u(B)\le M_0+4te$. The local cost follows from the batch, table and residual bounds. The first span is selected before the row calls. Enumerating row or block permutations uses their completed records after those calls. Neither enumeration of $2^{O(u(B))}$ possibilities is charged as a multiplier on the children.

Each child for batch $B$ deletes that entire batch. For a single source row the sum of the child weights is at most

$$
        2^{2b(B)}m 2^{c_0+\sum_{i\in I\setminus B}c_i}\le\Psi ,
$$

by the row bound and $2b(B)\le\sum_{i\in B}c_i$. Each such prime dimension is at most $m$. Thus the total child weight from one node is at most $2^{O(v)}\Psi$. Every edge removes mass at least $M_0/2$. The depth is at most $2A/M_0$. Summing the geometric upper bounds at these depths proves the asserted estimate, including the root. Once the outside calls are supplied, the same depth bound proves termination. Restoring the transporters in reverse order proves the claimed reduction. $\blacksquare$
