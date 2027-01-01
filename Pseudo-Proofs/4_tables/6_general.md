---
namespace: 4_tables/6_general
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - 1_records.md
  - 2_wreath.md
  - 4_simple.md
  - 5_factors.md
---

# Arbitrary row actions

We combine the bounded-degree wreath calculation with the chief series and the two simple group constructions. Throughout this file $H\in\widehat\Gamma_d$ is given by an explicit permutation quotient. The action of $G\le H$ on the $m$ rows may have an arbitrary kernel.

<a id="4_tables/6_general::lem::forest"></a>`lem::forest` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (A fixed forest with primitive child actions).**
For $m>0$ there is a $G$-invariant rooted forest on the row set as leaves, with fewer than $2m$ nodes. Its roots are the $G$-orbits. At every internal node, its setwise stabilizer has a primitive permutation image on the children. The forest, all induced actions, stabilizers and preliminary maps to reference nodes can be computed in polynomial time from the fixed row action.

**Proof.**

Work first on a transitive orbit. For more than one row choose a maximal proper invariant equivalence relation, with the universal relation excluded and equality allowed. To compute one, start at equality. For a pair in distinct current classes, adjoin that pair and repeatedly close under the generators, their inverses and equivalence. If the resulting partition still has at least two classes, keep it and repeat. Use the fixed row order for searches.

Every strict enlargement joins at least two classes. The closure and all the pair tests are polynomial in the given row action. At termination any proper invariant coarsening that joined two classes would have allowed a further pair, a contradiction. Thus the action on the classes is transitive and primitive.

Take the classes as children. The stabilizer of each child acts transitively on it, because an element sending one of its points to another must preserve its class. Recursively construct the forest inside a reference child under that stabilizer and transport it to the others. The recursively constructed forest is invariant under the reference child stabilizer, so changing a preliminary transporter has no effect. This makes the family of transported forests invariant under the parent group. A singleton is a leaf.

Each internal node has at least two children. Counting edges on the separate orbits gives fewer than $2m$ nodes in total. On this explicit list use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to compute the point stabilizers of the nodes, with their original lifts. A node denotes a particular subset of rows in an invariant family already constructed, so the search need never enumerate arbitrary subsets. $\blacksquare$

---

<a id="4_tables/6_general::lem::specified"></a>`lem::specified` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/2_quotients::def::compatible](../2_groups/2_quotients.md#2_groups/2_quotients::def::compatible), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Recovery for a fixed target).**
Given two tables on the specified row action, one can find their entire transporter, possibly empty, in $(Q_d N)^{O(1)}$ time with no canonicalization requests. This includes rows of ordered tuples.

**Proof.**

For records $(\tau_i,U_{\tau_i}a_i)$ and $(\sigma_j,U_{\sigma_j}b_j)$, put an empty constraint if their types differ. For equal types put

$$
             E_{ij}=\{g\in G:i^g=j\}\cap a_i^{-1}U_{\tau_i}b_j .
$$

The first set is empty or a point transporter. The second is the coset $(a_i^{-1}U_{\tau_i}a_i)a_i^{-1}b_j$ in $H$. Intersect in $H$ by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport). For tuples first require equal lengths and matching types. Start with the row transporter and intersect it with one content coset per coordinate. Two empty tuples retain the row transporter alone. The nonempty answers are cosets in $G$.

If $g\in E_{ij}$, $h\in E_{i'j}$ and $k\in E_{i'j'}$, then $gh^{-1}k$ sends $i$ to $j'$ and carries the entire record or tuple there. Hence the constraints in $G$ are compatible. Apply [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) in $G$, which belongs to $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). The resulting set solves precisely the prescribed matching. This test assumes a specified target. It supplies no choice of a representative from the orbit. $\blacksquare$

---

