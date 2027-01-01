---
namespace: 9_structure/3_links
imports:
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../2_groups/4_strings.md
  - ../8_restriction/2_search.md
  - 1_factors.md
  - 2_individual.md
---

# The graph of a row stabilizer

When the individual tests agree, a row can still correlate distinct vertices. Its correlations are graphs of isomorphisms, with the row name retained on every edge.

<a id="9_structure/3_links::def::links"></a>`def::links` << [9_structure/2_individual::def::individual](2_individual.md#9_structure/2_individual::def::individual), [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search)

**Definition (Stabilizers in the fixed case).**
Assume both $X/S$ and the entire named table $Y$ are fixed. For row $i$ let $K_i$ be the stabilizer of its record in $K$, and $J_i=K_i\cap S$. Because $K$ fixes all row and vertex names, the two fixedness statements give

$$
                 K_iS=K,\qquad K_i C_D=K
                       \quad(D\in\mathcal D).
$$

Indeed the record after any $k\in K$ must be a translate of itself by an element of $S$ in the first case and of $C_D$ in the second. In either case multiply by the inverse of that element on the right.

---

<a id="9_structure/3_links::lem::diagonals"></a>`lem::diagonals` << [def::links](#9_structure/3_links::def::links)

**Lemma (Pairwise links describe a row).**
For each $i$, the subgroup $J_i$ projects onto every $D\in\mathcal D$. Its projection on $D\times E$ for distinct vertices is the full product or the graph of an isomorphism $D\to E$. The graph projections together describe $J_i$ exactly. In particular $N_S(J_i)=J_i$.

**Proof.**

1. **Surjection to a vertex.** The map $K_i\to Q(D)$ is onto. Its normal subgroup $J_i$ has image inside the inner group of $D$. If trivial, the map factors through $K_i/J_i\simeq K/S$, contradicting [maximum](1_factors.md#9_structure/1_factors::lem::maximum). Its image therefore equals the inner group by the minimality used there. Since the factors other than $D$ centralize $D$, this gives surjectivity of the projection $J_i\to D$.

2. **Simple factors.** Split the vertices into simple factors. A subgroup projecting onto every nonabelian simple factor in a direct product is a direct product of full diagonal subgroups on disjoint classes of these factors. To see this, drop the last factor and apply induction. The kernel in the last factor is normal there, so it is full or trivial. In the full case the last factor splits off. In the trivial case the subgroup is the graph of a surjection from the previous product of diagonals to the last factor.

   The commuting normal images of the previous simple diagonal factors cannot include two nontrivial images, since a nontrivial normal image is the whole nonabelian simple group. Exactly one factor maps isomorphically onto the last factor. Adjoin the latter to its class. This proves the description, including the one-factor base.

3. **Whole vertices.** No diagonal class can contain two factors of the same vertex by the first step. Between two vertices these classes therefore define a partial matching of their factors. The intrinsic relation of being linked is preserved by $K_i$, which normalizes $J_i$. It acts transitively on the simple factors at each vertex because it maps onto $Q(D)$ there. Hence a nonempty matching covers both ends. Its component isomorphisms combine to a group isomorphism of the vertices. All the pairwise link conditions describe precisely the diagonal classes of the second step.

4. **Self-normalization.** If $(a,b)$ normalizes the graph of $\theta:D\to E$, the element $\theta(a)b^{-1}$ centralizes $E$. It is the identity by [vertices](1_factors.md#9_structure/1_factors::lem::vertices). Thus the graph is self-normalizing. Every element normalizing $J_i$ must normalize each projected graph and hence satisfies all the defining conditions of $J_i$. With no conditions the subgroup is $S$. $\blacksquare$

---

<a id="9_structure/3_links::def::edge"></a>`def::edge` << [def::links](#9_structure/3_links::def::links)

**Definition (Row-labeled arrows).**
Use the vertex set $\mathcal D$. When the projection of $J_i$ on $D\times E$ is a graph, introduce the directed edge $e=(i,D,E)$ and give it the isomorphism $\theta^X_e:D\to E$ whose graph this is. Include its reverse with inverse label and retain parallel edges carrying different row names. The skeleton consists of the vertices and this directed incidence data without the isomorphisms. For $g\in G$ put $e^g=(i^g,D^g,E^g)$.

---

<a id="9_structure/3_links::lem::link_test"></a>`lem::link_test` << [def::edge](#9_structure/3_links::def::edge), [def::links](#9_structure/3_links::def::links), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search)

**Lemma (What a match of labels means).**
The skeleton is common to every table $X'$ in $X^G$ and invariant under $G$. For every $g\in G$,

$$
         X^g=X'
      \quad\Longleftrightarrow\quad
         \theta^X_e g_E=g_D\theta^{X'}_{e^g}
                 \quad\text{for each }e=(i,D,E).
$$

The test includes the case of an empty edge set.

**Proof.**

All rows of $X'$ lie individually in the same $S$-orbits as the corresponding rows of $X$, by fixedness of $X/S$. Their stabilizers in $S$ are therefore conjugate by elements of $S$ independently at the rows. Such conjugations preserve the vertices and the distinction between full and graph projections. This gives a common skeleton. Conjugation of the stabilizers by $g$ takes those of $X$ to those of $X^g$, so it permutes the skeleton and gives exactly the displayed equations when $X^g=X'$.

Conversely the equations imply $(J_i^X)^g=J_{i^g}^{X'}$ by [diagonals](#9_structure/3_links::lem::diagonals). There exists a row correction $s^{(i)}\in S$ satisfying $X_i^{s^{(i)}g}=X'_{i^g}$ by the same independent-orbit property. This gives

$$
            (J_i^X)^{s^{(i)}g}=J_{i^g}^{X'}=(J_i^X)^g.
$$

Cancel $g$ on the right. By [diagonals](#9_structure/3_links::lem::diagonals) the correction belongs to $J_i^X$ and already fixes the row. This holds at every row. $\blacksquare$

---

<a id="9_structure/3_links::lem::compute_links"></a>`lem::compute_links` << [def::edge](#9_structure/3_links::def::edge), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Explicit construction of all edge labels).**
The skeleton, its action and the bijections on the letter sets representing the labels can be constructed in time polynomial in $Q_d N$, without listing the elements of the vertices.

**Proof.**

For a row $U a$ compute $J_i=S\cap a^{-1}Ua$ by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport). Use the direct product projections on $S$ specified on each factor and evaluate them by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Compare the order of the image on $D\times E$ with the order of the full product. For a proper image, lift generators of $D$ to that projected graph. The second coordinates give their prescribed images under the unique isomorphism by [diagonals](#9_structure/3_links::lem::diagonals).

Compute the permutation of simple factors by comparing transported generators and realize the maps on the letter sets of [factor_action](1_factors.md#9_structure/1_factors::lem::factor_action) using [compact_product](../2_groups/4_strings.md#2_groups/4_strings::cor::compact_product). These letter bijections preserve composition and detect equality of isomorphisms. There are at most $|I|\,|\mathcal D|^2$ edges. Their skeleton action is the supplied row action together with the vertex action. It factors through $P_0$. $\blacksquare$
