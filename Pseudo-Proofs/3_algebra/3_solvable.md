---
namespace: 3_algebra/3_solvable
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - 1_tools.md
---

# Solvable groups on vectors and subspaces

These algorithms use a solvable permutation group on the given cover. The permutation degree need not be small. The decomposition tree is chosen before following the smaller subgroups that arise from fixing earlier answers.

<a id="3_algebra/3_solvable::def::linear"></a>`def::linear` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra)

**Definition (Linear, projective and affine actions).**
An explicit linear action of a permutation group $H$ on an $F$-space $V$ is given by generator matrices for a homomorphism $\rho:H\to\operatorname{GL}(V)$. Projective lifts have the same multiplication rule up to nonzero scalars and act unambiguously on subspaces. A genuine affine action has the form

$$
         v^g=v\rho(g)+f(g),\qquad f(gh)=f(g)\rho(h)+f(h).
$$

Subgroup calculations keep the original permutation domain and evaluate supplied actions by straight-line programs. The matrices of a tuple of maps and the field coordinates are part of the fixed data. For projective calculations one may fix the first nonzero entry of a representative matrix to be one.

---

<a id="3_algebra/3_solvable::lem::scalar"></a>`lem::scalar` << [def::linear](#3_algebra/3_solvable::def::linear), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (From a fixed line to a vector).**
Suppose a nonzero vector has been moved to its canonical line under a genuine linear action of a permutation group or permutation quotient, and the full stabilizer of that line is known. The remaining vector choice and full transporter take polynomial time in the explicit data, including the cover degree and absolute field degree.

**Proof.**

Use the first-nonzero-entry-one basis vector $v$ of the line and write the current point as $a v$. On the preimage $K$ of the line stabilizer in a cover of degree $s$ the action is by a character $\chi:K\to F^\times$. Compute $e_0=|K|$. Divide successively by primes, in fixed order with repetitions, down to $e_j=1$. All prime factors are at most $s$ since $|K|$ divides $s!$. Trial division through $s$ suffices.

The power $a^{e_0}$ is fixed by the entire group. After selecting $a^{e_i}$, put $\ell=e_i/e_{i+1}$. In the current group traverse the orbit of $a^{e_{i+1}}$ under multiplication by $\chi(g)^{e_{i+1}}$. Every point in it is an $\ell$-th root of the selected $a^{e_i}$, so there are at most $\ell$ points. Choose the least, update $a$ by the actual multiplier and retain the target stabilizer by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index).

There are at most $\log(s!)$ divisions and all powers use repeated squaring. The preceding powers are determined by the final scalar. Thus [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) gives its complete stabilizer and the composed witness. At $e_0=1$ the scalar is already fixed. The zero vector has the full group as stabilizer. $\blacksquare$

---

