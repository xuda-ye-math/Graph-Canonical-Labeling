---
namespace: 7_vectors/6_affine
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
  - ../4_tables/1_records.md
  - ../4_tables/2_wreath.md
  - ../4_tables/6_general.md
  - 5_coordinates.md
---

# Affine points and small conjugacy classes

For a linear module the source will bound the total cost of its original simple slots. For an affine action the translation term need not have any such origin. We handle the term without increasing the module by an extra coordinate. Throughout, groups in $\widehat\Gamma_d$ use the explicit quotient conventions of [section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), with $d\ge5$.

<a id="7_vectors/6_affine::def::source"></a>`def::source` << [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Permutation source).**
A module has a permutation source on $a$ points, $a\ge1$, in the following sense of [YCL_7](../references.md#references::ref::YCL_7). Start with $R\le S_a$ and an elementary abelian section $M=A/B$ with $B\le A$ both normal in $R$. Use the conjugation module

$$
                   (xB)^g=g^{-1}xgB\qquad(x\in A,\ g\in R).
$$

The initial space is over the prime field of this section. The permitted operations are restriction of the acting group to a subgroup, passage to an image of the acting group through which the action factors, taking an invariant subspace or a quotient module, taking a finite direct sum of copies of the **same** module, and extension or restriction of scalars. Actions through images are read on the corresponding lifted subgroups of $R$. Presenting a group on permutation points alone does not assert a source for an arbitrary representation of that group.

We use a source as a mathematical hypothesis for the estimate. The algorithm does not need a certificate of the construction. The size $N$ includes $d,p,n_0$ at value and excludes the estimates $a,L$. For dimension at most $n_0$ use $L=(n_0+2)^{\log d}$ without source data. When the linear part has a source on $a$ points use $L=\min\{(n_0+2)^{\log d},a+2\}$.

---

<a id="7_vectors/6_affine::lem::inherit"></a>`lem::inherit` << [def::source](#7_vectors/6_affine::def::source), [7_vectors/5_coordinates::def::leaf](5_coordinates.md#7_vectors/5_coordinates::def::leaf), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Source cost through changes of coordinates).**
For every homogeneous input of dimension $m\le n_0$ the weight satisfies $\Sigma=O(\log L)$. When present, the source persists through successive group restrictions, linear subquotients, passages to acting images, recognition of a commuting endomorphism field and finite scalar extensions. For a homogeneous input of this origin, the sum over its original simple slots satisfies

$$
                          \Sigma=O(\log(a+2)).
$$

If $a\le(Q_dN)^{O(1)}$, the local cost of [homogeneous](5_coordinates.md#7_vectors/5_coordinates::prop::homogeneous) is $(Q_dN)^{O(1)}$.

**Proof.**

By [coordinates](5_coordinates.md#7_vectors/5_coordinates::lem::coordinates) there are at most $\log m$ slots. Each $\mu(T_v)\le d$ by [YCL_4](../references.md#references::ref::YCL_4). This proves the estimate without a source.

Now suppose there is a source. For each restriction take the preimage in the preceding lifted group. At any stage on the last lifted subgroup $K\le R$ the underlying prime-field action is a subquotient of a finite sum of copies of $M|_K$. Preimages of subspaces of quotients give this assertion for nested subquotients. A scalar extension of degree $e$ gives $e$ copies on restriction to the old field, by a field basis. If a field $E$ of endomorphisms commutes with the group on a prime-field space $V$, then viewing $V$ as an $E$-space is allowed by the equivariant $E$-linear surjection

$$
            E\otimes_{\mathbb F_p}V\longrightarrow V,\qquad
                                   c\otimes v\longmapsto cv .
$$

None of these operations increases the permutation degree of the source.

The active-layer weight proposition of [YCL_7](../references.md#references::ref::YCL_7) applies to the resulting homogeneous module, with the current chief series. Its first estimate is precisely the displayed sum of minimum-index logarithms, counted with multiplicities. It is used **before** taking the fourth power, including even the slots that later give only lines. In particular the coefficient spaces of the final projections need no new source. When $a\le (Q_dN)^{O(1)}$, the resulting source estimate for the coordinate cover in [YCL_24](../references.md#references::ref::YCL_24) gives

$$
              \log[A_\alpha:A_\alpha^1]+W+u_\star+\mathfrak r^2
                          =O(\log N+r_d^2)
$$

for the data of [cover](5_coordinates.md#7_vectors/5_coordinates::lem::cover). In the bound of [homogeneous](5_coordinates.md#7_vectors/5_coordinates::prop::homogeneous), $2^{O(\Sigma)}\le(a+2)^{O(1)}$. This proves the claimed cost. $\blacksquare$

---

<a id="7_vectors/6_affine::prop::ordinary"></a>`prop::ordinary` << [def::source](#7_vectors/6_affine::def::source), [7_vectors/5_coordinates::def::leaf](5_coordinates.md#7_vectors/5_coordinates::def::leaf), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (A simple linear module).**
Let $H\in\widehat\Gamma_d$ act genuinely and simply on an $n$-dimensional $\mathbb F_p$-space with $1\le n\le n_0$. Use $L$ from [source](#7_vectors/6_affine::def::source) for this module. Then choosing a canonical vector and its full transporter needs $(Q_d N L)^{O(1)}$ local bit operations and at most $2n-1$ general tables. Each table is on $H$ or a subgroup of $H$, has $(n+2)^{O(1)}$ rows with one record each and length $(Q_dN)^{O(1)}$. The same assertion uses sections of a given ambient group if $H$ is itself such a section.

**Proof.**

Here $n>0$. The action algebra of the simple module acts faithfully by construction. Its radical kills the module and hence vanishes. Only one simple block can act, and the commutant is a finite field $E$. Use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) to identify the additive space with coordinates over $E$. The action algebra becomes the full endomorphism algebra over $E$, so the new module is absolutely simple. Its relative dimension times $[E:\mathbb F_p]$ is $n$.

At each absolutely simple node use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) to fix a chief series of the current group and compute the algebras of [leaf](5_coordinates.md#7_vectors/5_coordinates::def::leaf) by closure on generators. The homogeneous case is [homogeneous](5_coordinates.md#7_vectors/5_coordinates::prop::homogeneous) with [inherit](#7_vectors/6_affine::lem::inherit). Otherwise use the center splitting of [YCL_7](../references.md#references::ref::YCL_7). We give the splitting argument to track both the field degree and the action at a child.

Suppose the current dimension over $E$ is $m$. Restriction to a normal subgroup $N_i$ is semisimple. The translates of one simple $N_i$-submodule are simple submodules whose sum is nonzero and invariant under the full group, hence is the whole space. The faithful action algebra $A_i$ of this restriction has zero radical.

Choose the first center of dimension $z>1$. The primitive central idempotents form one group orbit since an orbit sum would otherwise give a nonzero proper invariant summand. Thus the center is a product of isomorphic field extensions of common degree $e\mid z$.

Extend scalars by degree $e$ to a field $D$. The center now splits as $z$ copies of $D$. Its coordinate projections give a decomposition into $z$ subspaces, permuted transitively since the starting module was absolutely simple. Each has dimension $m/z$ over $D$.

Each summand is absolutely simple for its full name stabilizer. Otherwise, over an algebraic closure, translate a proper nonzero invariant subspace of that summand into all others. Different maps to the same summand differ on the source side by an element of its stabilizer. Hence these translates are well-defined, and their direct sum contradicts absolute simplicity at the parent.

For an input vector, take its components after extension. For each named component, first move the name to a fixed reference summand, transporting the component by the full group matrix. Recursively choose its vector there under the summand stabilizer. Use the same ordered coordinates, group presentation and deterministic choices for every call on that summand. The resulting named targets and reverse cosets give [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records).

Solve one general table under the current group on these $z$ rows. All components together determine the extended vector, and extension is injective on original vectors. Applying a table witness to the original vector therefore gives one definite reachable image. The table and vector transporters agree. In particular separate arbitrary component choices are never assembled into a putative vector.

Every child retains any given source by [inherit](#7_vectors/6_affine::lem::inherit), and its relative dimension times its absolute field degree is at most the preceding product because $e\le z$. Even before selecting a summand the temporary prime dimension is at most $n^2$. The extra common field of [coordinates](5_coordinates.md#7_vectors/5_coordinates::lem::coordinates) is confined to a leaf. Each node uses at most one general table. Use exactly one recursive call per named component of a split, with the same reference for all. A homogeneous leaf needs at most one table, and

$$
                  1+z\bigl(2(m/z)-1\bigr)\le 2m-1
                       \qquad(m\ge z\ge2).
$$

Thus there are at most $2n-1$ nodes. Keep the current subgroup on the initial ordered cover and evaluate generator matrices on the current basis by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). No local lists from leaf calculations are passed to another node. The uniform field and dimension bounds, [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) and the explicit leaf table bound prove all the estimates. $\blacksquare$

---

<a id="7_vectors/6_affine::def::affine_input"></a>`def::affine_input` << [def::source](#7_vectors/6_affine::def::source), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Relative affine task).**
Let $G\in\widehat\Gamma_d$ be given as a permutation quotient. Give matrices and translations of generators for a genuine affine action on $\mathbb F_p^{n_0}$, with $p$ counted at value. Write

$$
 \begin{aligned}
        x^g&=x\rho(g)+f(g),\\
        \rho(gh)&=\rho(g)\rho(h),\qquad
        f(gh)=f(g)\rho(h)+f(h).
 \end{aligned}
$$

Use $L$ from [source](#7_vectors/6_affine::def::source) for the linear part only. The action and the coordinates of its domain and cover are fixed. A full answer to the task is a canonical point $x^*$ and all elements taking $x$ there.

---

<a id="7_vectors/6_affine::lem::linear_kernel"></a>`lem::linear_kernel` << [def::affine_input](#7_vectors/6_affine::def::affine_input), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (A simple quotient and its translations).**
Suppose the current group $H$ acts on a nonzero simple prime-field module $V$ with an affine term $f$. Let $J$ be its linear kernel. Either the affine task has a direct polynomial solution by translations, or the entire action descends to

$$
                        \Lambda=H/J=\rho(H).
$$

In the latter case $\Lambda$ has an explicit permutation quotient presentation and a given faithful irreducible matrix action on the current $V$.

**Proof.**

Compute the linear kernel on the given permutation cover by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). For $j\in J$ and $g\in H$ the cocycle law gives

$$
              f(g^{-1}jg)=f(j)\rho(g),\qquad
              f(jj')=f(j)+f(j')\quad(j'\in J).
$$

The additive image is a subspace over the prime field and is invariant, so is zero or all of $V$. These are the translation alternatives of [YCL_7](../references.md#references::ref::YCL_7). In the full case take zero as the target and find $j\in J$ with $f(j)=-x$. For each generator $g$ of $H$ take $j_g\in J$ with $f(j_g)=-f(g)$. The elements $gj_g$ fix zero and generate modulo $J$. Together with $\ker(f|_J)$ they generate the full stabilizer of zero, since that kernel is exactly its intersection with $J$.

For the additive preimages and kernel impose one prime-field coordinate at a time by the translation action on at most $p$ points. After fixing earlier coordinates, the remaining candidates are a coset, so subtract the representative's image and work on its subgroup. Point stabilizers and orbit witnesses give the full result at each step. This uses polynomial work in the dimensions, the cover degree and $p$ at value.

In the zero-image case the affine action factors through $\Lambda$. Use the preimage of $J$ as denominator on the existing cover. Evaluate matrices and translations on lifts of generators. They are independent of the lift, and the final answer pulls back with all of $J$. The group need not be simple. Its given linear action on $V$ is faithful and irreducible. $\blacksquare$

---

<a id="7_vectors/6_affine::lem::small_class"></a>`lem::small_class` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A small automorphism orbit).**
Every finite nonabelian simple group $T$ has a nonidentity element whose orbit under $\operatorname{Aut}(T)$ has size $\mu(T)^{O(1)}$, where $\mu(T)$ is the least proper subgroup index. For a presented simple section of a group in $\widehat\Gamma_d$ one such element is computable in $(Q_d N)^{O(1)}$ bit operations.

**Proof.**

For $T=A_j$ with $j\ge7$ take a three-cycle. Its orbit has size $2\binom j3$ and $j=\mu(T)$ by [YCL_4](../references.md#references::ref::YCL_4). Otherwise it suffices to find a small inner class, since $|\operatorname{Out}(T)|\le3\log\mu(T)$ by the same chapter's compact action bound. For $|T|\le\mu(T)^{O(1)}$ with the absolute exponent of the model dichotomy in [YCL_5](../references.md#references::ref::YCL_5) take any nonidentity element.

In the other cases use the large classical models in the proof of that dichotomy. There is a group $\widetilde T\le\mathrm{GL}_h(Q)$ with scalar quotient $T$ and $h\log Q=O(\log\mu(T))$. It contains a nonscalar $g$ with $\operatorname{rank}(g-1)\le2$. In the linear case take an elementary addition. On paired spaces use an elementary addition on the first, its inverse transpose on the second and the identity on the remainder. Entries in the fixed field suffice for the unitary case. The embedded special linear group is perfect and hence lies in the derived isometry group in the orthogonal case.

Each conjugate of $g$ is $1+AB$ with $A$ of size $h$ by two and $B$ of size two by $h$. Thus even before taking scalar classes there are at most $Q^{4h}=\mu(T)^{O(1)}$ conjugates.

Use the natural letters or list of [YCL_4](../references.md#references::ref::YCL_4). In the first case lift a three-cycle by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Otherwise scan the multiplication table for a smallest nonidentity conjugacy class and take its first element, breaking ties in the fixed order. This costs polynomial time in $Q_dN$ by the list bound. The existence proof bounds the selected class without requiring the algorithm to find a classical model. $\blacksquare$

---

<a id="7_vectors/6_affine::lem::components"></a>`lem::components` << [def::affine_input](#7_vectors/6_affine::def::affine_input), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (One conjugacy class from the simple factors).**
Let $\Lambda$ be the faithful linear image of [linear_kernel](#7_vectors/6_affine::lem::linear_kernel) in dimension $n\ge1$. If its affine action has no common fixed point, one can construct a nonidentity conjugacy class $\mathcal U$ of $\Lambda$ with

$$
                   |\mathcal U|\le n^2 d^{O(1)},\qquad V^{\langle\mathcal U\rangle}=0
$$

in $(Q_dN)^{O(1)}$ bit operations. The fixed space refers to the linear action.

**Proof.**

Every nontrivial normal subgroup has zero fixed space by irreducibility and faithfulness. An abelian minimal normal subgroup $A$ would be elementary abelian. If its prime is $p$, orbit counting on $V$ gives a number of fixed vectors divisible by $p$, including zero. Otherwise averaging the affine orbit of zero under $A$ gives an affine fixed point of $A$. It is unique since $V^A=0$, so normality makes it fixed by $\Lambda$. Both cases are excluded.

Thus the solvable radical is trivial. The group is nontrivial, so use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) to find a minimal normal subgroup $M=T_1\times\cdots\times T_b$ with isomorphic nonabelian simple factors permuted transitively. The centralizers in $\operatorname{End}_{\mathbb F_p}(V)$ of $T_1\cdots T_i$ decrease strictly from $i=0$ to $i=b$. Indeed $T_i$ commutes with the preceding factors and its faithful image is nonabelian. Some matrix of that image belongs to the preceding centralizer and not to the next one. Thus $b\le n^2$.

Use [small_class](#7_vectors/6_affine::lem::small_class) to choose $t\in T_1$ and traverse $\mathcal U=t^\Lambda$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). Within any one factor this class lies in a transported automorphism orbit of $t$. Since $\mu(T_1)\le d$ by [YCL_4](../references.md#references::ref::YCL_4), its size over all factors is at most $bd^{O(1)}$. The generated group is nontrivial and normal, so its fixed space is zero. $\blacksquare$

---

<a id="7_vectors/6_affine::lem::displacements"></a>`lem::displacements` << [def::affine_input](#7_vectors/6_affine::def::affine_input), [def::source](#7_vectors/6_affine::def::source), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Canonical affine points by linear displacements).**
In the setting of [components](#7_vectors/6_affine::lem::components), a full answer on affine points reduces to at most $|\mathcal U|$ calls to [ordinary](#7_vectors/6_affine::prop::ordinary) on the same linear module and one additional table with $|\mathcal U|$ rows on $\Lambda$. The additional work and table length are $(Q_d N)^{O(1)}$.

**Proof.**

For a point $v$ record $(t,D_v(t))$ with $D_v(t)=v^t-v$ for every $t\in\mathcal U$. Equal displacements make the difference of two points fixed linearly by $\mathcal U$, hence zero. For $t^g=g^{-1}tg$ we have

$$
        D_v(t)\rho(g)=(v^t)^g-v^g
                    =(v^g)^{t^g}-v^g=D_{v^g}(t^g).
$$

The first equality cancels the common translation. This is the displacement identity used for three-cycles in [YCL_7](../references.md#references::ref::YCL_7).

For a single named pair apply [ordinary](#7_vectors/6_affine::prop::ordinary) to the displacement vector under **all** of $\Lambda$. Conjugate $t$ by the same witness. Choose the first name in the orbit under the target vector stabilizer and retain its full stabilizer there. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) this gives a canonical named pair with every transporter. The vector stabilizer is all of $\Lambda$ when the displacement is zero. Fixing $t$ first could destroy simplicity.

Encode the pairs by [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records). The target name may depend on the displacement orbit and is part of the type. Ask for one table on $\Lambda$ with conjugation on the rows. Apply any realizing label to the original point by the affine action. Injectivity and equivariance give a definite point and exactly the returned transporter. Each record needs only a name, a vector and compressed group data. $\blacksquare$

---

<a id="7_vectors/6_affine::thm::affine"></a>`thm::affine` << [def::affine_input](#7_vectors/6_affine::def::affine_input), [def::source](#7_vectors/6_affine::def::source), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product), [4_tables/2_wreath::def::short_request](../4_tables/2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Relative canonical image of an affine point).**
Let $G\in\widehat\Gamma_d$ be an explicit permutation quotient with the affine action on $\mathbb F_p^{n_0}$ of [affine_input](#7_vectors/6_affine::def::affine_input) with the bound parameter $L$ of [source](#7_vectors/6_affine::def::source). There is a deterministic algorithm returning a canonical point and its full transporter in $G$. Apart from the cost of answering double coset selection requests, its bounds are

$$
 \begin{aligned}
        \text{local bit operations}&\le (Q_d N L)^{O(1)},\\
        \text{number of requests}&\le (d+n_0+2)^{O(1)},\\
        \text{bit length of each request}&\le (Q_d N)^{O(1)} .
 \end{aligned}
$$

In particular the local work is $(Q_d N)^{O(1)}$ whenever the linear part has a permutation source on at most $(Q_d N)^{O(1)}$ points. Each request is a canonical [double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double) coset selection of the form

$$
            D(\Lambda\wr W),\qquad
            W\le S_q,\qquad W\in\widehat\Gamma_d,\qquad
                      1\le q\le(d+2)^{O(1)} .
$$

Here $\Lambda$ is the faithful irreducible linear image on the **current simple module quotient**, before any optional lifting to $G$. It is supplied as a permutation quotient with its faithful generator matrices on that quotient over $\mathbb F_p$. Its matrix dimension is at most $n_0$. Alternatively every request can be made in $G\wr W$, with the same bounds.

**Proof.**

Return the unique point and all of $G$ in dimension zero. In positive dimension, let $H$ be the current subgroup and $V$ the current remaining vector space. Choose a maximal proper submodule $U$ for the linear part by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). The quotient $V/U$ has an induced affine action with simple linear part. Solve this first.

If its target is $\bar z$, take a fixed linear section and set $z$ equal to the section value at $\bar z$. Move the entire input by a quotient witness so the new point has the form $z+w$, $w\in U$. With the full target stabilizer $H_{\bar z}$ the action on $w$ is

$$
                w\longmapsto w\rho(g)+z\rho(g)+f(g)-z,
                           \qquad g\in H_{\bar z}.
$$

The offset belongs to $U$ because the quotient target is fixed. The new action depends only on the old fixed data and $\bar z$. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) any two choices of quotient witness give points in the same orbit on $U$, and every final transporter must first reach this quotient target. Continue once on $U$, recomputing the next simple quotient for the new group.

Each nonzero step subtracts its quotient dimension from the remaining prime dimension. Thus if the successive dimensions are $n_j$, then $\sum_j n_j=n_0$. The groups on which we take these quotients form a descending chain of subgroups on the original cover.

On a given simple quotient apply [linear_kernel](#7_vectors/6_affine::lem::linear_kernel). The translation case is local. In the descended case the current $H$ maps onto $\Lambda$ with denominator its linear kernel. On generators of $\Lambda$ solve

$$
                      v\rho(g)+f(g)=v
$$

by fixed linear elimination. When a solution exists use that fixed $v$ as origin. Canonicalize the difference from $v$ by [ordinary](#7_vectors/6_affine::prop::ordinary) and translate back. Otherwise use [components](#7_vectors/6_affine::lem::components) and [displacements](#7_vectors/6_affine::lem::displacements). In both cases pull the complete transporter back to $H$.

Only the linear part is used for the source estimate when one is available. Restriction to a stabilizer, taking a submodule or quotient, and descending to the actual acting image all preserve it by [inherit](#7_vectors/6_affine::lem::inherit). Changing the origin or taking a displacement changes the offset or vector and keeps the same linear module at the corresponding call.

On a simple quotient of dimension $n_j$ there are at most $1+n_j^2d^{O(1)}$ ordinary inputs. Each gives at most $2n_j-1$ tables with $(n_j+2)^{O(1)}$ rows each. There is at most one additional displacement table per step, with at most $n_j^2d^{O(1)}$ rows. Since $\sum_j n_j=n_0$, the total number of tables is $O(n_0^3)d^{O(1)}$.

All tables used inside mixed line calculations were solved locally. Each external row has already been reduced to a single type and coset. Thus both the general table count and the maximum row count are $(d+n_0+2)^{O(1)}$, independently of $Q_d$.

For the current simple quotient each of these tables is on a subgroup of $\Lambda$. Write $B=Y/D_0$ with $Y\le\Lambda$ for its group, allowing also the use of a section when the action and the records descend. We can always take $D_0=1$. All these groups lie in $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure).

Apply [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) once to each general table with ambient group $B$. For $m'$ rows this uses $(d+m'+2)^{O(1)}$ requests for $D(B\wr W)$ with top groups $W$ as stated. By [product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product),

$$
                       (Y/D_0)\wr W=(Y\wr W)/D_0^q .
$$

Use the section case of [transfer](../4_tables/6_general.md#4_tables/6_general::cor::transfer). Apply [pullback](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pullback) and [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) with the full inverse images of both subgroups, taking any lift of the specified member. This gives one request in $\Lambda\wr W$ per indicated request. Lifts differing by the denominator give the same double coset, and the selected member projects to a canonical one.

The same argument can instead use that $\Lambda$ is a section of the starting $G$. Fix the presentation and the choice of ambient base for the reduction throughout each underlying action. The tables recover the full transporters, without requiring a double coset selection request to return witnesses itself.

Finally $p,d,n_0$ and the starting cover degree are counted in $N$. Keep each subgroup and denominator compressed on that cover by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The matrix and affine data of successive simple quotients are obtained by restriction, elimination and evaluation on lifted generators on spaces of prime dimension at most $n_0$.

The ordinary field and length bounds and the local scans in [displacements](#7_vectors/6_affine::lem::displacements) give $(Q_dN)^{O(1)}$ bits per table and $(Q_d N L)^{O(1)}$ local work over all their preparations. The table algorithm multiplies the counts by a polynomial in $d+m'+2$ only.

Its local work and request lengths are polynomial in $Q_d$ and the explicit table data. Wreath lifting takes at most $(d+2)^{O(1)}$ copies of a fixed ordered cover and the indicated permutation domain. By [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) the resulting lengths and total local time obey the claimed bounds. In particular the factors $Q_d^{O(1)}$ in the lengths and local enumeration costs are absent from the request count. $\blacksquare$
