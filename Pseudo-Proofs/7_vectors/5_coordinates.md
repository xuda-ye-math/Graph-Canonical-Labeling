---
namespace: 7_vectors/5_coordinates
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
  - ../4_tables/1_records.md
  - 1_batches.md
  - 4_heavy.md
---

# From a homogeneous module to weighted positions

Here the actual group has a composition factor bound. The auxiliary groups that give coordinates to the module need not have that bound. The group for the final table will be the actual group on the original presentation.

<a id="7_vectors/5_coordinates::def::leaf"></a>`def::leaf` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear)

**Definition (Homogeneous input and the original slots).**
Let $H\in\widehat\Gamma_d$, $d\ge5$, be an explicit permutation quotient with a genuine absolutely simple action $\rho$ on an $m$-dimensional space $V$ over a finite field $E$, $m\ge1$. Absolute simplicity means that scalar extension to an algebraic closure is still simple. Use the size $N$ of [size](../1_model/2_machine.md#1_model/2_machine::def::size), including the characteristic by value. Fix a chief series and the corresponding algebras

$$
      1=N_0<N_1<\cdots<N_c=H,\qquad
      M_i=N_i/N_{i-1},\qquad A_i=\operatorname{span}_E\rho(N_i).
$$

The input is homogeneous for this series if every $A_i$ has center $E1_V$. Since each $A_i$ contains the scalars, this is the dimension-one condition of [split_data](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::split_data), now for an arbitrary group in $\widehat\Gamma_d$. A layer is active if the centralizer of $A_{i-1}$ in $A_i$ has dimension greater than one. For each active nonabelian layer use one slot $v$ for **each** simple factor $T_v$ of $M_i$. With $\mu(T)$ the least proper subgroup index, put

$$
                         \Sigma=\sum_v\log\mu(T_v).
$$

The sum counts multiplicities and is formed before taking tensor powers or discarding any coordinates. All ambient choices, including this series, are made on the fixed group and module independently of the input vector.

---

<a id="7_vectors/5_coordinates::lem::coordinates"></a>`lem::coordinates` << [def::leaf](#7_vectors/5_coordinates::def::leaf), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Separating projections with linear transitions).**
For a homogeneous input there is an explicit extension $F/E$ of degree at most $m$ and a family of surjections

$$
       \pi_\alpha:(F\otimes_E V)^{\otimes4}\longrightarrow W_\alpha,
       \qquad \bigcap_\alpha\ker\pi_\alpha=0 .
$$

The tensor power here is over $F$. The number of labels and total target dimension are $(m+2)^{O(1)}$. There is an action of $H$ on the labels with invertible linear transitions satisfying

$$
 \begin{aligned}
            \pi_\alpha D_{\alpha,g}
               &=\rho(g)^{\otimes4}\pi_{\alpha^g},\\
            D_{\alpha,g}D_{\alpha^g,h}
               &=D_{\alpha,gh}.
 \end{aligned}
$$

All the fixed data, including the transitions on generators, can be constructed in $(Q_d N)^{O(1)}$ bit operations.

**Proof.**

We specify the structural results used from [YCL_7](../references.md#references::ref::YCL_7). The chief tensor decomposition at an absolutely simple homogeneous input gives one factor of dimension $d_i>1$ for each active elementary abelian layer and a factor of dimension $h_v\ge2$ for each simple slot. Their dimensions satisfy

$$
                        \prod_i d_i\prod_v h_v=m .
$$

The action respects the factors up to scalars and permutes simple slots within a chief layer. The inner simple group acts projectively faithfully and absolutely simply on its factor. Fixed transports to a representative slot of each layer identify arrows projectively with actions of the actual conjugation image $J_v$ of a slot stabilizer, where

$$
                 \operatorname{Inn}(T_v)\le J_v\le\operatorname{Aut}(T_v).
$$

The construction uses centralizers in the nested full matrix algebras and intertwining matrices on the chosen tensor factors. Its inputs are supplied by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). All $T_v$ are sections of $H$, so the effective letter and list constructions of [YCL_4](../references.md#references::ref::YCL_4) apply by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). For $A_b$ with $b\ge7$ they give the natural $b\le d$ letters with $A_b\le J_v\le S_b$. In the other cases $|J_v|\le|T_v|^2\le Q_d^{1024}$. The alternating cases with five or six letters can therefore be treated by lists.

Take four copies of each factor, regrouping by factor. The fourth-power construction of [YCL_7](../references.md#references::ref::YCL_7) on the elementary abelian layers uses a direct sum of permuted lines. For an active elementary abelian layer of exponent $\ell$ an extension of degree $\ell$ over $E$ suffices, and $\ell\mid d_i$ since the layer has order $d_i^2$. Take a common extension of degree the least common multiple of these primes, using degree one for an empty list. This degree divides $\prod_i d_i$, hence is at most $m$. Projecting to the permuted summands contributes at most $m^4$ label choices.

At each alternating slot with $b\ge7$ use the complementary alternating subgroup projections of [YCL_7](../references.md#references::ref::YCL_7) in each of the four copies. Choose the size and quotient family once at a representative of the layer. Use the same family in all four copies and carry it to the other slots by the fixed transports. The local label is an ordered quadruple of subsets of size $j$, with

$$
                 j+\log\binom bj\le32\log h_v .
$$

There are at most $h_v^{128}$ choices. Call the slot compressed. Its retained set $R_v$, the union of the four subsets, has size $s_v\le128\log h_v$. The alternating group on its complement acts projectively trivially on each of the four quotients. The choices include every such quadruple and the arrows transport their kernels.

On the other slots use the whole-type rational refinement of [YCL_23](../references.md#references::ref::YCL_23). The hypotheses for it are precisely the listed stabilizer image and the projectively faithful absolutely simple inner action above. A refined type uses nonzero linear functionals on the fourth power over the current coefficient field, one per selected kernel. Their kernels intersect in zero and move under all slot arrows, including the outer actions.

For an absolute $C$ each such slot contributes at most $(h_v+2)^C\le h_v^{2C}$ choices. Any uncompressed slot left with its entire fourth power has either $\log|T_v|=O(\log\mu(T_v))$ or a large classical model in the coefficient characteristic.

Tensor the local projections and take all products of labels, retaining zero values at every stage. The number of choices is bounded by $m^{132+2C}$, and each target has dimension at most $m^4$. Each local map into the direct sum of all its outputs has a left inverse. Tensoring the left inverses proves joint injectivity. Tensor products of the individual surjections are surjective, and the transported kernels give a well-defined induced arrow between quotients.

For a linear section $s_\alpha$ of $\pi_\alpha$, compute

$$
                 D_{\alpha,g}
                    =s_\alpha\rho(g)^{\otimes4}\pi_{\alpha^g}.
$$

A change of section contributes a vector in the source kernel, killed at the destination. This proves the first asserted identity. Applying it twice and using surjectivity proves exact composition. These are the arrows of the original linear action, with the scalars restored. The group lists are constructed one slot at a time. The rational refinement and the fourth-power construction have the stated bit bound, and the remaining linear operations on these polynomially many spaces have that bound by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). $\blacksquare$

---

<a id="7_vectors/5_coordinates::lem::cover"></a>`lem::cover` << [def::leaf](#7_vectors/5_coordinates::def::leaf), [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/4_heavy::def::weighted](4_heavy.md#7_vectors/4_heavy::def::weighted), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A cover of the action at a label).**
Fix $\alpha$ of [coordinates](#7_vectors/5_coordinates::lem::coordinates). There is a computable homomorphism $\varphi:H_\alpha\twoheadrightarrow A_\alpha\le P_\alpha$ into a formal permutation group with a projective action on $W_\alpha$. Its restriction along $\varphi$ agrees on lines with the true transitions. There are a subgroup $P_\alpha^1\le P_\alpha$ and a surjection $\theta:\widehat G\twoheadrightarrow P_\alpha^1$. Put

$$
              A_\alpha^1=A_\alpha\cap P_\alpha^1,\qquad
              \widetilde A_\alpha=\theta^{-1}(A_\alpha^1).
$$

The pulled-back projective action on $W_\alpha$ with actual group $\widetilde A_\alpha$ gives the weighted line problem. Use

$$
               u_\star=\max(64,129\lceil\log(m+2)\rceil)
$$

for $u$ and the least allowed $\mathfrak r$. Then

$$
 \begin{aligned}
              k&\le129\log m\le u_\star,\\
              \mathfrak r&=O\bigl(r_d+\log(2+\log(m+2))\bigr),\\
              \log[A_\alpha:A_\alpha^1]+W&=O(\log m+\Sigma).
 \end{aligned}
$$

Construction including a transversal costs $2^{O(\log m+\Sigma)}(Q_dN)^{O(1)}$. Each separate presentation, local list, generator map and coset representative has length $(Q_dN)^{O(1)}$.

**Proof.**

Apply the formal group construction of [YCL_7](../references.md#references::ref::YCL_7) with the permitted family of projections just described. At each compressed slot the formal group keeps the permutation of $R_v$ and the sign on its complement, omitting a vacuous sign. It is the image of the quadruple stabilizer in $J_v$. The omitted kernel is an alternating group acting projectively trivially on all four quotients.

Use transports from the actual $J_v$-orbit of the quadruple to identify the representative and its copies. For a slot with its whole fourth power use $J_v$. Group by chief layer and, in the compressed case, by quadruple orbit. Allow independent local moves and permutations within each type to obtain $P_\alpha$. Represent a listed $J_v$ on a regular domain and give an otherwise empty formal slot a dummy point so that its name permutation is visible.

Omit the elementary abelian line factors and the whole types refined to lines only from these formal data. At the fixed label, the tensor of the arrows on such factors, including the permutation of their one-dimensional spaces, contributes a scalar. Their labels still occur in $\alpha$ and their scalars in $D_{\alpha,g}$. Thus $\varphi$ records the actual formal moves of $H_\alpha$. We do not require the projective representation of $A_\alpha$ to be faithful. The intersection in the statement is in the formal group.

The coordinate cover proposition of [YCL_24](../references.md#references::ref::YCL_24) applies to this refined family before any assumption on a permutation source. We spell out its size and action conditions. Put $\lambda_\star=\lceil\log(u_\star+2)\rceil$. At compressed slots with $s_v+2\ge\lambda_\star$ fix the names individually. If there are $l>0$ of them, then $l\le\log m$ and

$$
          \log(l!)\le l\lambda_\star
                   \le\sum_v s_v+2l\le128\log m+2l .
$$

Inside each such slot keep independent alternating groups on the membership classes of the four subsets that have size at least five. There are at most fifteen nonempty patterns in the union. The complementary sign, the parities and the permutations on the smaller classes cost index at most $2(4!)^{15}$ per slot. These retained alternating groups give the ordinary letter sets.

For compressed slots with $s_v+2<\lambda_\star$ keep the formal groups and name permutations, using permutation matrices on $s_v+2$ binary coordinates including two sign points, fixed locally when unnecessary. These are light positions even in odd coefficient characteristic. Their local group logarithms are at most $1+\log(s_v!)=O(\lambda_\star^2)$.

For a slot retaining the whole fourth power with $\log|T_v|=O(\log\mu(T_v))$, remove its local group at logarithmic index at most $2\log|T_v|$ and keep one trivial binary position. For the other whole slots retain the inner group and use the listed classical cover over the coefficient characteristic. The cover proposition gives weight $O(\log\mu(T_v))=O(r_d)$ and logarithmic index $O(\log\mu(T_v))$ for this restriction.

Permutations of copies of a type are retained in both cases. Local models are identical on copies. Only these last classical covers can be heavy. Disjoint slot moves have commuting lifts on separate tensor factors. Distinct retained alternating groups inside a single slot commute projectively and their scalar commutators vanish by perfectness, as in [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions).

There are at most $128\log m$ ordinary letters and at most $\log m$ other positions. Adding the weights and the logarithms of the restrictions gives the bounds, since the index inside $A_\alpha$ is at most the ambient index. At $m=1$ there are no positions. The quoted construction gives the individual list and bit bounds, including the regular domains.

To retain correlations, traverse right cosets in $A_\alpha$, identifying $g,g'$ precisely when $g(g')^{-1}\in P_\alpha^1$. Membership is a test of the prescribed slot restrictions. Equivalently use fixed coset encodings on the formal permutation domain. By [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) this gives the intersection and a transversal at cost polynomial in the index and individual lengths.

Lift generators of $A_\alpha^1$ through the surjective $\theta$ and include the **entire** kernel, generated by the independent local cover kernels. This gives the indicated full preimage. All these steps use the actual image and available lifts, even if $\widehat G$ or $P_\alpha$ has other composition factors. $\blacksquare$

---

<a id="7_vectors/5_coordinates::lem::one_coordinate"></a>`lem::one_coordinate` << [def::leaf](#7_vectors/5_coordinates::def::leaf), [7_vectors/4_heavy::def::weighted](4_heavy.md#7_vectors/4_heavy::def::weighted), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A vector on a named coordinate).**
For fixed $\alpha$, canonicalization of $z\in W_\alpha$ under $H_\alpha$ with the true transitions and full transporter costs $2^{O(\Sigma)}(Q_d N)^{O(1)}$ bit operations without external requests.

**Proof.**

Return zero and all of $H_\alpha$ for $z=0$. Otherwise first work with the line $Fz$. In [cover](#7_vectors/5_coordinates::lem::cover) invert the right coset representatives to obtain $tA_\alpha^1$. Move the line by the formal action of $t\in A_\alpha$. Within this branch use [lines](4_heavy.md#7_vectors/4_heavy::thm::lines) on $\widetilde A_\alpha$ with the lifted action. All lifts of a label agree on lines. Elements of $\ker\theta$ can move the marks on the heavy positions. They were included in the calculation on the cover, and they preserve every output line.

If the full transporting set upstairs in this branch is $T_t$, the transporter of the moved line in $A_\alpha^1$ is precisely $\theta(T_t)$. Indeed every effective move downstairs lifts, and each such lift has the same effect on the line. Combine the tied branches by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). In the original label stabilizer the full line transporter is

$$
                 \varphi^{-1}
                 \left(\bigcup_{t\ \mathrm{winning}}t\theta(T_t)\right).
$$

The union is a coset in the actual $A_\alpha$ by the branch lemma, so [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) gives its full inverse image, including $\ker\varphi$. This kernel can change the scalar on the line.

Use any resulting label on $z$ by the genuine $D_{\alpha,g}$. The target line stabilizer in $H_\alpha$ acts there by true multipliers. Apply [scalar](../3_algebra/3_solvable.md#3_algebra/3_solvable::lem::scalar) to choose the coefficient in its actual orbit relative to the line basis with first nonzero entry one. This yields a reachable vector and the entire remaining transporter by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). The line basis itself need not be reachable.

The transversal count and the cost per branch multiply just once. The estimates of [cover](#7_vectors/5_coordinates::lem::cover) and $\log^2(2+\log(m+2))=O(\log(m+2))$ give

$$
      \log[A_\alpha:A_\alpha^1]+W+u_\star+\mathfrak r^2
                 =O(\Sigma+\log(m+2)+r_d^2).
$$

Since $m\le N$, the claimed cost follows. The scalar calculation is polynomial in the explicit data, including the absolute degree of $F$ and the characteristic by value. $\blacksquare$

---

<a id="7_vectors/5_coordinates::prop::homogeneous"></a>`prop::homogeneous` << [def::leaf](#7_vectors/5_coordinates::def::leaf), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (One table on the original leaf group).**
A vector in a homogeneous input has a canonical image with full transporter at local bit cost $2^{O(\Sigma)}(Q_dN)^{O(1)}$ and at most one general table on $H$. That table has $(m+2)^{O(1)}$ rows with a single record each and length $(Q_dN)^{O(1)}$.

**Proof.**

Use the rows

$$
                     (\alpha,z_\alpha),\qquad
                     z_\alpha=x^{\otimes4}\pi_\alpha .
$$

The transitions of [coordinates](#7_vectors/5_coordinates::lem::coordinates) make this a genuine equivariant array. Move each name to the first one in its orbit and move its vector by the exact arrow. In the reference stabilizer use [one_coordinate](#7_vectors/5_coordinates::lem::one_coordinate). The chosen named vector and the full coset back to the input row form the record of [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records), including the reference name even at a zero value.

Submit these records as a single [table](../4_tables/1_records.md#4_tables/1_records::def::table) under $H$ with the original label action. The cost of preparing the polynomial number of rows satisfies the local bound. The returned row data consist only of fixed coordinate values and permutation cosets on the starting cover. Local lists and branch histories do not enter the table.

Apply any realizing label of this table to $x$ over $E$, obtaining $y$. Losslessness of the records and joint injectivity of the projections show that the table target determines $y^{\otimes4}$ uniquely. Its target stabilizer is exactly $S=H_{y^{\otimes4}}$. If $y=0$ then $x=0$ and the answer is immediate.

For another vector $y'$ in this fiber, choose an $E$-linear form $\eta$ with $\eta(y)=1$ and extend it to $F$. Contract the last three factors of the equal fourth powers. Then

$$
                         y=\eta(y')^3 y'.
$$

In particular the two vectors are on the same $E$-line with ratio a fourth root of unity. This includes characteristic two. Thus the orbit $y^S$ over $E$ has at most four points. Traverse it, take its least member and compute its stabilizer by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) all vectors remaining after fixing the table are in this single $S$-orbit, and all final transporters are obtained by restoring the table witness.

The scalar choices at the coordinates recover their vectors. The last orbit traversal removes the remaining ambiguity in the original vector. $\blacksquare$
