---
namespace: 13_refinement/1_nonmodular
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
  - ../4_tables/6_general.md
  - ../7_vectors/5_coordinates.md
  - ../7_vectors/6_affine.md
  - ../11_bounds/5_selection.md
---

# Affine actions with a coprime linear image

The refinement argument will act on spaces of dimension polynomial in the number of listed subsets. These spaces need no certificate of origin from a permutation module. We use the string and double coset algorithms after their recurrences have been solved. The weight argument follows [YCZ](../references.md#references::ref::YCZ). We derive its degree comparison here from the simple group and classical model estimates of Ye, Chu and Lin.

<a id="13_refinement/1_nonmodular::lem::coprime_weight"></a>`lem::coprime_weight` << [7_vectors/5_coordinates::def::leaf](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::def::leaf)

**Lemma (A weight bound independent of the permutation source).**
For a homogeneous input of dimension $m$ over a field of characteristic $p$ with $p\nmid |H|$, the sum $\Sigma$ over the original simple slots is $O(\log m)$.

**Proof.**

Let $T_v$ be the simple group in a slot and $h_v$ the dimension of its projective factor in [coordinates](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::lem::coordinates). Each $T_v$ is a section of $H$, so $p\nmid |T_v|$. Conjugation on the endomorphism space of the factor is a faithful genuine representation of dimension $h_v^2$. Averaging yields complete reducibility. Hence it has a nontrivial simple constituent over the algebraic closure.

Write $T=T_v$ and let $e=D_0(T)$ be the smallest degree of a nontrivial irreducible complex representation. First $e\le h_v^2$. Indeed the primitive central idempotents of the complex group algebra have the form

$$
          e_\chi=\frac{\chi(1)}{|T|}\sum_{g\in T}\chi(g^{-1})g .
$$

Their coefficients lie in $\mathbb Z[\zeta_{|T|},1/|T|]$ by the eigenvalues of group elements. Reduce at a prime over $p$ into $\overline{\mathbb F}_p$. On the regular module the characteristic polynomial of multiplication by $e_\chi$ is

$$
                  X^{|T|-\chi(1)^2}(X-1)^{\chi(1)^2}.
$$

The polynomial reduces with the same two multiplicities. The reduced idempotents are therefore nonzero, orthogonal and of the same ranks. They remain primitive since the dimension of the center is the number of conjugacy classes in either field, by the class sums. Both algebras are split semisimple, so the dimensions of their simple modules are the square roots of these ranks. The idempotent of the trivial module stays the trivial one. This gives the inequality from the nontrivial constituent above.

We next prove $\mu(T)\le e^c$ for an absolute $c$ using the families of [YCL_4](../references.md#references::ref::YCL_4). A nontrivial representation is faithful. In $A_j$ the disjoint three-cycles give an elementary abelian group of rank $\lfloor j/3\rfloor$. The characters occurring in a faithful restriction must span its dual, so $e\ge\lfloor j/3\rfloor$, whereas $\mu(T)\le j$.

For a classical model of natural dimension $l\ge16$ and field parameter $q$, use the matrix subgroup of [YCL_5](../references.md#references::ref::YCL_5) arising from $\operatorname{SL}_j(q)$, with $j\ge(l-2)/2$. Its first-row unipotent subgroup $\mathbb F_q^{j-1}$ embeds in $T$. The lower block $\operatorname{SL}_{j-1}(q)$ permutes all nontrivial characters transitively. Indeed these are the maps $x\mapsto\psi(xz)$ for nonzero columns $z$ and one fixed nontrivial additive character $\psi$ of $\mathbb F_q$. Faithfulness forces one such character to occur, hence all of them. The action on projective points has a nontrivial orbit over a field of size at most $q^2$, giving

$$
           e\ge q^{j-1}-1,\qquad
           \mu(T)\le q^{2l}\le(e+1)^8 .
$$

For the remaining Lie families the rank is bounded and the order estimate in the proof of the model proposition of [YCL_5](../references.md#references::ref::YCL_5) gives $|T|\le e^{O(1)}$. The remaining finite list is absorbed since $e\ge2$. Thus

$$
       \log\mu(T_v)\le c\log D_0(T_v)\le 2c\log h_v .
$$

The product of the $h_v$, with multiplicities, is at most $m$ by [coordinates](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::lem::coordinates). Summing proves the assertion, including the empty sum for $m=1$. $\blacksquare$

---

<a id="13_refinement/1_nonmodular::lem::coprime_simple"></a>`lem::coprime_simple` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A single simple module).**
Let $H\in\widehat\Gamma_d$ be an explicit permutation quotient, $d\ge5$, with a simple action on an $a$-dimensional $\mathbb F_p$-space and $p\nmid|H|$. A canonical image of any vector, a witness and the full target stabilizer can be found in $(Q_dN)^{O(1)}$ bit operations. The characteristic is charged by value and may exceed $d$.

**Proof.**

1. **Splitting.** Repeat the decomposition in the proof of [ordinary](../7_vectors/6_affine.md#7_vectors/6_affine::prop::ordinary). The only use of the source estimate [inherit](../7_vectors/6_affine.md#7_vectors/6_affine::lem::inherit) there is the cost of a homogeneous input. Indeed the commuting endomorphism field makes the initial space absolutely simple. A split at a center of dimension $z>1$ extends the field by degree at most $z$ and gives $z$ summands of equal dimension, permuted transitively. Each summand is absolutely simple for its stabilizer. These constructions use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras), [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and the splitting argument in [YCL_7](../references.md#references::ref::YCL_7).

   In each of the $z$ rows move the summand to the fixed reference summand, choose the image under its stabilizer and encode the full reverse coset by [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records). Select the rows together by [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables). The chosen table determines an actual image because all components of the extended vector are included and the original space embeds injectively. Using a table witness on the original vector also recovers its complete transporter.

2. **Homogeneous nodes.** At every descendant the acting group is a subgroup of $H$, or its image. Its order is prime to $p$. On a homogeneous node of relative dimension $m$ apply [homogeneous](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::prop::homogeneous). By [coprime_weight](#13_refinement/1_nonmodular::lem::coprime_weight) the extra factor $2^{O(\Sigma)}$ is polynomial in $m+2$. The underlying action has the required composition factors by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). The argument for a homogeneous input charges the characteristic by value and uses no bound of the form $p\le d$.

3. **Closed cost.** The dimension times the absolute field degree after each split is at most $a$. The node count is at most $2a-1$ by the calculation in [ordinary](../7_vectors/6_affine.md#7_vectors/6_affine::prop::ordinary). All tables are on the original quotient or its subgroups. In [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) each requested wreath product has a permutation cover of size polynomial in $Q_dN$ by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) and belongs to $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Use [quotient](../11_bounds/5_selection.md#11_bounds/5_selection::cor::quotient) on each request. No table sends back a new vector problem of this chapter. The bounds in [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) now give the claimed total. $\blacksquare$

---

<a id="13_refinement/1_nonmodular::prop::coprime"></a>`prop::coprime` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [7_vectors/6_affine::def::affine_input](../7_vectors/6_affine.md#7_vectors/6_affine::def::affine_input)

**Proposition (Affine selection with a coprime linear image).**
Let $d\ge5$ and let $H\in\widehat\Gamma_d$ be an explicit permutation quotient. Give any affine action on a vector space over a finite field of characteristic $p$ such that the order of the linear image is prime to $p$. A point admits a deterministic canonical image, a realizing element and the full target stabilizer on the given cover in $(Q_dN)^{O(1)}$ bit operations. The affine image may have order divisible by $p$.

**Proof.**

Restrict scalars to $\mathbb F_p$. Take successive simple quotients as in [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Each current linear image is a section of the initial one, since passage to a fiber changes only the translation term and restricts the linear maps.

Use [linear_kernel](../7_vectors/6_affine.md#7_vectors/6_affine::lem::linear_kernel). Either the translations solve this quotient or the affine action descends to its faithful linear image. In the latter case average the images of zero over this group. Its order is invertible, and affine transformations preserve such averages, so a fixed point exists. Compute one by solving the generator equations. Take it as origin and apply [coprime_simple](#13_refinement/1_nonmodular::lem::coprime_simple) on the linear image. Pull the entire answer back.

Move the point by a witness and continue in the selected fiber with the full stabilizer by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). If the prime dimension is $u>0$, the successive quotient dimensions sum to $u$ and at most $2u-1$ tables occur. Recompute the modules on the original cover with compressed groups by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The costs add. Dimension zero is immediate. $\blacksquare$
