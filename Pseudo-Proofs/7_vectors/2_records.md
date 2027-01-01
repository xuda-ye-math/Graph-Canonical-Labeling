---
namespace: 7_vectors/2_records
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - ../3_algebra/3_solvable.md
  - ../4_tables/1_records.md
  - ../4_tables/7_local.md
  - 1_batches.md
---

# Canonical records for a batch

Fix the data of [mixed](1_batches.md#7_vectors/1_batches::def::mixed), [cut](1_batches.md#7_vectors/1_batches::def::cut) and [tests](1_batches.md#7_vectors/1_batches::def::tests). Assume $x\ne0$. We give a reduction, specifying the subproblems before using it in any recursion. All image computations have the output of [image](../2_groups/1_actions.md#2_groups/1_actions::def::image). A subgroup or coset computed along the way is represented on the ordered starting domain using [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Matrices of subspaces use reduced row bases.

<a id="7_vectors/2_records::def::batch_tasks"></a>`def::batch_tasks` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Definition (Two tasks for one batch).**
For $B$ write $M=M_B$, $Y=\widehat Y_B$, $Q=Q_B$. We allow the following computations.

- For $R=Q$ or $R=M$, canonicalize the unit orbit $[U]_C$ under $R$. Give a definite subspace $U^0$, an element $g_0\in R$ and $c_0\in C^\times$ with $U\rho(g_0)c_0=U^0$, and **all** $g\in R$ mapping $[U]_C$ to $[U^0]_C$. Use [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) once on the resulting subspace if needed to fix its representative under $C^\times$.
- For a test on such a $U^0$, solve the mixed problem on $U^0$ with ambient group $Y$, its restricted projective action and coefficient algebra $D_q(U^0)$. The actual subgroup of $Y$ and the vector in $U^0$ are part of this call.

Every $L_q$ must be computable from $P$ by the specified point conditions. The same conditions on the batch projection of a subgroup of $P\times Y$ must give generators there, preserving the joint action. Costs of these constructions, the number of tests and their indices are charged separately.

---

<a id="7_vectors/2_records::lem::alignment"></a>`lem::alignment` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row), [def::batch_tasks](#7_vectors/2_records::def::batch_tasks)

**Lemma (Aligning the first subspace).**
For a fixed batch $B$, consider an outer row under $H_B^\circ$. The first task with $Q$ puts its first entry at $U^0$. The remaining group of labels is

$$
 J=\{(g,v)\in H_B^\circ:g\in P(U^0)\}.
$$

Among these outer rows with the first entry fixed, equality of the simultaneous unit orbits of pairs is equality of the second subspaces. Abbreviate $D_*=D_*(U^0)$, $s=s_{U^0}$. The remaining action is

$$
            wD_*\longmapsto \bigl(ws(g)\rho(v)\bigr)D_*,
                      \qquad (g,v)\in J.
$$

A second computation of the first task, now on $U^0$ under $M$, supplies the whole group $P(U^0)$ for the tests.

**Proof.**

Write $U=U_B(x)$. The complementary coordinate preserves $U$, so the first entry of the row, considered modulo $C^\times$, moves through the actual image $Q$. Use the full transporter in $Q$, choosing one label $g_0$ and a unit $c_0$ as in [batch_tasks](#7_vectors/2_records::def::batch_tasks). Lift $g_0$ to a **joint** element $h_0=(g_0,v_0)\in H_B^\circ$. Put

$$
                  x_0=x\rho(h_0)c_0,\qquad
                  U^0=U\rho(h_0)c_0 .
$$

The second equality holds because $v_0$ preserves $U$ and its lifts commute with those of $g_0$ and with $c_0$. A scalar change of the lift does not change the span. Use the entire $h_0$ to move the vector. By [row_action](1_batches.md#7_vectors/1_batches::lem::row_action) the new second entry is exactly $x_0D_*(U^0)$.

Put $P=P(U^0)$ and $A=A(U^0)$. The target stabilizer in $Q$ returned by the first computation is $Q\cap P$. Its full preimage in $H_B^\circ$ is $J$. Run the first task again under $M$ on the now fixed space $U^0$. For its transporter $T$ take the **source** stabilizer $TT^{-1}=P$. This second group is used to make tests. These operations use only inverse images inside computed images, as in [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). In particular the description of $J$ requires no arbitrary subgroup intersection.

Recompute $A,s,D_q,D_*$ on $U^0$ by [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras). If a unit preserves $U^0$, its restriction is in $A^\times$, hence in every $D_q^\times$ and in $D_*^\times$. It preserves each second subspace $wD_*$. Thus an equality of pair orbits with the same first entry is precisely equality of the second subspaces. Conversely two such equal subspaces give equal pairs using the identity unit.

For $j=(g,v)\in J$ choose the correction $c_g$ on $U^0$. The restriction of $\rho(j)c_g$ to $U^0$ agrees with $s(g)\rho(v)$ up to scalar. It normalizes $D_*$ and carries $D_q$ to $D_{q^g}$ by conjugation. This gives the displayed action. The ambiguity from $A^\times$ and the scalar ambiguity are absorbed by the algebras.

More explicitly, let two alignments of the same input be $(h_1,c_1)$ and $(h_2,c_2)$, both in $H_B^\circ\times C^\times$ and both giving $U^0$. Then $h_1^{-1}h_2=(g,v)\in J$. For $x_i=x\rho(h_i)c_i$ the change on $U^0$ satisfies

$$
 x_2=x_1s(g)\rho(v)e,\qquad
 e=\left.(\zeta c_g^{-1}c_1^{-1}c_2)\right|_{U^0}\in A^\times
 \quad\text{for some }\zeta\in F^\times .
$$

Indeed $c_1$ commutes with the group lifts. Factoring the transition through $\rho(g)c_g\rho(v)$ in this order leaves the indicated unit on the right. Both maps being compared send $U^0$ onto itself, so this last unit preserves $U^0$. For two inputs related beforehand by an element of $H_B^\circ$ and a unit, first compose that change with the second alignment. The same argument applies. Hence the remaining orbit, including its group and coordinates, is independent of the initial witness. $\blacksquare$

---

<a id="7_vectors/2_records::lem::intersection"></a>`lem::intersection` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [def::batch_tasks](#7_vectors/2_records::def::batch_tasks)

**Lemma (Detecting the intersection by a table).**
Work with the fixed $U^0$ and $J$ of [alignment](#7_vectors/2_records::lem::alignment). On vectors $w$ whose $Y$-translates span $U^0$, the data

$$
                       \mathcal I(w)=\bigl(q,wD_q\bigr)_q
$$

and $wD_*$ determine each other equivariantly. In particular the two have identical transporters in $J$ between any two of these vectors' data.

**Proof.**

The spanning hypothesis holds for $x_0$ by construction. It persists under $w\mapsto ws(g)\rho(v)$ because $s(g)$ commutes with all complementary lifts and is invertible, and $\rho(v)$ permutes those translates up to scaling. The name $q$ moves to $q^g$. The attached subspace right multiplied by $s(g)\rho(v)$ is

$$
                  wD_qs(g)\rho(v)
                    =ws(g)\rho(v)D_{q^g}.
$$

The lift product law in [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras) has an error in $A^\times$, absorbed at the destination. Consequently the action on named row contents is genuine even when these lifts are only defined modulo $A^\times$.

Evaluation at $w$ is injective on the commutant of the complementary lifts. A map in the commutant vanishing on $w$ vanishes on every $w\rho(v)$ for $v\in Y$. All $D_q$ lie in this commutant. Hence

$$
                  wD_*=\bigcap_q wD_q,\qquad wD_q=(wD_*)D_q .
$$

Indeed an injective linear map carries an intersection onto the intersection of the images, and $1\in D_*\subseteq D_q$ gives the second identity. Products of spaces denote the span of the products. This proves the transporter assertion. $\blacksquare$

---

<a id="7_vectors/2_records::lem::test_row"></a>`lem::test_row` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [def::batch_tasks](#7_vectors/2_records::def::batch_tasks), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (One complementary call per coset).**
For one named row of $\mathcal I(w)$, a canonical target and its full transporter in $J$ require at most $[P:L_q]$ calls to the second task, with $q$ the chosen reference name. This remains true if $L_q$ is strictly smaller than $P_q$.

**Proof.**

Move the name to the first member of its $J$-orbit by a fixed name transporter, moving the vector with both coordinates as in [intersection](#7_vectors/2_records::lem::intersection). Write $q$ for the reference name and $w$ for the vector after this step. Form

$$
 \begin{aligned}
 J_q&=\{(g,v)\in J:q^g=q\},\\
 N_q&=\{(g,v)\in J_q:g\in L_q\},\\
 Y_q&=\operatorname{pr}_Y N_q,\qquad
 \pi_q:N_q\twoheadrightarrow Y_q .
 \end{aligned}
$$

Obtain $J_q$ by point stabilization in the explicit action on tests and $N_q$ by imposing the test conditions there. The batch projection injects the set of left cosets of $N_q$ in $J_q$ into the left cosets of $L_q$ in $P$. Thus $[J_q:N_q]\le[P:L_q]$. Enumerate all $rN_q$ with representatives $r=(g_r,v_r)$ in the joint group. Normality is unnecessary. Use [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) with membership in $N_q$ for this search.

For $n=(\ell,v)\in N_q$ we have $s(\ell)\in D_q^\times$ and $s(\ell)$ commutes with $\rho(v)$. Since $g_r$ fixes the test name, the resulting row subspace is

$$
          (wD_q)^{rn}
             =\bigl(w s(g_r)\rho(v_r)D_q\bigr)\rho(v).
$$

Use exactly one complementary problem with vector $w s(g_r)\rho(v_r)$, coefficient algebra $D_q$, ambient group $Y$ and actual group $Y_q$. Its hypotheses hold by [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions) and [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras). It is the projective action of $Y$ on $U^0$ that is supplied to this call. If it returns labels $T\subseteq Y_q$, the complete piece in $J_q$ is

$$
                              r\pi_q^{-1}(T).
$$

In particular the full kernel of $\pi_q$ is kept, even when $Y_q$ is trivial. An empty complement needs only the current subspace itself. Any other cyclic generator of the row subspace differs by a unit of $D_q$ by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators), giving the same input object to the complementary algorithm. By [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) take the least returned subspace in the common coordinates of $U^0$ and combine all tied pieces. Restore the name transporter on the left. This supplies the full transporter of the named row in $J$. $\blacksquare$

---

<a id="7_vectors/2_records::prop::outer_table"></a>`prop::outer_table` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row), [def::batch_tasks](#7_vectors/2_records::def::batch_tasks), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [4_tables/7_local::def::listed](../4_tables/7_local.md#4_tables/7_local::def::listed), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Canonicalizing all batch information).**
Assume the two batch tasks and test constructions are available. We can choose a canonical image of the whole array of outer rows with its full transporter in $H$. In each $H$-orbit of batches use its first batch $B$ as the common reference for every row in that orbit. The number of complementary calls charged to that row is at most

$$
        48^{|B|}\max_{U^0}\sum_q [P(U^0):L_q(U^0)] ,
$$

where the maximum is over aligned spaces for its branches. It is sufficient to use any uniform upper bound on the sum. Besides the two first-span computations per branch, the remaining operations use explicit group and algebra calculations and local tables on at most $k$ positions with the original local groups. No general table requests occur here.

**Proof.**

Move each input batch to the reference batch by an element of $H$, using its full action on the input. Enumerate all left cosets of $H_B^\circ$ in $H_B$ using [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions). For each representative first move the vector. Complete the choice of the first entry in [alignment](#7_vectors/2_records::lem::alignment), including **all** of its internal branches, before proceeding with one aligned vector $x_0$ and the group $J$.

Under $J$, compute the canonical target of each named inner row by [test_row](#7_vectors/2_records::lem::test_row). If $b$ takes a named object to the selected named target $z$, store

$$
                   \left(\operatorname{code}(z),\,J_z b^{-1}\right).
$$

Use the full stabilizer and include the target name and the fixed encoding of $J_z$ in the type. By [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records) the coset consists of all maps from the reference object back to the input object, so it is independent of the witness and right multiplies with the moving row. The records make a table in the sense of [table](../4_tables/1_records.md#4_tables/1_records::def::table).

The combined action of $J$ on the batch and complement is a subgroup of a product of wreath groups on at most $k$ positions. View a letter as a singleton regular fiber with trivial local group. For each use of [local](../4_tables/7_local.md#4_tables/7_local::thm::local) adjoin the markers of [listed](../4_tables/7_local.md#4_tables/7_local::def::listed), fixed by the local groups and moved with their positions. The group is unchanged up to the given faithful identification.

Apply [local](../4_tables/7_local.md#4_tables/7_local::thm::local) to this table, allowing the row permutation to depend on the whole element, including local arrows. All row records have already been computed.

Apply any resulting label to the second subspace. By [intersection](#7_vectors/2_records::lem::intersection) it gives a definite second subspace with exactly the returned transporters. Restore the first-entry witness on the left.

The pair of reduced row bases of $U^0$ and this subspace encodes the target of this $H_B^\circ$-branch. Indeed, $U^0$ has a fixed representative modulo $C^\times$ and a unit preserving it acts trivially on the second subspace. Hence equal target objects in different branches have the same code. By [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) we may compare these codes and merge all tied branches, restoring the initial name transporter as well.

The resulting outer records now use $H$, its named targets and their stabilizers. Apply [local](../4_tables/7_local.md#4_tables/7_local::thm::local) again, this time in $H$ to the array indexed by $\mathcal B$. A single label moves every batch.

Only the inner row computations used complementary calls, once per test coset. Test names in the same orbit have conjugate subgroups, so the sum of their index bounds is unchanged by moving them to reference names. This proves the count. Each local table of total input length $N'$ uses $2^{O(k)}M_0^{O(1)}(N')^{O(1)}$ work with $M_0$ the maximum local order or one for letters alone. Neither table reopens the computations of its record entries. $\blacksquare$

---

<a id="7_vectors/2_records::lem::support"></a>`lem::support` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row)

**Lemma (A subgroup supported in one batch).**
Apply an outer table witness to $x$, choosing a lift, to obtain $x'$. Let $S\le H$ be the target stabilizer of this array. If $Z\le S$ lies in $M_B$ for some batch $B$, then on $U=U_B(x')$ we have

$$
                  Z\le P(U),\qquad s_U(Z)\subseteq D_*(U)^\times .
$$

If also $s_U(Z)\subseteq A(U)^\times$, then $Z$ fixes $x'C$.

**Proof.**

Read the row at $B$ on the actual vector $x'$. Every $z\in Z$ fixes its name and simultaneous unit orbit. A common correction for its two entries witnesses $z\in P(U)$ and, by [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras), has restriction after the group lift in $s_U(z)A(U)^\times$. Since $A(U)^\times\le D_*(U)^\times$ and $s_U(z)$ normalizes $D_*(U)$,

$$
                   x's_U(z)D_*(U)=x'D_*(U).
$$

In particular $x's_U(z)\in x'D_*(U)$. The map $s_U(z)$ and every element of $D_*(U)$ commute with the complementary lifts. Evaluation at $x'$ is injective on their commutant as in [intersection](#7_vectors/2_records::lem::intersection). Thus $s_U(z)\in D_*(U)$, and its inverse belongs to the same algebra by Cayley–Hamilton.

If $s_U(z)$ belongs to $A(U)^\times$, lift its inverse to a unit of $C_U$ and append it to the correction for $z$. The resulting map fixes $x'$, proving that $z$ fixes $x'C$. $\blacksquare$

---

<a id="7_vectors/2_records::lem::recover"></a>`lem::recover` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Restoring a normal subgroup).**
Suppose a fixed computation from $S$ and the ambient data gives $K\trianglelefteq S$ fixing $x'C$, a solvable subgroup $R\le S$ and a bound on $[S:KR]$. After the outer table calculation one can canonicalize $xC$ exactly, with the full transporter, in additional time polynomial in the explicit input and $[S:KR]$ besides constructing $K,R$.

**Proof.**

By [row_action](1_batches.md#7_vectors/1_batches::lem::row_action) and [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) the remaining possibilities are precisely the $S$-orbit of $Z=x'C$. Normality implies that $K$ fixes every member of this orbit. Traverse all left cosets $rKR$ of the generated subgroup $KR$. In each, canonicalize $Z\rho(r)$ under the actual solvable permutation group $R$ by [solvable](../3_algebra/3_solvable.md#3_algebra/3_solvable::thm::solvable). Its action on subspaces is induced by the projective lifts. The $R$-orbit here is the full $KR$-orbit. If the resulting transporter in $R$ is $Lw$ with $L\le R$, the complete piece is

$$
                           r K L w=(r K L r^{-1})rw.
$$

Indeed $Z^{rkv}=Z^{rv}$ for all $k\in K$, $v\in R$, and $KL$ is a subgroup. Hence [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) applies to $KR$ with this implementation of its canonical image. Restore the outer table witness on the left. In particular $K$ itself need not be solvable. $\blacksquare$
