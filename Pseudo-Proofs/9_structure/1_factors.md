---
namespace: 9_structure/1_factors
imports:
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../2_groups/4_strings.md
  - ../8_restriction/1_blocks.md
  - ../8_restriction/2_search.md
---

# A nonabelian layer of the block kernel

The choice of a layer follows the maximum conjugation image argument of [YCL_9](../references.md#references::ref::YCL_9). The same choice bounds the number of letters to be handled at one vertex and excludes a quotient that would prevent the next row calculation.

<a id="9_structure/1_factors::def::layer"></a>`def::layer` << [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks)

**Definition (The selected direct factors).**
Suppose $K\ne1$ in the current search and its solvable radical is trivial. For each minimal nontrivial normal subgroup $D$ of $K$ put

$$
                     C_D=C_K(D),\qquad Q(D)=K/C_D .
$$

Take **all** such $D$ maximizing $|Q(D)|$ and call their set $\mathcal D$. Put $S=\prod_{D\in\mathcal D}D$. These choices are made from the groups alone. A vertex is an element of $\mathcal D$. Write $G_D$ for its stabilizer in $G$ and $g_D:D\to D^g$ for conjugation $a\mapsto g^{-1}ag$.

---

<a id="9_structure/1_factors::lem::vertices"></a>`lem::vertices` << [def::layer](#9_structure/1_factors::def::layer), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search)

**Lemma (The vertex set and the kernel).**
The product defining $S$ is direct and $1\ne S\trianglelefteq G$. Its vertices are centerless products $D=T^r$ of isomorphic nonabelian simple groups whose individual factors are permuted transitively by $K$. The action on the vertices themselves factors through $P_0$. There are at most $\log|K|$ vertices.

**Proof.**

Distinct minimal normal subgroups commute because their commutator lies in their intersection. By the chief factor structure theorem in [YCL_4](../references.md#references::ref::YCL_4) each is a product of isomorphic simple groups, with transitive action on the factors. The radical hypothesis excludes abelian factors. Each such $D$ intersects the product of the others in its center, which is trivial. The product is therefore direct. Conjugation by $G$ permutes the minimal normal subgroups of $K$ and preserves the maximizing property. Each is fixed by $K$, so the permutation action descends as asserted. The number of nontrivial direct factors is bounded by $\log|K|$. $\blacksquare$

---

<a id="9_structure/1_factors::lem::maximum"></a>`lem::maximum` << [def::layer](#9_structure/1_factors::def::layer), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search)

**Lemma (What the maximum excludes).**
For each selected $D$ some original block $\alpha$ satisfies

$$
 F_\alpha\le \ker(K_0\to K\to Q(D)),\qquad
 |D|\le |Q(D)|\le |L_\alpha|^2.
$$

There is no surjection $K/S\to Q(D)$.

**Proof.**

Use the argument of [YCL_9](../references.md#references::ref::YCL_9) on the original block kernels. Identify $Q(D)$ with the conjugation image of $K$ containing the inner group of $D$. Every nontrivial normal subgroup of $Q(D)$ contains this inner group. A nontrivial intersection with it is the whole inner group by minimality. A trivial intersection would centralize the inner group, hence act trivially on the centerless $D$.

For any surjection onto $Q(D)$ and any nonempty finite family of normal subgroups of the source with trivial intersection, one of them must be killed. Otherwise their images all contain the perfect inner group. Successive commutators still have images containing it, yet are contained in the intersection. For a single subgroup the assertion is immediate.

Apply this to the $F_\alpha$ in $K_0$ using [blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks). It gives the indicated kernel inclusion and the factorization through $K_0/F_\alpha\le L_\alpha^2$. The lower bound follows from the inner group. This use of the original kernels does not require their images modulo $R$ to intersect trivially.

For the second assertion take the centralizers $C_E$ for **all** minimal nontrivial normal subgroups of $K$. A nontrivial common intersection would contain a minimal normal subgroup and centralize it, contradicting [vertices](#9_structure/1_factors::lem::vertices). A surjection from $K/S$ would therefore induce a surjection from $K$ factoring through some $Q(E)$. By maximality $|Q(E)|=|Q(D)|$, so $E$ is selected and the induced map from $Q(E)$ is an isomorphism. But $E$ has nontrivial image in $Q(E)$ and trivial image in $K/S$. $\blacksquare$

---

<a id="9_structure/1_factors::lem::factor_action"></a>`lem::factor_action` << [def::layer](#9_structure/1_factors::def::layer), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A small faithful action at a vertex).**
Let $B_D$ be the image of $G_D$ on $D$ by conjugation. There is an explicit embedding

$$
        G_D/C_D\ \hookrightarrow\ P_0\times B_D,\qquad
        \deg B_D\le 3rd\log d,\qquad r\le2\log|L_\alpha|
$$

for some $\alpha$. Each group belongs to $\widehat\Gamma_d$. The vertex and factor actions and identifications of isomorphic simple groups can be computed with polynomial work in $Q_dN$.

**Proof.**

The joint kernel of the block and conjugation actions of $G_D$ is $K\cap C_G(D)=C_D$. The bound $2^r\le |D|\le |L_\alpha|^2$ is [maximum](#9_structure/1_factors::lem::maximum). By [compact_product](../2_groups/4_strings.md#2_groups/4_strings::cor::compact_product) use the disjoint union of $r$ letter sets, each of size at most $3d\log d$, with a common identification for each simple type. Denote this union by $\mathcal Y_D$. Faithfulness gives the asserted degree bound on $B_D$. By [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) the actual images belong to the class.

Use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) to find the minimal normal subgroups, their simple factors and centralizers. Compare conjugates by mutual membership and compute their orders by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). This gives the actions and the desired maximum. All vertex orbits have size at most $\log|K|$. The estimate uses one original block only to bound $r$ and imposes no requirement that $G_D$ preserve it. $\blacksquare$
