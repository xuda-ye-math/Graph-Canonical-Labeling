---
namespace: 6_positions/3_kernels
imports:
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
  - 1_problem.md
  - 2_layers.md
---

# A kernel with a central quotient

Even a normal $p$-group may move lines in characteristic $p$. Upper unitriangular matrices in dimension two move the lines spanned by $(1,b)$ by translating $b$. A passage to the quotient must account for such motion before it discards any labels.

<a id="6_positions/3_kernels::def::central"></a>`def::central` << [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Definition (A quotient with a bounded central part).**
Use a cyclic problem with the labels of [labels](1_problem.md#6_positions/1_problem::def::labels). Suppose we have an epimorphism of permutation presentations<sup>[section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)</sup> and a normal subgroup with

$$
  \pi:H\twoheadrightarrow H',\quad N_1=\ker\pi,\quad
  D\trianglelefteq H,\quad D\le N_1,\quad
  D\text{ a }p\text{-group},\quad
  N_1/D\le Z(H/D),\quad |N_1/D|\le M .
$$

The maps are given on generators. The bound $M\ge1$ concerns only the central part. No descent of the original action through $\pi$ is required.

---

<a id="6_positions/3_kernels::lem::commutators"></a>`lem::commutators` << [def::central](#6_positions/3_kernels::def::central), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge)

**Lemma (The scalar commutator pairing).**
In an irreducible ordinary request for a current subgroup $L\le H$, the group $D\cap L$ acts projectively trivially. One can find $L_0\trianglelefteq L$ of index at most $M$ in which the lifts of $N_1\cap L_0$ commute with all lifts of $L_0$. The work is polynomial in the explicit data and $M$.

**Proof.**

Let $K$ be the field of the request. In the group of labels paired with all their matrix lifts, the preimage of $D\cap L$ is an extension of a $p$-group by the central scalars $K^\times$ of order prime to $p$. A Sylow $p$-subgroup maps isomorphically to $D\cap L$ and together with the scalars generates its preimage. Thus it is unique and normal in the whole lift group. Orbit counting modulo $p$ gives a nonzero fixed vector. Its fixed space is invariant under all lifts, hence is the whole irreducible space. This proves the projective assertion.

Put $A=(N_1\cap L)/(D\cap L)$. For each $g\in L$, commuting a lift of $g$ with a lift of a representative of $a\in A$ gives a scalar. Indeed the group commutator belongs to $D\cap L$. The scalar is independent of both lifts and the representative of $a$. Centrality of these matrix commutators makes the pairing multiplicative in each variable. We get a homomorphism

$$
                L\longrightarrow\operatorname{Hom}(A,K^\times).
$$

There are at most $|A|$ characters. To see this, translate a shortest nonzero linear dependence of distinct characters by an element separating two characters, and subtract a multiple of the dependence to eliminate one of them. The resulting shorter nonzero dependence is impossible. The characters are thus linearly independent among functions on $A$.

As in the scalar pairing of [YCL_19](../references.md#references::ref::YCL_19), take the kernel as $L_0$. It is normal in $L$. Its index is at most $|A|\le M$. Compute $N_1\cap L=\ker(\pi|_L)$ by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and evaluate the commutators on its generators. Their classes generate $A$ and the pairing kills $D\cap L$, so these tuples distinguish all characters in the image. The subgroup $D$ need not be supplied. Traverse just their image, retaining word lifts. This also supplies the kernel via Schreier generators. The proof uses all scalar lifts for the fixed-space argument, but the computation never lists $K^\times$. $\blacksquare$

---

<a id="6_positions/3_kernels::lem::splitting"></a>`lem::splitting` << [def::central](#6_positions/3_kernels::def::central), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge)

**Lemma (One extension for all eigenvalues).**
In the irreducible ordinary request of [commutators](#6_positions/3_kernels::lem::commutators) there is one extension of $K$ of degree at most $|(N_1\cap L_0)/(D\cap L_0)|\le M$ splitting the eigenvalues of every lift of $N_1\cap L_0$. It is constructible in time polynomial in the data and $M$.

**Proof.**

On the original irreducible space $V'$ let $R$ be the $K$-span of the lifts of $N_1\cap L_0$. The projective product law and [commutators](#6_positions/3_kernels::lem::commutators) make $R$ a commutative unital algebra. The lifts in a coset of $D\cap L_0$ differ by scalars. Thus

$$
               \dim_K R\le |(N_1\cap L_0)/(D\cap L_0)|\le M .
$$

Since $N_1\cap L_0$ is normal in $L$, conjugation by the lifts of all of $L$ preserves $R$. In particular $V'\operatorname{rad}(R)$ is invariant. It cannot be all of $V'$ by nilpotence, so it is zero by irreducibility under $L$. Faithfulness of the matrix algebra on $V'$ gives $\operatorname{rad}(R)=0$.

Thus $R$ is a product of finite fields. Its primitive idempotents form one orbit under $L$. Otherwise the sum of their images over one orbit would be a nonzero proper invariant subspace of $V'$. All factors are therefore isomorphic over $K$. Take one as the extension $E$. Its degree is at most $\dim_K R$, and every element of $R$ satisfies $t^{|E|}=t$. Hence all eigenvalues belong to $E$.

Generate $R$ from the lifts of subgroup generators and compute one field factor by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Irreducibility is needed for $L$, even if the module becomes reducible on $L_0$. This yields the linear extension-degree bound in place of the quadratic splitting estimate of [YCL_19](../references.md#references::ref::YCL_19). $\blacksquare$

---

<a id="6_positions/3_kernels::prop::descent"></a>`prop::descent` << [def::central](#6_positions/3_kernels::def::central), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Proposition (Dimension cost of the quotient).**
For a cyclic problem of prime dimension $m$ one can ask for cyclic images on subgroups of $H'$ with prime dimensions $m_\nu$ satisfying

$$
                           \sum_\nu m_\nu\le M^2m .
$$

One recovers the canonical image, generator, correcting unit and full transporter on $H$. Apart from the calls the work is polynomial in the explicit data and $M$. If a second epimorphism onto $H'$ is supplied, each requested subgroup may be replaced by its full preimage there with the action pulled back, with no further increase in the dimension sum. These output problems use the supplied permutation presentations. An application of the named-position bound to them requires its own named data.

**Proof.**

First apply [dimension](2_layers.md#6_positions/2_layers::prop::dimension). At each irreducible ordinary request under $L$, use [commutators](#6_positions/3_kernels::lem::commutators) and cover $L$ by the left cosets $aL_0$. First move the input by $a$, then use the same $L_0$ in every branch. Extend scalars by [splitting](#6_positions/3_kernels::lem::splitting). Extension is injective on subspaces by ranks and preserves their rank over the new field. A branch answer can be brought back to the original space by applying any returned label there. All such labels give the same subspace by injectivity, and one compares branches in the original coordinates.

Apply the splitting procedure of [ordinary](2_layers.md#6_positions/2_layers::lem::ordinary) to the extended subspace. There are two ways that a request can arise.

1. **Subspaces and quotients over the extension.**
   On a branch using only these operations, the surviving kernel lifts still commute with the current lifts. The characteristic polynomial of each inherited lift on an invariant subquotient divides the preceding polynomial. Rescaling over the extension preserves splitting and commutation. On reaching an irreducible space each kernel lift has a nonzero invariant eigenspace and is therefore scalar.

   The projective action descends through $\pi$ on this current subgroup. Use [stack](1_problem.md#6_positions/1_problem::lem::stack) to turn the ordinary subspace into a cyclic request on its image. Compute the descended lifts by lifting generators. The returned labels must be pulled back to the current subgroup with its full projection kernel.

2. **Affine points.**
   The affine part can return to prime coordinates, where the preceding field argument need no longer apply. The translation and nonprincipal cases of [affine](2_layers.md#6_positions/2_layers::lem::affine) are solved on the original labels. In its remaining case consider the simple genuine linear module at the stage just before a nonzero vector's line would be requested. Write $L_1\le L_0$ for its current group.

   The normal $p$-subgroup $D\cap L_1$ acts trivially by the fixed-vector argument. Hence $N_1\cap L_1$ acts by endomorphisms commuting with the whole group, by centrality modulo $D$. The endomorphism ring of the simple module is a finite field, obtainable by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Use this field for scalars on the vector. The underlying additive set is unchanged and the new dimension times the absolute field degree is the old prime dimension.

   The kernel acts by nonzero scalars over this field, so the action on the set of lines factors through $\pi(L_1)$. Request the cyclic image of the current line there with scalar algebra. Pull all labels back to $L_1$, use the original genuine action in these coordinates and impose the scalar by [scalar](../3_algebra/3_solvable.md#3_algebra/3_solvable::lem::scalar). This gives the full vector answer. Only the vector calculation changes to the endomorphism field in this way. Arbitrary ordinary subspaces in the first case were extended by scalar extension.

   For example, let $C_2$ act on a one-dimensional space over $\mathbf F_3$ by the generator $-1$, and let $\pi$ have trivial image. Every label transports the line to itself, whereas only the identity fixes the vector $1$. A vector transporter cannot be read off from the quotient line calculation alone.

Restore the preceding affine origins, section coordinates and fixed prefixes by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). Merge the tied left cosets by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). Return to the original algebra by [coordinates](1_problem.md#6_positions/1_problem::lem::coordinates). A second cover is used only on the actual image groups just obtained, by [projections](1_problem.md#6_positions/1_problem::lem::projections). In particular one projects its answers before making the pullbacks and scalar corrections in this proof.

The first reduction has sum of charges at most $m$. Each charge is copied at most $M$ times and scaled by at most $M$ in a copy. The second reduction has sum of charges at most that of its copy, with the vector calculation costing at most its old prime dimension. Stacking charges exactly the rank already counted. The asserted bound follows by addition, even when the next group is determined by a preceding canonical answer. There are at most $M^2m$ positive-dimensional calls. All direct operations, including the field extensions, subgroup calculations and writing the compressed problems, are polynomial in the data and $M$. $\blacksquare$
