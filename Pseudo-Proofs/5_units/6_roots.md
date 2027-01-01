---
namespace: 5_units/6_roots
imports:
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - 1_system.md
  - 2_centers.md
  - 3_rectangles.md
  - 4_paths.md
  - 5_batches.md
---

# The remaining roots

Assume that the exceptional roots of [large](5_batches.md#5_units/5_batches::prop::large) remain. There are $u<2^{Cs}$ centers and at most $s^2 2^{Cs}$ children per center, transitive as a family. Write $n$ for this current number of children per center. Keep the original bound $\ell p^2\le\mu$. All child algebras contain the center fields. We use the three independent parts of the permutation domain to reduce the number of letters in every probe made here.

<a id="5_units/6_roots::def::root"></a>`def::root` << [5_units/5_batches::def::levels](5_batches.md#5_units/5_batches::def::levels), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves), [5_units/2_centers::def::component](2_centers.md#5_units/2_centers::def::component)

**Definition (Local coordinates at a root).**

At a fixed reference center $i_0$ put $K=K_{i_0}$ and write

$$
        J=H_{i_0},\qquad J_0=\ker(\gamma:J\to\operatorname{Aut}_F K).
$$

For any product $X$ of the three parts of $H$ put $X_0=X\cap J_0$. It is normal in $J$. For a split $H=X\times Y$, the abelian image estimate of [YCL_14](../references.md#references::ref::YCL_14) gives

$$
  [H:J_0]\le u2^s,\qquad
  [X:X_0]\le u2^s,\qquad [H:X_0Y_0]\le(u2^s)^2 .
$$

Membership in these subgroups is tested by the center permutation, support and action on a field basis. Thus [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) supplies generators and the necessary coset partitions within the local bound, using the index estimate in each respective ambient group.

Use fixed labels $g_j$ taking $i_0$ to $j$, with $g_{i_0}=1$. Identify center fields by their prescribed transports, and the natural spaces by any fixed semilinear maps of those types. On fixed parameter spaces with genuine movement, use the transports by $g_j$. For an actual movement $h:j\to l$ the local label is $g_j h g_l^{-1}\in J$. Adjacent changes of coordinates cancel.

---

<a id="5_units/6_roots::lem::operators"></a>`lem::operators` << [def::root](#5_units/6_roots::def::root), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves)

**Lemma (Small parameter space for semisimple children).**

Suppose the proper child algebras $C_z$ are semisimple. At each center one can construct a fixed space $D_i$ of dimension $2^{O(s)}$ over $K_i$ with genuine semilinear movement, a fixed distinguished vector $1$ transported to $1$, and a current linear map

$$
                \epsilon_i:D_i\longrightarrow\operatorname{End}_{K_i}P(i).
$$

It takes $1$ to the identity and has a nonscalar value. Every actual transition satisfies

$$
                     \epsilon_i(t)S_i=S_i\epsilon'_{i^h}(t^h)
                     \qquad(t\in D_i).
$$

The construction has local cost and uses no probes.

**Proof.**

Let $E_z$ be the centralizer of $C_z$ on $P(i)$ over $K_i$. The decomposition in [to_arrows](5_batches.md#5_units/5_batches::lem::to_arrows) makes it a product of full matrix algebras on the multiplicity spaces over the corresponding center extensions. In particular it is semisimple. If it consisted only of the base field scalars, there would be one factor, its field would be $K_i$, and the multiplicity would be one. Then $C_z$ would be the full matrix algebra, which is excluded.

Conjugation by the model maps $U_{z,h}$ transports the $E_z$ genuinely and semilinearly. The discrepancies are in $C_z^\times$ and commute with $E_z$. At a reference child use the kernel of its stabilizer on the center field. Its index in the stabilizer is at most $2^s$. This kernel acts by $K_i$-algebra automorphisms on $E_z$.

Apply the missing-operator lemma of [YCL_14](../references.md#references::ref::YCL_14) to $E_z$ and the one-dimensional scalar algebra inside the same endomorphism algebra. The lemma gives a kernel-invariant subspace of dimension $2^{O(s)}$ containing a nonscalar. Take the span over $K_i$ of its images under a transversal to get a stabilizer-invariant space $T_z$ within the same bound. Transport to the other children. All choices so far use fixed models.

Put

$$
          D_i=K_i\oplus\bigoplus_{z\text{ over }i}T_z,\qquad
          \epsilon_i(1)=1,\qquad
          \epsilon_i(t)=V_z^{-1}tV_z\quad(t\in T_z),
$$

extending linearly. The distinguished vector belongs to the first summand. Use the prescribed field movement there and model conjugations on the others. The evaluation is independent of the left unit choice on $V_z$, since $T_z$ centralizes $C_z$. Substituting $V_z S_i=cU_{z,h}V'_{z^h}$ with $c\in C_z^\times$ proves the transition formula. Conjugation preserves nonscalars. The bound on $n$ gives the total dimension. $\blacksquare$

---

<a id="5_units/6_roots::def::evaluation"></a>`def::evaluation` << [def::root](#5_units/6_roots::def::root)

**Definition (Evaluation in common coordinates).**

Use the reference identifications of [root](#5_units/6_roots::def::root) on maps as in [operators](#5_units/6_roots::lem::operators). Write $D=D_{i_0}$, $a=\dim_K D$ and $C_*=\operatorname{Mat}_p(K)$. Initially take

$$
        Z=\operatorname{Hom}_K(D,C_*),\qquad
        (z\rho(h))(t)=\gamma_h\big(z(t^{h^{-1}})\big)
                  \quad(h\in J).
$$

Here the field map on matrices acts entrywise. This is a genuine semilinear right action. Let $R_c,L_b$ denote right and left multiplication on the values, so $zL_bR_c$ takes $t$ to $b z(t)c$. The current vectors $z_j$ are the evaluations at the different centers in common coordinates. An actual local map given by field movement followed by the linear matrix $S$ gives

$$
              z'_l=S^{-1}(z_j\rho(h))S
$$

for the corresponding local label $h\in J$. This follows by applying the intertwining equation of [operators](#5_units/6_roots::lem::operators) to the field movement. Local pairs multiply by

$$
                     (h,S)(k,R)=(hk,\gamma_k(S)R).
$$

We also allow $Z$ to be replaced by a fixed subspace stable under both multiplication algebras and $\rho(J)$ and containing all the evaluations. In either space $\Lambda(z)=z(1)$ satisfies

$$
   \Lambda(z_j)=1,\qquad
   \Lambda(zL_bR_c)=b\Lambda(z)c,\qquad
   \Lambda(z\rho(h))=\gamma_h(\Lambda(z)).
$$

The two multiplication actions remain faithful by evaluation on $z_j$. In particular allowing separate left and right units in a transition between the evaluations forces them to be inverse matrices.

---

<a id="5_units/6_roots::lem::root_split"></a>`lem::root_split` << [def::evaluation](#5_units/6_roots::def::evaluation), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Lemma (A strict split unless the local image is small).**

In current evaluation coordinates one can either obtain a strict label restriction or a side answer with no probes, or choose two candidate partitions $H=X\times Y$ into products of the three parts. Each side of each candidate uses at least $s/4$ and at most $3s/4$ letters. For each candidate let

$$
  A_0=R_{C_*},\qquad B_0=L_{C_*},\qquad
  U=\langle A_0,\rho(X_0)\rangle_K,\qquad
  T=\langle B_0,\rho(Y_0)\rangle_K ,
$$

where brackets denote unital algebra generation in $\operatorname{End}_K(Z)$. Then $U,T$ commute with one another and are normalized semilinearly by $\rho(J)$. For any nonzero $z\in Z$, at least one of the two candidates has $zU\cap zT\ne Z$.

**Proof.**

Adapt the moving-center argument of [YCL_15](../references.md#references::ref::YCL_15), choosing two partitions on fixed data before looking at an individual source vector. For the three factors $H_d$ first inspect the images of $H_d\cap J_0$ under the current $\rho$. If all three images are abelian, each has order at most $2^s$ by [YCL_14](../references.md#references::ref::YCL_14). Their product comes from a subgroup of index at most $(u2^s)^3$ in $H$. Thus $|\rho(J)|\le 2^{6s}u^3$. Enumerate its action on evaluation classes modulo common conjugation.

Conjugation is handled by [units](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::thm::units) on the fixed bimodule, or on the original full map space. The action on classes is defined since $\rho(h)$ takes value coefficients through $\gamma_h$. The reference identifications give the table over the centers. Traverse the row orbits with the original labels as in [row_table](1_system.md#5_units/1_system::lem::row_table), including the kernel.

A nonfixed table gives a strict restriction. In a fixed table each center admits a pure conjugation model. Its stabilizer algebra centralizes all model values, hence is proper by a nonscalar value. The transition formula gives the conjugacy of that entire algebra under the endpoint maps, including the field movement. Apply [model](2_centers.md#5_units/2_centers::lem::model) and [return_side](2_centers.md#5_units/2_centers::lem::return_side). The evaluation equation uses the original $S_i$ on all values. The center scalars are present throughout.

Otherwise choose a part $H_d$ with nonabelian image of $H_d\cap J_0$. Take another part alone as $X$ in the smaller candidate, and add $H_d$ to $X$ in the larger one, each time using the complementary product as $Y$. The groups $X_0,Y_0$ have trivial field action and commute. They are normal in $J$ and the multiplication algebras are preserved by semilinear conjugation. This proves the algebra assertions.

If both intersections were $Z$, evaluation at $z$ on the larger first algebra would be injective. Indeed $zu=0$ implies $(zT)u=0$ by commutation, and $zT=Z$. The smaller first algebra is contained in the larger one and already has the same image at $z$, hence they are equal. The added nonabelian image is in the larger algebra and centralizes the smaller one. This forces it to be abelian, a contradiction. $\blacksquare$

---

<a id="5_units/6_roots::lem::root_features"></a>`lem::root_features` << [def::evaluation](#5_units/6_roots::def::evaluation), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (The two necessary subspaces).**

For a candidate of [root_split](#5_units/6_roots::lem::root_split) use the following two features as tables on centers.

$$
                    zT\pmod{R_{C_*^\times}},\qquad
                    zU\pmod{L_{C_*^\times}} .
$$

Both tables have genuine movement. A nonfixed table gives a strict restriction within the fourth allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer). If both tables are fixed, one can obtain a side answer or a common subspace equal to both $z_jT$ and $z_jU$ at every center, with the stability in [evaluation](#5_units/6_roots::def::evaluation). These successful tests need no probes.

**Proof.**

The first actual subspace moves to $(zT)\rho(h)R_S$, since left multiplication by $S^{-1}$ belongs to $T^\times$ and $R_S$ commutes with $T$. The second moves to $(zU)\rho(h)L_{S^{-1}}$. The indicated classes therefore have genuine motion. Specified-label tests use [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) after the known semilinear movement.

For a nonfixed first table, work in the reference stabilizer $J$ and take left cosets $r(X_0Y_0)$. There are at most $(u2^s)^2$. First apply $\rho(r)$. For $\sigma\in X_0,\tau\in Y_0$ one has

$$
         (zT)\rho(r\sigma\tau)R_S
              =\big((z\rho(r))\rho(\sigma)R_S\big)T .
$$

Indeed $\rho(r)$ normalizes $T$, $\rho(\sigma)$ and $R_S$ commute with $T$, and $\rho(\tau)\in T^\times$. Two vectors generate the same cyclic $T$-space exactly when they differ by a unit of $T$, by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). Thus this row conversion preserves equivalence for **each** $\sigma$ in the vector problem with group $X_0$, coefficients $A_0,T$ and vector $z\rho(r)$.

The group acts linearly and commutes with both algebras. A different generator of a row subspace gives the same unit class. For the second feature use $Y_0$ and coefficients $B_0,U$, interchanging the left and right roles.

Recover the classes by [decode](1_system.md#5_units/1_system::lem::decode). If the recursive transporter on a branch is $D_r$, its full contribution on that branch for the first feature is $rD_rY_0$ and for the second it is $rX_0D_r$. These expressions use the entire absorbed factor. Compare the recovered classes across the branches by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches), and apply [row_table](1_system.md#5_units/1_system::lem::row_table).

The number of exact requests is at most $u^2(u2^s)^2$, even allowing one calculation per ordered pair of centers. Each uses at most $3s/4$ letters, with faithful permutation representation on the remaining part, and has charged dimension at most $\ell p^2 a\le 2^{O(s)}\mu$.

For fixed tables the two homogeneous center algebras at an actual position are

$$
    C_{j,1}=\{c:z_j R_c\in z_jT\},\qquad
    C_{j,2}=\{b:z_j L_b\in z_jU\}.
$$

These are the full subspace preserving algebras because the indicated multiplications commute with the respective cyclic algebras. For either one the actual transport of coefficients is $a_0\mapsto S^{-1}\gamma_h(a_0)S$, by the two subspace formulas, including for singular coefficients. If the kernel is proper for one feature it is proper throughout the center orbit for that feature.

Take its subspace model by the corresponding pure action and use the **actual** endpoint map for [model](2_centers.md#5_units/2_centers::lem::model). For the second feature the linear coefficient acting on the left is $S^{-1}$, so a left-unit witness must be inverted to read $S$. This preserves the required law of actual maps. Indeed $L_a L_b=L_{ba}$, and the two successive left factors on the moved subspace multiply as

$$
          L_{\gamma_k(S^{-1})} L_{R^{-1}}
                         = L_{(\gamma_k(S)R)^{-1}}.
$$

The homogeneous algebra itself is obtained directly by the subspace inclusions above. It has the required unit group since taking inverses preserves the stabilizer. Both algebras contain the center scalars. Now [return_side](2_centers.md#5_units/2_centers::lem::return_side) applies.

If both algebras are full, all pure units preserve the respective subspaces. Since the tables are fixed, local label one from $j$ to $l$, realized by $g_j^{-1}g_l$, shows that all $z_jT$ agree and all $z_jU$ agree in the chosen coordinates. Each of the two spaces is also stable under $\rho(J)$.

Hence the first space is stable under $U$ as well as $T$, and the second under $T$ as well as $U$. Both contain $z_j$, so they coincide by the two inclusions. The same argument shows equality of this identified subspace across equivalent inputs. It contains every evaluation and is stable under both multiplication algebras and $\rho(J)$ as claimed. $\blacksquare$

---

<a id="5_units/6_roots::prop::semisimple_roots"></a>`prop::semisimple_roots` << [def::root](#5_units/6_roots::def::root), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (Small roots with semisimple children).**

For semisimple child algebras one can return a side answer or a strict label restriction with at most the fourth allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer). The other work is local.

**Proof.**

Use [operators](#5_units/6_roots::lem::operators) and [evaluation](#5_units/6_roots::def::evaluation). At each current space recompute the image test of [root_split](#5_units/6_roots::lem::root_split) on that space. If it gives two candidates, try them in fixed order. For each candidate first test the two whole feature tables by [root_features](#5_units/6_roots::lem::root_features). A nonfixed table ends the calculation. A proper coefficient condition also ends it with a side answer. Otherwise use the common space if proper, and try the next candidate if the space is all of $Z$.

Only tests on fixed data and orbit-invariant table outcomes are used for the choice. In particular one never chooses a partition by looking at an individual source center before the table tests. If neither candidate gave an answer or a proper space, the intersections would be full for the same nonzero evaluation in both candidates, contradicting [root_split](#5_units/6_roots::lem::root_split). A proper space permits a fresh fixed basis, with the original evaluations and identity coordinate retained. This may shrink the image of $\rho$, which explains the repeated image test.

Each repetition without an answer thus strictly lowers the dimension over $K$, initially $p^2 a$. Since $a\le2^{O(s)}$, all local work remains within $2^{O(s)}N^{O(1)}$. The only possible requests occur on exit at the first nonfixed table requiring them. $\blacksquare$

---

<a id="5_units/6_roots::lem::space_row"></a>`lem::space_row` << [def::root](#5_units/6_roots::def::root), [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system)

**Lemma (A tuple of subspaces in one fiber).**

Suppose a group acts trivially on the center field $K_i$ and permutes $n'$ indices. A tuple of subspaces $L_z\le P(i)$ modulo a common linear unit admits an encoding preserving every label in both directions by two commuting unit corrections, of charged dimension at most $\ell (n')^2p^2$.

**Proof.**

Keep the total rank $r$ as a mark and use a row basis $D$ of the external direct sum $\bigoplus_z L_z$ in $n'$ copies of $P(i)$. The zero case has no further condition. At positive rank use the vector action

$$
                 D\longmapsto B D P_h\operatorname{diag}(S,\ldots,S),
             \qquad B\in\operatorname{GL}_r(K_i),\quad
                    S\in\operatorname{GL}_p(K_i)
$$

with the block permutation $P_h$. The left algebra has opposite multiplication. The two algebras commute with the permutation action and with each other. A basis change is absorbed into $B$. Equality of the resulting row spaces implies equality of all projected subspaces, and the converse follows by the external direct sum. This proves the equivalence. The charged dimension is $\ell r n'p$ with $r\le n'p$. $\blacksquare$

---

<a id="5_units/6_roots::prop::radical_roots"></a>`prop::radical_roots` << [def::root](#5_units/6_roots::def::root), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (Small roots with nonzero child radicals).**

If the child algebras have nonzero radicals, the same two outcomes and allowances as in [semisimple_roots](#5_units/6_roots::prop::semisimple_roots) hold.

**Proof.**

Use the actual subspaces

$$
                          L_z=P(i)\operatorname{rad}(C_z)V_z .
$$

They are nonzero by faithfulness and proper by nilpotence. They are independent of the left unit choice on $V_z$, and $L_z S_i=L'_{z^h}$ since conjugation transports the radicals. Write $H=X\times Y$, taking one of the three parts for $X$. At each center let $X_i$ and $Y_i$ be the subgroups of $X,Y$ fixing that center with trivial field motion. By [root](#5_units/6_roots::def::root) they commute and $[H:X_iY_i]\le (u2^s)^2$. The two subgroup families transport by conjugation. In particular the $X_i$-orbits $B$ of children at the centers form a transitive family of blocks.

First permit one common center map in each block, independently across blocks. The table holds the whole tuple of subspaces in each block modulo that common unit. Specified tests apply the known permutation and field movement and then use [pure](1_system.md#5_units/1_system::lem::pure). If the table is nonfixed, fix a reference block $B$ over $i$ and $z_0\in B$. In the block stabilizer $H_B$ take the subgroup

$$
                              N_B=X_i(Y_i)_{z_0}.
$$

The second factor fixes each $z=z_0^x$ for $x\in X_i$ because it commutes with $x$. Both factors have trivial field action, and $[H_B:N_B]\le (u2^s)^2 n$. On each left coset $rN_B$ first move the row by $r$. Apply [space_row](#5_units/6_roots::lem::space_row) on $X_i$ alone. If $D_r$ is the exact label set in $X_i$, the entire branch contribution is $rD_r(Y_i)_{z_0}$. Restore and combine as in [decode](1_system.md#5_units/1_system::lem::decode) and [row_table](1_system.md#5_units/1_system::lem::row_table).

When the block table is fixed, choose pure models $(L_z^0)_{z\in B}$. The center algebra is

$$
        C_B=\{a\in\operatorname{End}_{K_i}P(i):L_z^0a\subseteq L_z^0
                        \text{ for all }z\in B\}.
$$

This is proper since every individual space is nonzero and proper. The algebra is transported by conjugation under the model maps, including all singular solutions by the subspace equations. The actual map $S_i$ works on every subspace of every block, and scalars preserve all subspaces. Thus [model](2_centers.md#5_units/2_centers::lem::model) gives new leaf conditions with witnesses $V_B$ at the blocks. If the $C_B$ are semisimple apply [semisimple_roots](#5_units/6_roots::prop::semisimple_roots) to these children. The bounds on their number still hold.

Otherwise form $P(i)\operatorname{rad}(C_B)V_B$ for each block. Test the resulting table at the centers with one common map for the blocks at each center. If nonfixed, take left cosets of $X_iY_i$ in $H_i$ at the reference center. After moving by the representative, $X_i$ fixes every block and its action on the field is trivial. Use [space_row](#5_units/6_roots::lem::space_row) on $Y_i$. Restore the branch label set as $rX_iD_r$, with the entire $X_i$. If fixed, use pure subspace models and their common preserving algebras as above, now one model per center. The leaf equations for $V_B$ supply the original endpoint on all these subspaces at once. Apply [return_side](2_centers.md#5_units/2_centers::lem::return_side).

All case distinctions on the algebras are uniform by transitivity. At most one step issues probes. In the two subspace steps their number even for all row pairs is at most $(un)^2(u2^s)^2 n=2^{O(s)}$. Every request has dimension at most $\ell n^2p^2\le 2^{O(s)}\mu$ and uses a factor supported on at most $3s/4$ letters. This proves the bounds. $\blacksquare$

---

<a id="5_units/6_roots::prop::synchronize"></a>`prop::synchronize` << [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (Synchronizing the endpoints).**

From any budgeted leaf family one can obtain a side answer or a strict label restriction within the third or the fourth allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer), possibly without probes. All other work is local.

**Proof.**

First use [pairs](5_batches.md#5_units/5_batches::lem::pairs) to finish or obtain proper algebras over the center fields. The reference cosets are now defined on permutations. Form the covering forest of [levels](5_batches.md#5_units/5_batches::def::levels) and apply [large](5_batches.md#5_units/5_batches::prop::large). At a remaining small root family, the children are either all semisimple or all have a nonzero radical, by conjugacy and transitivity. Apply [semisimple_roots](#5_units/6_roots::prop::semisimple_roots) or [radical_roots](#5_units/6_roots::prop::radical_roots).

At every success the projected model algebra, including its singular elements, is fixed in the coordinates of that model. Its reference motion and the witnesses to the current objects retain the actual center maps at every occurrence. Thus any side answer has the covariance of [return_side](2_centers.md#5_units/2_centers::lem::return_side). Only the first failure needing row canonization can use probes, so the allowances do not accumulate. $\blacksquare$

---

<a id="5_units/6_roots::thm::components"></a>`thm::components` << [5_units/2_centers::def::component](2_centers.md#5_units/2_centers::def::component), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Theorem (Reduction for a semisimple coefficient system).**

There is a deterministic reduction giving one of the component answers with its specified allowances, including full covariance on each side when that side is restricted. The local cost is $2^{O(s)}N^{O(1)}$ bit operations.

**Proof.**

The zero vector gives fullness. Otherwise first apply [single_blocks](3_rectangles.md#5_units/3_rectangles::lem::single_blocks). If all rectangles are fixed, inspect their model algebras in fixed order. A proper projection at a nonzero edge is handled by [endpoint](3_rectangles.md#5_units/3_rectangles::lem::endpoint). With no such edge use [edge_maps](3_rectangles.md#5_units/3_rectangles::lem::edge_maps) and the stages in [ratios](4_paths.md#5_units/4_paths::lem::ratios). If the path calculation does not finish with a strict restriction or fullness, take the orbit in [failure](4_paths.md#5_units/4_paths::def::failure). Use [pair_action](4_paths.md#5_units/4_paths::lem::pair_action) and then [pair_leaf](4_paths.md#5_units/4_paths::lem::pair_leaf) if the pair table is fixed.

Every resulting leaf family satisfies the original budget with a common absolute constant, so [synchronize](#5_units/6_roots::prop::synchronize) applies. A step using any probes always returns a strict label restriction and ends this reduction. The direct singleton request is known nonfull by the table test, and all other requests recover exact row classes and complete label sets. The independent choices of units at a fixed label in the component are used in the converse edge test. In the other direction the leaf arguments require only that every actual transition survives with its own endpoint maps.

All graph and model choices come from fixed data or tables already fixed as indexed unit classes. In particular one uses only previous fixed ratios to move an option prefix. The number of stages is at most the number of vertices. Each uses polynomially many options and option pairs. Leaf pairs, the occurrence forest and selected arrows have polynomial total size in the explicit dimensions.

The degrees of center extensions in the child decomposition are at most $p$ over the relevant center field. Large temporary spaces are kept locally, and model-to-current maps only enter the moving data. With [pure](1_system.md#5_units/1_system::lem::pure), [row_table](1_system.md#5_units/1_system::lem::row_table) and the local bounds in the cited reductions this gives the asserted bit cost. $\blacksquare$
