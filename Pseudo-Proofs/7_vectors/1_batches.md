---
namespace: 7_vectors/1_batches
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - ../3_algebra/3_solvable.md
---

# Spans on a batch of positions

A permutation may move tensor factors as well as act inside them. We separate some positions, called a batch, and use all ambient moves outside it to construct a subspace. The actual group can impose relations across this cut. Throughout, products act on the right. We use the bit conventions of [size](../1_model/2_machine.md#1_model/2_machine::def::size) and the fixed presentations of [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

<a id="7_vectors/1_batches::def::mixed"></a>`def::mixed` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear)

**Definition (Mixed action and its canonical image).**
Partition a set of $k$ ordered positions into letter sets $\Omega_i$ of size at least five and sets $\Lambda_j$ of local positions. On each $\Lambda_j$ use a single listed finite group $L_j$. Put

$$
 H\le \widehat G=
 \prod_i\operatorname{Alt}(\Omega_i)
 \times\prod_j\bigl(L_j\wr\operatorname{Sym}(\Lambda_j)\bigr).
$$

Both groups are given by generators. The positions of a local type carry regular fibers. An element $g$ sends $(i,z)$ to $(i^g,zg_i)$, where $g_i$ is its arrow at the source $i$. Thus $(gh)_i=g_i h_{i^g}$. A letter has a trivial local group. A position is fixed trivially if its name is fixed and its arrow is the identity. The support of a subgroup consists of the positions it does not fix trivially. Write $\ell_i$ for the logarithm of the local order, with $\ell_i=0$ on letters.

Let $V$ be a nonzero finite dimensional row space over an explicit finite field $F$. Give matrix lifts of the generators of the **whole** ambient group for a projective action. With $\rho(1)=1$, any lifts satisfy

$$
                   \rho(g)\rho(h)\in F^\times\rho(gh).
$$

Require lifts of elements of the product of the local wreath factors with disjoint supports to commute as matrices, including within a single factor. Give a unital $F$-algebra $C\le\operatorname{End}_F(V)$ by a basis, commuting elementwise with every lift. There is no commutativity requirement within $C$.

For $x\in V$ the object is the cyclic subspace $xC$. The task is to choose a canonical image of $xC$ under $H$, with a realizing element and the full transporter in $H$. Its input size $N$ includes the listed groups, regular domains, dimensions, field data and characteristics by value. For the zero space or $x=0$ return the zero subspace and all of $H$ without using projective notation.