<a id="3_algebra/3_solvable::def::split_data"></a>`def::split_data` << [def::linear](#3_algebra/3_solvable::def::linear)

**Definition (Splitting a solvable action).**
Let a solvable group $H$ act linearly on an absolutely simple $m$-dimensional module over $E$, meaning that it remains simple over an algebraic closure. Fix a chief series $1=N_0\trianglelefteq\cdots\trianglelefteq N_c=H$. For each term take the $E$-algebra $A_i$ spanned by its matrices. Call the action homogeneous for this series if all centers $Z(A_i)$ have dimension one over $E$.

---

<a id="3_algebra/3_solvable::lem::leaf"></a>`lem::leaf` << [def::split_data](#3_algebra/3_solvable::def::split_data), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (The projective image at a homogeneous leaf).**
In the homogeneous case the projective image has order at most $m^{10}$. For every subgroup of $H$ one can choose canonical images of vectors and subspaces and return all maps to them in polynomial time.

**Proof.**

By the chief tensor and projective factor lemmas of [YCL_7](../references.md#references::ref::YCL_7), the module is a tensor product with dimensions $d_i$ satisfying $\prod_i d_i=m$. The action is the tensor product of the projective actions up to a common scalar. For each $d_i>1$, the chief factor $M_i=N_i/N_{i-1}$ acts projectively, the lifts span the full matrix algebra on that factor space, and conjugation by $H$ acts on the classes as on $M_i$. Solvability gives $M_i$ elementary abelian and $|M_i|=d_i^2$.

The conjugation action on the vector group $M_i$ is irreducible by minimal normality. Its image together with translations is a solvable primitive permutation group on $M_i$, since a block containing zero is an invariant additive subgroup. The primitive order bound in [YCL_4](../references.md#references::ref::YCL_4) bounds its order by $|M_i|^4$. This argument only counts the image.

In the common kernel of these conjugation actions a lift on factor $i$ conjugates each representative matrix of $a\in M_i$ to a scalar multiple of itself. This scalar depends only on $a$ and is multiplicative, since the representative of a product differs from the product by a scalar. It is a character of $M_i$. There are at most $|M_i|$ such characters, since a basis of the elementary abelian group of exponent $r$ has at most $r$ choices of image per basis element.

The map from the common kernel to these characters is a homomorphism. If all characters are trivial, the lift commutes in every factor with a full spanning set and acts projectively trivially on the tensor product. Thus the projective image has size at most

$$
                \prod_{i:d_i>1}|M_i|^4 |M_i|=m^{10}.
$$

A subgroup has the same upper bound. Traverse the orbit of the subspace or line under its generators and retain a witness and the full stabilizer using [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). Choose the least encoded object. For a nonzero vector finish with [scalar](#3_algebra/3_solvable::lem::scalar). The bound includes $m=1$. $\blacksquare$

---

<a id="3_algebra/3_solvable::lem::center_split"></a>`lem::center_split` << [def::linear](#3_algebra/3_solvable::def::linear)

**Lemma (Splitting the center of a restriction algebra).**
Let a finite group $H$ act absolutely simply on an $m$-dimensional space over a finite field $E$. For a normal subgroup $N$ of $H$, let $A$ be the $E$-span of its matrices and $z=\dim_E Z(A)$. Over a field extension of degree $a\mid z$, the primitive central idempotents of the extended algebra give $z$ summands of dimension $m/z$. The group permutes the summands transitively. Each is absolutely simple for its full stabilizer.

**Proof.**

We use the splitting argument of [YCL_7](../references.md#references::ref::YCL_7). The translates of a simple $N$-submodule span the whole module, so the restriction to $N$ is semisimple and the image algebra $A$ is semisimple. The primitive central idempotents form a single orbit since the sum of the images over any orbit is invariant under $H$. Hence $Z(A)$ is a product of $t$ isomorphic fields of degree $a$, with $ta=z$.

Extend scalars by degree $a$. The center splits into $z$ copies of the new field. Absolute simplicity gives transitivity again and hence equal dimensions. Over an algebraic closure, a proper nonzero subspace of a summand invariant under its stabilizer would have well-defined translates in all other summands. Their direct sum would contradict absolute simplicity. $\blacksquare$

---

<a id="3_algebra/3_solvable::lem::tree"></a>`lem::tree` << [def::split_data](#3_algebra/3_solvable::def::split_data), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A fixed tree of summands).**
For a solvable permutation group on an absolutely simple module of dimension $m$ over a field of absolute degree $e$, one can construct a tree of summands with the following properties.

- At each genuine algebra split the field degree grows by a factor at most $z$, the number of equal dimensional children, and the dimension of each child is divided by $z$.
- Intermediate nodes grouping children can be inserted so the full node stabilizer acts primitively on its $b$ children, with image of order at most $b^4$.
- The leaves satisfy the homogeneous condition for their full stabilizers. Along a path the product of the branching degrees is at most $m$. Every field has absolute degree at most $em$ and every temporary direct sum has prime-field dimension at most $em^2$.

The construction takes deterministic polynomial time.

**Proof.**

At an inhomogeneous node take the first center of dimension $z>1$ in [split_data](#3_algebra/3_solvable::def::split_data). By [center_split](#3_algebra/3_solvable::lem::center_split), the module splits into $z$ absolutely simple modules for the respective stabilizers over an extension of degree $a\mid z$. The splitting itself works for any finite group. We use solvability to bound the primitive images below.

Choose a tree of blocks for this transitive action on the $z$ summands by repeatedly taking maximal proper blocks. These can be found by closing pairs under invariant equivalence and passing to the induced quotient actions as in [YCL_3](../references.md#references::ref::YCL_3). Move a choice to all translates, inserting the corresponding direct sums as intermediate nodes. The induced action of a full node stabilizer on the children is primitive and solvable, hence has order at most $b^4$ by [YCL_4](../references.md#references::ref::YCL_4). At the original summands continue algebra splitting under their full stabilizers, transporting the construction from one representative to its translates.

A node stabilizer preserves the ancestors of the node in this tree. Intermediate sums need no assertion of absolute simplicity. For each genuine split the product of the inserted branching degrees on a path equals $z$, since the children at a block level have equal sizes. Hence the product on a full path is at most $m$. The relative dimension times absolute field degree never increases **between genuine split entries**. During intermediate grouping use the separate bounds $em$ on the absolute degree and $m$ on the relative dimension. This gives $em^2$ as claimed.

Give the root weight $m$ and divide equally at each split. Each leaf has positive integer weight at least one, so there are at most $m$ leaves. Nonleaves have at least two children and the whole tree has at most $2m-1$ vertices. The constructions use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations), [algebras](1_tools.md#3_algebra/1_tools::prop::algebras) and polynomial work in these sizes. $\blacksquare$

---

<a id="3_algebra/3_solvable::lem::vector_tree"></a>`lem::vector_tree` << [def::linear](#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Choosing an ordinary vector on the tree).**
On the tree of [tree](#3_algebra/3_solvable::lem::tree) a vector has a polynomial time canonical image with full transporter under any given subgroup of the full node stabilizer.

**Proof.**

At a leaf apply [leaf](#3_algebra/3_solvable::lem::leaf). At an internal vertex let the current subgroup be $A$ and take its kernel $K$ on the $b$ children. Enumerate its actual image of size at most $b^4$ and lift representatives for the cosets $rK$. In every branch, after applying $r$ canonize the components under $K$ in fixed order. Keep the stabilizer of the preceding targets and move all the remaining components too. The subgroup used on each child is contained in its full stabilizer, which suffices by induction. Use [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) in the branch and [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) across branches.

Upon returning from a scalar extension use the actual computed group element on the original vector. The scalar extension map is injective and equivariant, so the choice is canonical and the stabilizer unchanged. Fixed transported coordinates identify the summands and all witnesses are on the original permutation cover.

Each branch needs one recursive call per child. The number of occurrences of a fixed tree node is at most the product of $b^4$ over its ancestors, at most $m^4$. Compress subgroups by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and reevaluate the fixed parent actions at every node. The size bounds in [tree](#3_algebra/3_solvable::lem::tree) and the polynomial leaf calculations give the result. $\blacksquare$

---

<a id="3_algebra/3_solvable::lem::affine_solvable"></a>`lem::affine_solvable` << [def::linear](#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Affine points for solvable groups).**
For a solvable permutation group acting affinely on an explicit finite vector space, a canonical point, a witness and the full target stabilizer can be computed deterministically in polynomial time with $p$ charged at value.

**Proof.**

Restrict scalars to the prime field. If the linear part is reducible, choose a maximal proper submodule $W$ and first choose the image of the point modulo $W$. Take a fixed linear lift of the selected image as origin in the chosen fiber. The full target stabilizer acts there affinely on $W$, so [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) gives the reduction. The dimensions of the successive simple quotients sum to the original prime dimension. A zero dimensional space is immediate.

On a nonzero simple module let $J$ be the kernel of the linear part. Then $f|_J$ is an additive homomorphism and its image is invariant under the linear group, by conjugating translations. If the image is the whole space, choose zero. Solve for $j$ with $f(j)=-x$ by expressing the desired translation in the generator images and using the corresponding product.

In this case the stabilizer of zero is generated by the kernel of $f|_J$ and the elements $g j_g$ for generators $g$ with $f(j_g)=-f(g)$. Indeed they fix zero and generate modulo $J$, and the intersection with $J$ is precisely that kernel. The kernel is computed by the augmented linear matrices in [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations).

Otherwise the translation image is zero. Pass to the faithful linear image $H$ for the next argument, retaining the original group for the actual calculation. When $H=1$ the point is fixed. For nontrivial $H$ take a minimal normal subgroup $M$. It is elementary abelian by solvability. Its fixed space is $H$-invariant and is zero by faithfulness and simplicity. Thus $M$ has order prime to $p$, since a $p$-group on a nonzero prime-field space fixes a nonzero vector by the orbit count modulo $p$.

The average of the affine images of any point under $M$ exists and is fixed by $M$. It is the unique fixed point because the linear fixed space is zero. Normality now makes it fixed by $H$. Compute a fixed point directly by the affine equations on the generators and use it as origin. This argument requires no enumeration of $M$.

Over the endomorphism field of a simple module the module becomes absolutely simple without changing its additive set. Indeed its action algebra modulo its annihilator is a full matrix algebra over that field by [algebras](1_tools.md#3_algebra/1_tools::prop::algebras). Apply [vector_tree](#3_algebra/3_solvable::lem::vector_tree) and translate back. In all steps keep the entire cover kernel. The prime dimension bounds the simple tasks, and all affine actions on remaining fibers are written afresh in bases of the original subquotients. Thus summing the costs is polynomial. $\blacksquare$

---

<a id="3_algebra/3_solvable::lem::glue_space"></a>`lem::glue_space` << [def::linear](#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A subspace across an invariant summand).**
Let a solvable permutation group act linearly on $V$ with invariant subspace $W$. One can canonize a subspace $U$ with full transporter using one subspace choice on $W$, one on $V/W$ under the resulting subgroup and polynomial additional work.

**Proof.**

First choose $A=U\cap W$ and then $B=(U+W)/W$ under the stabilizer of the first choice, updating $U$ throughout by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). Now the group preserves $A$ and $B$. Take a fixed linear section $s:B\to V$ and write

$$
      F_U:B\to W/A,\qquad F_U(v)=w+A\quad\text{when }s(v)+w\in U.
$$

Existence follows from the definition of $B$, and all possible $w$ differ exactly by $A$. This is a linear map and determines $U$ by taking all indicated pairs. The current group acts on this space of maps by

$$
          F_{U^g}(v^g)= F_U(v)^g+\big(s(v)^g-s(v^g)\big)+A .
$$

This is an affine action on $\operatorname{Hom}(B,W/A)$, since the correction is independent of $F_U$ and the linear part is change of coordinates. Composition follows from the action on the subspaces, which correspond bijectively to all such maps. Use [affine_solvable](#3_algebra/3_solvable::lem::affine_solvable) to finish. This last procedure uses no subspace choice on an arbitrary module. $\blacksquare$

---

<a id="3_algebra/3_solvable::thm::solvable"></a>`thm::solvable` << [def::linear](#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Solvable permutation groups).**
Let $H$ be an explicitly given solvable permutation group over a fixed ordered permutation domain. For a genuine affine action on a finite vector space one can canonize a point, and for a projective action one can canonize a linear subspace. Both algorithms supply the entire transporter on $H$ and run in deterministic polynomial bit time with $p$ at value.

**Proof.**

The affine case is [affine_solvable](#3_algebra/3_solvable::lem::affine_solvable). For linear actions on subspaces first split a reducible module by [glue_space](#3_algebra/3_solvable::lem::glue_space). The two smaller ambient dimensions sum to the starting dimension. Choose each invariant subspace from the current action alone. A zero space is immediate.

On a simple module over $F$ that is not absolutely simple let its endomorphism field have degree $a$ over $F$. Extend scalars to that field. The center of the action algebra splits into $a$ components by the distinct embeddings. By the full matrix description in [algebras](1_tools.md#3_algebra/1_tools::prop::algebras) this gives $a$ invariant absolutely simple summands of dimension $\dim_F(V)/a$. Extend the input subspace by scalar extension as well.

Repeatedly use [glue_space](#3_algebra/3_solvable::lem::glue_space) with the first summand and the sum of the others, treating each summand once under the subgroup then allowed. The original subspace is recovered by applying the returned group element in the original coordinates. Extension of scalars is injective on subspaces, as seen from reduced row echelon bases.

For an absolutely simple summand use its fixed tree from [tree](#3_algebra/3_solvable::lem::tree), constructed for the full group acting on that summand before restrictions. Use the argument of [vector_tree](#3_algebra/3_solvable::lem::vector_tree) for the kernel on the children. Within each branch, replace the successive component choices by [glue_space](#3_algebra/3_solvable::lem::glue_space) on the first child and the remaining sum, continuing on the quotient. Handle the affine graph maps on return. There is just one subspace call per child in the branch. For any smaller subgroup use the same tree and the subgroup version of [leaf](#3_algebra/3_solvable::lem::leaf). Thus even after fixing a first target a fresh algebra decomposition of each child is unnecessary.

For an initial space of relative dimension $m$ and absolute field degree $e$, the dimensions of the first simple pieces sum to $m$. The initial scalar extension on a piece of dimension $u$ yields $a$ pieces of dimension $u/a$ over a field of degree $ea$, preserving the product at every such entry. By [tree](#3_algebra/3_solvable::lem::tree) each later temporary direct sum has prime dimension at most $em^2$. Each space of graph maps has prime dimension at most $em^3$, since its relative dimension is at most the square of that of the ambient space and the absolute field degree is at most $em$.

The node multiplicity bound $m^4$ from [vector_tree](#3_algebra/3_solvable::lem::vector_tree) still applies, and each use of [glue_space](#3_algebra/3_solvable::lem::glue_space) adds only an affine calculation of polynomial cost. The initial reducible splits have a linear number of nodes. Together these facts give a polynomial bound.

Finally a projective action induces a genuine linear action by conjugation on $\operatorname{End}_F(V)$. Encode $U$ by

$$
              \{a\in\operatorname{End}_F(V):\operatorname{im}a\subseteq U\}.
$$

The sum of these images is $U$ by rank-one maps, with the zero case immediate. The encoding is injective and equivariant under $a\mapsto \rho(g)^{-1}a\rho(g)$, and scalar discrepancies cancel. The single dimension increase is quadratic. The linear result gives the claimed canonical subspace and exact transporter. $\blacksquare$