<a id="4_tables/6_general::lem::bits"></a>`lem::bits` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [4_tables/5_factors::def::series](5_factors.md#4_tables/5_factors::def::series), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Data retained during the reduction).**
For $m>0$, when the primitive child actions of [forest](#4_tables/6_general::lem::forest) are solved by [visits](5_factors.md#4_tables/5_factors::prop::visits), the local work per visit and the maximum size of an allowed request are polynomial in $Q_d N$ for the **original** explicit input size $N$. The same bound covers local work on the outer forest.

**Proof.**

Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) on the original cover. In particular, normalize subgroup encodings before choosing a group model, a series, representatives or a new explicit action. Given a compressed generator, evaluate its action by a straight-line program on the current data and store its actual permutation. The fixed choices for an action consequently depend only on the represented mathematical data and their fixed coordinates. A certificate realizing a move may be arbitrary. At return it is applied to the data saved by the caller.

Write $m_0=m+2$. At any visit there are at most $m_0^4$ rows and at most $m_0^2$ levels of the series, by [visits](5_factors.md#4_tables/5_factors::prop::visits) and the bound $\log(b!)$ on its length for a primitive degree $b\le m$. Each level has at most $m_0^4$ parents. For a nonabelian merge, [product](5_factors.md#4_tables/5_factors::lem::product) constructs at most $m_0^8$ nodes on subsets of factors and their orbits. Only these named nodes, with their stabilizers on the indicated list, are needed.

Work on the models of [models](4_simple.md#4_tables/4_simple::lem::models) is polynomial in $Q_d N$. The coset tree of [chain](4_simple.md#4_tables/4_simple::lem::chain) has polynomially many nodes in $m_0$, and the alternating computation of [alternating](4_simple.md#4_tables/4_simple::lem::alternating) has polynomially many labels and fragments in $m_0$, with at most $d$ letter positions at its full-domain terminals. The subset traversals have the respective index bounds proved there. A short wreath product cover has $q$ copies of the original cover with $q$ position markers. Such a product is used only at the operation of [short_table](2_wreath.md#4_tables/2_wreath::lem::short_table). Only a target or transporter in the original coordinates is carried back.

Apply [dictionaries](1_records.md#4_tables/1_records::lem::dictionaries) at every entrance. In a forest, a level of the fixed series, a factor subset calculation or a coset tree, a node type needs just the reference name, the canonical restriction in that procedure's entrance records, and a stabilizer. The restriction is obtained by moving the saved array by a witness, so the type does not contain a nested history of the child encodings. For an auxiliary conjugation action the new pairs consist of one child record and one marker. For a sparse subdivision the pairs consist of one label and one record. Compress the pairs under their common group before the next call.

Indices are local to a dictionary. Before merging a layer, comparing a family of canonical targets, or taking the union for a complete fragment target, restore every answer to the common coordinates at that comparison. The inverse dictionaries can remain with the callers. All new arrays thus use a bounded number of cosets and indices per position on the indicated domains. The original entries and dictionaries remain directly addressable.

Thus every intermediate description has length bounded by a fixed polynomial in $Q_d N$ along the entire path. Each visit excluding its recursive visits has a polynomial number of the elementary operations above, including local calls of [one](2_wreath.md#4_tables/2_wreath::lem::one) and [short_table](2_wreath.md#4_tables/2_wreath::lem::short_table) apart from the counted requests. Their input sizes satisfy the same estimates. Fixed polynomial substitutions as in [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) give the asserted bit bounds. $\blacksquare$

---

<a id="4_tables/6_general::thm::tables"></a>`thm::tables` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Tables with arbitrary row actions).**
Let $d\ge5$, let $H\in\widehat\Gamma_d$ be given by an explicit permutation quotient, and let $G\le H$ have any specified action on $m$ rows. For one record per row there is a deterministic reduction giving a canonical table $Z$ in $X^G$, a witness and the entire transporter $T_G(X,Z)$. It uses at most $(d+m+2)^{O(1)}$ requests

$$
                D(H\wr W),\qquad W\le S_q,\quad W\in\widehat\Gamma_d,
                         \qquad 1\le q\le(d+2)^{O(1)} .
$$

Each request requires only the chosen member of the double coset. The local work and the length of every request are at most $(Q_d N)^{O(1)}$. All exponents are absolute. The bound on the **number** of requests uses only $d$ and the initial row count.

**Proof.**

For $m=0$ return the empty table, identity and $G$. Otherwise form [forest](#4_tables/6_general::lem::forest). Apply [layers](1_records.md#4_tables/1_records::lem::layers) under the full group $G$. A reference leaf uses [one](2_wreath.md#4_tables/2_wreath::lem::one). At an internal reference let $J$ be its stabilizer and use the given child action, with primitive image of degree $b$. Apply [visits](5_factors.md#4_tables/5_factors::prop::visits) to this table of $b$ child records starting at the kernel of that image. The action on records remains in $J\le H$. Store the resulting named node under $G$.

At the end use [ordered](1_records.md#4_tables/1_records::lem::ordered) and [one](2_wreath.md#4_tables/2_wreath::lem::one) on the root records. This gives the required canonical image and full transporter by the forest lemma on combining blocks. Equivalently the last transporter can be checked by [specified](#4_tables/6_general::lem::specified) once this actual image is chosen.

For the count put $m_0=m+2$ and let $\gamma_0$ be the absolute exponent in [normal_simple](4_simple.md#4_tables/4_simple::prop::normal_simple). There are fewer than $2m$ nodes in the outer forest. Per primitive calculation there are at most $m_0^{18}$ visits. Each visit processes at most $m_0^6$ parents, by the row and level bounds in [bits](#4_tables/6_general::lem::bits). If the parent has $s$ children at a nonabelian link, then $s\le m_0^4$, and [product](5_factors.md#4_tables/5_factors::lem::product) costs at most

$$
                       O\bigl((d+2)^2 m_0^{4(\gamma_0+4)}\bigr)
$$

requests. At an abelian link, apart from visits already counted, [abelian](5_factors.md#4_tables/5_factors::lem::abelian) uses $O(m_0^8)$ requests for markers and content pairs. The larger displayed bound covers these and the one-child cases. The additional leaves and roots at a visit cost at most $2m_0^4$ requests. Thus an upper bound for the total, including the outer leaves and roots, is

$$
           O\bigl((d+2)^2 m_0^{\,1+18+6+4(\gamma_0+4)}\bigr)
            =O\bigl((d+2)^2 m_0^{\,4\gamma_0+41}\bigr).
$$

All requests are in the original base group $H$ with the top degrees from [normal_simple](4_simple.md#4_tables/4_simple::prop::normal_simple), or with $q=1$. The computation of simple group models and their lists enters only the local work. By [bits](#4_tables/6_general::lem::bits), summing local work over the indicated visits still costs $(Q_d N)^{O(1)}$ since $d,m\le N$. This proves the separate bounds on the count, lengths and work. $\blacksquare$

---

<a id="4_tables/6_general::cor::transfer"></a>`cor::transfer` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Corollary (Ordered tuples, sections and component data).**
For at most $s$ ordered records per row the same reduction uses at most $ms$ additional requests in $H$. If the ambient group in [tables](#4_tables/6_general::thm::tables) is a section of a given $K\in\widehat\Gamma_d$, the requests can use base group $K$ instead, with the given fixed presentation and maps included in the size. An equivariant injection into a table of named component records suffices to recover a canonical image and full transporter for the original object.

**Proof.**

Under the whole acting group compress the tuple at each row by [ordered](1_records.md#4_tables/1_records::lem::ordered) and [encode](1_records.md#4_tables/1_records::lem::encode), using [one](2_wreath.md#4_tables/2_wreath::lem::one) at most $s$ times. The tuple is considered without its row name here, and its record still moves correctly when the row changes. Apply [tables](#4_tables/6_general::thm::tables) to the resulting single records. For a section apply [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) to each request, keeping the same top group. Both subgroup preimages include the full product of the denominators.

For the last assertion, assume the records can be computed with fixed reference objects and full maps as in [encode](1_records.md#4_tables/1_records::lem::encode). Apply any table witness to the original input. Equivariance puts its image over the canonical table, and injectivity makes this image unique and the transporter exact. If the table only distinguishes a quotient, this gives the assertion for that quotient. Any remaining choice within a fiber requires its own calculation under the retained stabilizer. $\blacksquare$