This uses the ambient hypotheses of [YCL_6](../references.md#references::ref::YCL_6). The group $H$ may be an arbitrary subgroup. In particular we impose no composition factor bound on the ambient group or on $H$ here. By [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) we have

$$
                       xC=yC\quad\Longleftrightarrow\quad
                 y=xc\text{ for some }c\in C^\times .
$$

In a projective calculation we can evaluate any generator program for a label. Its scalar ambiguity lies in $C^\times$ and has no effect on these subspaces. For new projective actions used as fixed data, take the ordered generators of [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and normalize the matrix lifts by their first nonzero entries as in [linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear).

---

<a id="7_vectors/1_batches::def::cut"></a>`def::cut` << [def::mixed](#7_vectors/1_batches::def::mixed)

**Definition (Batch, complement and span).**
Use an $H$-invariant family $\mathcal B$ of nonempty subsets of positions. For $B\in\mathcal B$ let $H_B$ preserve $B$ setwise. The group $M_B$ acts only inside $B$, by the alternating group on each $\Omega_i\cap B$ and the full local wreath products on the $\Lambda_j\cap B$. The group $\widehat Y_B$ acts only outside $B$, by the full local wreath products there and the alternating groups on the $\Omega_i\setminus B$ of size at least five. Every letter of a smaller complement is fixed individually. Put

$$
 \begin{aligned}
 H_B^\circ&=H\cap(M_B\times\widehat Y_B),\\
 Q_B&=\operatorname{pr}_{M_B}(H_B^\circ),\\
 U_B(x)&=\operatorname{span}_F\{x\rho(v):v\in\widehat Y_B\}.
 \end{aligned}
$$

For any subspace $U$ write $[U]_C$ for its orbit under $C^\times$. We also use simultaneous orbits $[(U,Z)]_C=\{(Uc,Zc):c\in C^\times\}$ of pairs. Both entries of a pair must use the same unit.

---

<a id="7_vectors/1_batches::lem::cut_actions"></a>`lem::cut_actions` << [def::mixed](#7_vectors/1_batches::def::mixed), [def::cut](#7_vectors/1_batches::def::cut)

**Lemma (Separating the two sides).**
The lifts of $M_B$ and $\widehat Y_B$ commute elementwise. One has

$$
                 H_B^\circ\trianglelefteq H_B,\qquad
                 [H_B:H_B^\circ]\le 48^{|B|}.
$$

Generators of these groups, their projections, a transversal and the restricted complementary action on $U_B(x)$ are computable in polynomial time in the explicit data, the size of the orbit of $B$ and the displayed index. For $h\in H$ and $c\in C^\times$,

$$
               U_{B^h}(x\rho(h)c)=U_B(x)\rho(h)c .
$$

**Proof.**

The cut argument of [YCL_6](../references.md#references::ref::YCL_6) gives both the group and the cost. When two elements commute, the commutator of their lifts is scalar. Fix one element. On its centralizer the scalar is multiplicative, since scalar changes of any lift cancel from the commutator. It is therefore trivial on every perfect subgroup of the centralizer.

On a split letter set the retained complementary group is trivial or perfect. For different factors involving a letter set the whole original letter group is perfect. For two disjoint local moves use the commutation hypothesis. These facts give the required commutation for products.

Traverse the orbit of $B$ to obtain $H_B$. For each letter set cut into two nonempty parts take the sign on the batch side. It also determines the complementary sign. If fewer than five letters remain outside, take their full permutation as well.

The kernel of the joint map is $H_B^\circ$. Indeed the ambient local wreath move splits along any preserved cut. There are at most $|B|$ cut letter sets, each with at most $2\cdot4!$ possible data. Traverse the image, keeping lifts and Schreier generators of its kernel. Compute all projections on the given letters and fibers by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

Close $Fx$ under the lifts of generators of $\widehat Y_B$ by repeated linear span. Dimension bounds the number of strict increases. At stability the lifts and their inverses preserve the space. Restrict their matrices to a fixed row basis. Groups on the retained complementary positions satisfy the same ambient hypotheses. Finally $h^{-1}\widehat Y_B h=\widehat Y_{B^h}$, and $c$ commutes with every lift. Conjugation thus takes the spanning family to the new one up to nonzero scalar factors. $\blacksquare$

---

<a id="7_vectors/1_batches::def::tests"></a>`def::tests` << [def::mixed](#7_vectors/1_batches::def::mixed), [def::cut](#7_vectors/1_batches::def::cut)

**Definition (Corrections on a span and test subgroups).**
For a batch $B$ and $U=U_B(x)$ write $M=M_B$, $Y=\widehat Y_B$. Define

$$
 \begin{aligned}
 P(U)&=\{g\in M:U\rho(g)c_g=U\ \text{for some }c_g\in C^\times\},\\
 C_U&=\{c\in C:Uc\subseteq U\},\qquad A(U)=C_U|_U,\\
 s_U(g)&=(\rho(g)c_g)|_U\qquad(g\in P(U)),\qquad s_U(1)=1 .
 \end{aligned}
$$

A test family gives a finite nonempty set of names $q$ on each batch and a subgroup $L_q(U)\le P(U)_q$. Names transport with the batch under $H$, and within the batch under $M$, with the corresponding right action laws. The complementary group fixes these names. We require covariance as follows. If $B'=B^h$, $a=\rho(h)c$ and $U'=Ua$, then

$$
                         L_{q^h}(U')=h^{-1}L_q(U)h .
$$

Here $c\in C^\times$ and $h\in H$. We require this also within one batch for $h\in M$ and for products of the allowed maps. These requirements apply whenever $U'$ is the corresponding span. All name actions and tests will be explicit. On a fixed span abbreviate $P=P(U)$, $A=A(U)$, $s=s_U$ and define

$$
            D_q(U)=\sum_{\ell\in L_q(U)}s(\ell)A,\qquad
            D_*(U)=\bigcap_q D_q(U)
            \quad\text{in }\operatorname{End}_F(U).
$$

The subgroup $P$ uses the full batch group even when $Q_B$ is smaller. The test subgroup can be smaller than the stabilizer of its name.

---

<a id="7_vectors/1_batches::lem::lift_algebras"></a>`lem::lift_algebras` << [def::mixed](#7_vectors/1_batches::def::mixed), [def::cut](#7_vectors/1_batches::def::cut), [def::tests](#7_vectors/1_batches::def::tests)

**Lemma (Lift algebras on a common space).**
The group $P$ stabilizes $[U]_C$ in $M$. The possible corrected lifts for $g\in P$ form $s(g)A^\times$. They satisfy

$$
             s(g)^{-1}A s(g)=A,\qquad
             s(g)s(g')\in s(gg')A^\times .
$$

Each $D_q$ is a unital algebra containing $A$ and commuting elementwise with the lifts of $Y$ on $U$. For a change $a$ of span as in the test definition, interpreted as a map $U\to U'$, one has

$$
      a^{-1}A(U)a=A(U'),\qquad
      a^{-1}D_q(U)a=D_{q^h}(U'),\qquad
      a^{-1}D_*(U)a=D_*(U').
$$

Given generators of $P$ and the $L_q$ and explicit name data, all the displayed algebras and generator corrections are computable in polynomial time in the given data and the number of tests.

**Proof.**

Commutation with $C$ gives the action on unit orbits, hence the assertion about $P$. The restriction $C_U\to A$ is a surjective unital algebra homomorphism. Its units map onto $A^\times$ by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). An element of $C^\times$ preserving $U$ maps it onto itself by dimension, so its inverse also preserves $U$. Consequently these elements are exactly $C_U^\times$.

If $c_g,c'_g$ correct the same lift, $c_g^{-1}c'_g\in C_U^\times$. Conversely multiplying on the right by any such unit preserves validity. Conjugation by $\rho(g)c_g$ preserves $C$ and $C_U$. A product of two corrected lifts is a correction for the product after absorbing the projective scalar in $C^\times$. This proves both lift identities, with no interchange of the two correcting units.

Normalization and the product identity give

$$
                 \bigl(s(\ell)A\bigr)\bigl(s(\ell')A\bigr)
                    \subseteq s(\ell\ell')A .
$$

Thus the sums are algebras and do not depend on choices of corrections. Each invertible matrix in a unital matrix algebra has its inverse there by its characteristic polynomial. In particular $s(\ell)\in D_q^\times$ for $\ell\in L_q$. By [cut_actions](#7_vectors/1_batches::lem::cut_actions) the corrected matrices and $A$ commute with the complementary action.

For a change of span, conjugation takes $M_B$ onto $M_{B'}$ and normalizes $C$ in the ambient space. It therefore carries restricted corrections bijectively to restricted corrections for the conjugate batch elements. Covariance of the tests gives the asserted algebra identities.

Find $C_U$ by making the composite $U\to V\to V/U$ vanish, with the first map given by the unknown $c$. Restrict a basis to get $A$. For a prescribed $g\in P$ find a unit sending $U\rho(g)$ to $U$ by [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces), composing the two unit witnesses for their common canonical image.

Close $A$ under left multiplication by corrected lifts of generators of $L_q$ and their inverses. The lift identities show that words give exactly the required sum after taking the span. At most $(\dim_F U)^2$ independent matrices can occur. Compute the intersection by linear equations. $\blacksquare$

---

<a id="7_vectors/1_batches::def::batch_row"></a>`def::batch_row` << [def::mixed](#7_vectors/1_batches::def::mixed), [def::cut](#7_vectors/1_batches::def::cut), [def::tests](#7_vectors/1_batches::def::tests)

**Definition (The outer row).**
The row at $B$ is the named object

$$
             R_B(x)=\left(B,\left[\bigl(U_B(x),xD_*(U_B(x))\bigr)\right]_C\right).
$$

The algebra in the second entry acts on the first entry. In particular the formula uses $x\in U_B(x)$ before any movement to a reference space.

---

<a id="7_vectors/1_batches::lem::row_action"></a>`lem::row_action` << [def::mixed](#7_vectors/1_batches::def::mixed), [def::cut](#7_vectors/1_batches::def::cut), [def::tests](#7_vectors/1_batches::def::tests), [def::batch_row](#7_vectors/1_batches::def::batch_row)

**Lemma (The outer information is equivariant).**
The array of all $R_B(x)$ depends only on $xC$ and moves equivariantly under $H$.

**Proof.**

Replacing $x$ by $x\rho(h)c$ replaces $U$ by $Ua$ for $a=\rho(h)c$, by [cut_actions](#7_vectors/1_batches::lem::cut_actions). By [lift_algebras](#7_vectors/1_batches::lem::lift_algebras),

$$
                   (xa)D_*(Ua)=(xD_*(U))a .
$$

Thus the pair moves by the same map in both entries. Taking the simultaneous unit orbit removes the final $c$, including any scalar ambiguity in $\rho(h)$. Now use [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) for an arbitrary change of generator of $xC$. The laws for positions and for subspaces give a genuine action on the array. $\blacksquare$
