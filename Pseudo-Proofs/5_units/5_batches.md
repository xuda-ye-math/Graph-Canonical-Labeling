---
namespace: 5_units/5_batches
imports:
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - 1_system.md
  - 2_centers.md
  - 3_rectangles.md
---

# Combining leaf conditions

Fix the leaf conditions and budget of [leaves](2_centers.md#5_units/2_centers::def::leaves). A center has one space even if it occurs in many overlapping subsets. The new models are computed after temporarily giving those occurrences separate maps. The point of the construction is to keep the original common map in every occurrence.

<a id="5_units/5_batches::lem::pairs"></a>`lem::pairs` << [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Lemma (Absorbing scalars or comparing two leaves).**

In local work without probes one can obtain a strict label restriction, a side answer, or new leaf conditions whose algebras contain the center fields and whose reference cosets are defined on permutations. In the last case the number of leaves per center is at most $w^2$. The budget continues to use $v=uw$ from before this operation.

**Proof.**

At a leaf $z$ over $i$, put $K=K_i$. If $KC_z$ is a proper $K$-subalgebra, replace every leaf algebra by this linear span. The case is uniform by transitivity. The same $U,V$ still obey all the equations, and the simultaneous scalars are now absorbed by the kernel. In particular the reference cosets depend only on the permutation.

Otherwise $KC_z$ is the full matrix algebra. As in the subfield calculation of [YCL_15](../references.md#references::ref::YCL_15), the span of the radical of $C_z$ over $K$ is a nilpotent ideal of the full algebra. It vanishes. The center of $C_z$ commutes with its span and thus lies in $K$. It is a field $K_0$, so $C_z$ is a single matrix algebra over $K_0$.

Its matrix rank $r$ satisfies $r\le p$ by the orthogonal diagonal idempotents and $r^2\ge p^2$ by spanning over $K$. Therefore $r=p$. Choosing a basis by the matrix units yields a copy of $\operatorname{Mat}_p(K_0)$ in suitable $K$ coordinates. All leaves at the same center use the same $K_0$ by transitivity and uniqueness of the subfield of its cardinality.

For every ordered pair $q=(z,y)$ at that center use the class

$$
                        C_z^\times(V_z V_y^{-1})C_y^\times .
$$

It is a complete invariant of the two leaf classes up to common right change of basis. One can first set the second matrix equal to the identity by right multiplication. Its remaining freedom gives exactly the indicated right units on the first matrix. Compute pure representatives by [pure](1_system.md#5_units/1_system::lem::pure) over $F$. The action of a word on the middle matrix is

$$
                         D\longmapsto U_{z,g}^{-1}D U_{y,g}
$$

modulo the moved units. The common actual endpoint map cancels by the leaf equation. Both reference maps have the same field type. Identity words act trivially because the two cosets contain a common scalar. This is a genuine table action.

For the stabilizer $J$ of an ordered pair, $J'$ acts trivially on $K$. Thus each of its leaf maps is linear and normalizes the corresponding subfield matrix algebra. It fixes the center $K_0$ pointwise. Strip off an inner automorphism of that algebra, using the matrix-unit construction of [YCL_14](../references.md#references::ref::YCL_14). What remains centralizes the $K$-span and is a scalar.

Hence the pair action of $J'$ is by scalar multipliers modulo the two unit groups. In particular $J''$ acts trivially on all pair classes. The abelian image estimate of [YCL_14](../references.md#references::ref::YCL_14) applied twice gives $[J:J'']\le 2^{2s}$. Every row orbit at the reference pair can be traversed in local work. If any pair table is nonfixed, apply [row_table](1_system.md#5_units/1_system::lem::row_table) and stop.

For fixed tables choose a pure model $(F_z^q,F_y^q)$ for each pair. One may use a canonical middle matrix and the identity, and two identities on a diagonal pair. The projected common endpoint algebra of the model is

$$
                D_q=(F_z^q)^{-1}C_z F_z^q
                      \cap (F_y^q)^{-1}C_y F_y^q .
$$

Indeed a right endomorphism of both matrices must be intertwined by an endomorphism in each left algebra. This argument includes singular maps. The equation on maps from a model to a moved model is the leaf equation with the two model matrices in place of the actual ones. Substitution conjugates both algebras in the intersection by the common right map.

Every actual transition works with the original $S_i$ at both entries of every pair by the leaf equations. Apply [model](2_centers.md#5_units/2_centers::lem::model) separately to each orbit of ordered pairs. Each orbit projects onto all centers. If one such pair has unequal intersection factors, then $\dim_{K_0} D_q<p^2$. Hence $K D_q$ is proper. Take its entire pair orbit, enlarge these intersections to their $K$-spans, and retain the witnesses. The orbit projects onto all centers. Each actual map works at every selected pair, and we have at most $w^2$ leaves per center.

In the remaining case all the actual algebras $V_z^{-1}C_z V_z$ at each center are equal, by transporting back from each pair model. For a fixed word, a map taking the actual leaf family back to itself must belong at the center to each set

$$
                       V_z^{-1}C_z^\times U_{z,g}V_{z^h}.
$$

Every two of these sets intersect by the pair tests. They are right cosets of the same subgroup of linear units, viewed in the maps of one field type. Thus all coincide. It follows that the table of entire tuples at the centers is fixed under independent left units and one common right unit per center. Canonize each tuple by [pure](1_system.md#5_units/1_system::lem::pure), and apply [model](2_centers.md#5_units/2_centers::lem::model). Its projected algebra is an intersection of proper algebras, hence proper. Both the original $S_i$ in a transition and the common identity-word scalars work simultaneously in the tuple. Return the side answer by [return_side](2_centers.md#5_units/2_centers::lem::return_side). $\blacksquare$

---

<a id="5_units/5_batches::def::levels"></a>`def::levels` << [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Definition (Levels of occurrences).**

Assume the center fields are in the leaf algebras and the reference cosets descend to permutations. Let $n\le w^2$ be the current number of leaves per center. Use

$$
                        R_0=2^{Cs},\qquad R_1=2^{8s},
$$

with the integer $C\ge8$ of the component allowances. Make the centers roots. For a parent containing $n_0$ original conditions take threshold $R_0$ at a root with $u<R_0$, and $R_1$ otherwise. If $n_0$ is at most the threshold, make the individual occurrences its children and stop there, also when $n_0=1$. Otherwise use [cover](3_rectangles.md#5_units/3_rectangles::lem::cover) with the threshold and the parent stabilizer. Each index is a separate child with the indicated subset. Continue on the children. An occurrence has a single parent and an equivariant map back to its underlying condition.

---

<a id="5_units/5_batches::lem::level_size"></a>`lem::level_size` << [def::levels](#5_units/5_batches::def::levels)

**Lemma (Size of the covering forest).**

Each level is transitive, and each node stabilizer is transitive on its subset. The number $b$ of nodes on any level satisfies

$$
                          b\le u n^{8/7}\le v^{16/7}.
$$

Except for the roots with $u<R_0$, every internal level has $b\ge R_0$ and every parent there has at most $s^2 R_1$ children. At those exceptional roots the child bound is $s^2R_0$.

**Proof.**

Transitivity follows inductively by the coset construction in [cover](3_rectangles.md#5_units/3_rectangles::lem::cover), including repeated occurrences. Each covering step with $k$ children gives a new subset size $n_1\le 2^s n_0/k$, where $k$ is between the threshold and $s^2$ times the threshold. Thus a step reduces the subset size by a factor at least $2^{7s}$ and multiplies the product of level size and subset size by at most $2^s$.

The final subdivision preserves this product. There are at most $(\log n)/(7s)$ covering steps. This gives $b\le u n^{8/7}$, and $n\le w^2$ gives the second inequality. A small root either finishes with individual leaves or creates at least $R_0$ children. Subsequent levels have at least as many nodes. This is the covering estimate of [YCL_15](../references.md#references::ref::YCL_15), with copies counted at their own indices. $\blacksquare$

---

<a id="5_units/5_batches::def::arrows"></a>`def::arrows` << [def::levels](#5_units/5_batches::def::levels)

**Definition (Arrows at a parent).**

At each parent use a copy of its center space $P(i)$. An arrow has a fixed reference map and a current value of the form

$$
        \pi_z:P(i)\longrightarrow Q_z\otimes_{E_z}D_z,\qquad
        N_z=V_z^{-1}\pi_z .
$$

Here $E_z/K_i$ is a finite extension and the tensor factors are nonzero $E_z$-spaces. The prescribed field motion on $E_z$ extends that on $K_i$ and composes exactly. The prescribed invertible semilinear maps $d_{z,h}$ on $D_z$ have those field types and compose up to scalar. A transition requires

$$
                    N_z(T_z\otimes d_{z,h})=S_i N'_{z^h}
$$

for a common center map and independent invertible semilinear $T_z$ of the prescribed types on $Q_z$. A batch is the entire arrow list at one parent, with that common center map. Different parents temporarily have independent center maps. At the identity take $d_{z,1}=1$.

---

<a id="5_units/5_batches::lem::to_arrows"></a>`lem::to_arrows` << [def::arrows](#5_units/5_batches::def::arrows), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves)

**Lemma (From a child algebra to a proper arrow).**

Given transitive children with proper $K_i$-algebras and reference cosets on permutations, one can impose a transitive family of necessary arrows covering all children. The total output dimension over $K_i$ at each child is at most $p$. Every arrow has proper projected center algebra. Its fixed data use only the child models, and every actual transition works with its original center map.

**Proof.**

Write $z$ initially for a child. If $J_z=\operatorname{rad} C_z\ne0$, the subspace $P(i)J_z$ is nonzero by faithfulness and proper by nilpotence. Use the quotient by this subspace as $\pi_z$, with $E_z=K_i$ and a one-dimensional prescribed factor having the entrywise field motion. The condition is uniform over the orbit. The maps $U_{z,h}$ transport the radicals, so they induce the required quotient maps. A homogeneous center endomorphism at the identity must preserve the nonzero proper kernel.

Otherwise use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) and matrix units to decompose

$$
  P(i)=\bigoplus_a Q_{z,a}\otimes_{E_{z,a}}D_{z,a},\qquad
  C_z=\prod_a\big(\operatorname{End}_{E_{z,a}}Q_{z,a}\otimes 1\big).
$$

The first diagonal image in a factor gives its multiplicity space $D_{z,a}$. All summands occur by faithfulness. The reference maps transport the factors and their centers. Remove the field map and the implementation of the matrix algebra isomorphism on the first factor. The remaining map commutes with the matrix units, so it preserves every diagonal image and is identical on them under the off-diagonal identifications.

Restoring the field map gives a tensor of semilinear maps. The second map is determined up to scalar, since the implementation on the first factor is unique up to scalar. A change by a child kernel unit affects only the free first factor. Thus the field motion is genuine and the prescribed second maps compose projectively.

Take any fixed orbit of pairs $(z,a)$ and use the corresponding summand projections as arrows, indexing each by its pair. This covers all children. The selected output dimensions sum to at most $p$ per child. If there is more than one summand, the nonzero proper projection kernel has to be preserved by a center endomorphism at the identity. For a single summand the projected algebra is precisely $C_z$ in the reference coordinates.

In both constructions the leaf equation gives $S_i=V_z^{-1}c U_{z,h}V'_{z^h}$ for a unit $c\in C_z^\times$. Thus

$$
              S_i (V'_{z^h})^{-1}\pi_{z^h}
                            =V_z^{-1} c U_{z,h}\pi_{z^h}.
$$

On the right, $c U_{z,h}$ induces the free quotient map or the required tensor map on the chosen summand. This proves the arrow equation with the given $S_i$. A different left unit on $V_z$ only changes the free output choice. This implements the arrow construction of [YCL_15](../references.md#references::ref::YCL_15) for moving inputs. $\blacksquare$

---

<a id="5_units/5_batches::lem::batch_model"></a>`lem::batch_model` << [def::arrows](#5_units/5_batches::def::arrows), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves)

**Lemma (Fixed batches).**

For the arrows constructed in [to_arrows](#5_units/5_batches::lem::to_arrows), the classes of batches form an equivariant table. When it is fixed one can produce proper $K_i$-algebras and new leaf conditions at the parents in local work without probes.

**Proof.**

For a label use any center and free output maps of the prescribed field types, together with the prescribed $d_{z,h}$, to move the batch. A different choice amounts to a common center unit and independent free output units. The scalar discrepancies of the prescribed second factors are absorbed by the first factors. This gives a genuine action on the classes. The actual arrow equations give equivariance. Specified tests can first perform this movement and then use [pure](1_system.md#5_units/1_system::lem::pure) with the full center algebra and the separate first-factor algebras acting on the outputs.

If the table is fixed choose pure models at the parents. At the identity the homogeneous equations for such a model are

$$
                      aN_z=N_z(b_z\otimes 1)
$$

with the same $a$ across the batch. For a transition with maps $S$ and $T_z\otimes d_{z,h}$ these equations transport to the new equations by

$$
                     a\mapsto S^{-1}aS,\qquad
                     b_z\mapsto T_z^{-1}b_z T_z .
$$

This follows by substitution for every solution, including singular maps. The inverse gives equality of algebras. Each projected center algebra for a single arrow is proper by [to_arrows](#5_units/5_batches::lem::to_arrows) and conjugacy under the pure model change. The projection for the whole batch is their intersection, since the $b_z$ are independent. It contains the center field, and every center unit in it lifts to a simultaneous tuple unit. Apply [model](2_centers.md#5_units/2_centers::lem::model). The arrow equations hold for the very same actual $S_i$ at all arrows and all copies of the center. At an identity word one can take its scalar on every free first factor. $\blacksquare$

---

<a id="5_units/5_batches::lem::encode_batch"></a>`lem::encode_batch` << [def::arrows](#5_units/5_batches::def::arrows), [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system)

**Lemma (Converting a moving batch to a vector).**

For the family of [to_arrows](#5_units/5_batches::lem::to_arrows), fix a reference parent and let $G$ be the kernel of its stabilizer on the center field $K=K_i$. Let $L$ be the total dimension over $K$ of the arrow outputs at this parent. For $G$ the batch can be encoded as a vector with two commuting unit corrections over $K$ of dimension at most $2^{O(s)}(p+L)^2$. This conversion has local cost, uses fixed action data and preserves equivalence at every label in both directions.

**Proof.**

The center action of $G$ is $K$-linear. Its leaf motions may still involve extensions of $K$. On the sum $W_1$ of the outputs apply the prescribed block motion encoding of [YCL_14](../references.md#references::ref::YCL_14) over $K$. Its hypotheses are arbitrary prescribed field isomorphisms over $K$ composing exactly, second-factor maps composing up to scalar and arbitrary first-factor maps of matching field type.

These were established in [to_arrows](#5_units/5_batches::lem::to_arrows). If there are $q$ orbits on the arrow indices, the encoding gives a space $U$ containing $W_1$ as a summand, a permutation module $B$ and fixed operators $\epsilon:B\to\operatorname{End}_K(U)$ with

$$
             \dim_K U\le 2^{O(s)}L,\qquad
             \dim_K B\le 2^{O(s)}+\lceil\log q\rceil.
$$

The indices of these arrows at this parent are a subset of a single transitive family under $H$, so $q\le |H|\le s!$. The operators include the identity and the projection onto $W_1$ at fixed parameters. For each $h\in G$ the solutions $D$ of

$$
                   \epsilon(t)D=D\epsilon(t^h)
                   \qquad(t\in B)
$$

restrict bijectively to the linear space of maps $\bigoplus_z T_z\otimes d_{z,h}$ allowing **all** first factors of the prescribed semilinear type, including singular ones. Invertibility is preserved in both directions. Hence the invertible solutions give exactly the allowed output maps of [arrows](#5_units/5_batches::def::arrows), and each allowed output map has an invertible extension. This part of the encoding uses only the fixed index, field and motion data. The values of the current arrows are used only in the next step.

On $P(i)\oplus U$ include these operators extended by zero and add three fixed parameters for the identity, the projection onto $P(i)$ and one operator with block $P(i)\to W_1$ given by the list of actual arrows $N_z$, zero elsewhere. The **parameter** of the last operator is fixed under $G$.

Its value depends on the input. Call the resulting map $E_N$ from $B\oplus K^3$ to the full endomorphism algebra the vector. Use the whole space of such linear maps. For $h\in G$ let $(E^h)(t)=E(t^{h^{-1}})$, with $G$ fixing the three additional parameters. Then $(E^h)^k=E^{hk}$. This right action commutes with the two matrix actions on the values, with opposite multiplication on the left.

A vector transition at $h$ with independent left and right units gives inverse units by the identity parameter. Writing the right unit as $S_*$, the equations become

$$
                    E_N(t)S_*=S_* E_{N'}(t^h)
                    \qquad(t\in B\oplus K^3).
$$

The fixed projection gives $S_*=S\oplus D$. The encoding equations on $U$ force exactly the prescribed output maps. The last parameter gives $N_z(T_z\otimes d_{z,h})=S N'_{z^h}$ at every index. Conversely one allowed batch transition has an invertible extension to $U$, so gives a vector transition. This proves the desired equivalence. The dimension is $(\dim_K B+3)(p+\dim_K U)^2$, which gives the bound. $\blacksquare$

---

<a id="5_units/5_batches::prop::large"></a>`prop::large` << [def::levels](#5_units/5_batches::def::levels), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Proposition (All large levels).**

For sufficiently large absolute $C$, process the internal levels of size at least $R_0$ from the bottom up. A failure gives a strict restriction within the third allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer). Success through the roots gives a side answer. If $u<R_0$ and the large levels succeed, each center has at most $s^2 R_0$ child conditions with proper $K_i$-algebras, transitive as a single family over the centers. Successful levels use no probes.

**Proof.**

Place the original leaf condition at every singleton occurrence. At an internal level of size $b\ge R_0$ convert its children by [to_arrows](#5_units/5_batches::lem::to_arrows) and test the batch table by [batch_model](#5_units/5_batches::lem::batch_model). On success keep only the projected model data. Every original transition supplies the same center map at all copies by induction on the levels. The bound in [level_size](#5_units/5_batches::lem::level_size) counts the copies and gives the assertion at small roots. If the root level succeeds we have one model per center and can apply [return_side](2_centers.md#5_units/2_centers::lem::return_side).

On the first nonfixed table use a reference parent. Its stabilizer acts on the center field by a cyclic image of size at most $2^s$ by [YCL_14](../references.md#references::ref::YCL_14). Test membership in the kernel $G$ by evaluating the field map on a basis. Obtain its generators and the cosets $rG$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). On each of them move the actual batch by $r$ before using [encode_batch](#5_units/5_batches::lem::encode_batch).

The vector conversion is fixed across these branches. Apply [decode](1_system.md#5_units/1_system::lem::decode) and [row_table](1_system.md#5_units/1_system::lem::row_table), comparing original batch classes in the reference coordinates and retaining all attaining labels. Even allowing separate computations for ordered pairs of parents, there are at most $2^s b^2\le b^3$ exact requests. This is the only level using probes.

By [level_size](#5_units/5_batches::lem::level_size) the number of children per parent here is at most $s^2 2^{8s}$, independent of $C$. The bound $L\le s^2 2^{8s}p$ and restriction of scalars to $F$ give charged dimension

$$
             m'\le 2^{D_1s}\ell p^2
$$

for an absolute $D_1$ independent of $C$. From $b\le v^{16/7}$ and the original budget we get

$$
           m'\le 2^{(D_0+D_1)s}\mu b^{-7/32}.
$$

Choose $5C\ge32(D_0+D_1)$ as well as $C\ge8$. Since $b\ge 2^{Cs}$ this gives $m'\le\mu b^{-1/16}$. The estimate uses $v$ from before the possible squaring of the number of leaves, which is already counted in the bound on $b$.

There is one internal level in addition to the covering steps and one further level of terminal singleton occurrences. The number of occurrences at any level is polynomial in the original number of leaves. Child model data always use the original center spaces. The temporary arrow coordinates and larger encoding spaces are discarded after that step, so the work outside the probes stays local. $\blacksquare$
