---
namespace: 4_tables/5_factors
imports:
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - 1_records.md
  - 2_wreath.md
  - 4_simple.md
---

# Merging along a fixed chief series

For a primitive row action we keep one chief series, including when the auxiliary rows change. This follows the organization of the fixed-series matching argument in [YCL_6](../references.md#references::ref::YCL_6). Here the intermediate objects must also specify a target for one input. We first give the merge on a nonabelian factor.

<a id="4_tables/5_factors::lem::product"></a>`lem::product` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Merging a direct product of simple groups).**
Let $J'\le H$ act on $t\ge2$ rows, where $H\in\widehat\Gamma_d$ is the ambient permutation quotient. In the actual row image suppose we are given a transitive normal subgroup

$$
                     P=T_1\times\cdots\times T_k
$$

with factors isomorphic to one nonabelian simple group. For a table of records on the rows the canonical image and full transporter can be computed with local polynomial work and at most

$$
                    O\bigl((d+2)^2 t^{\gamma_0+4}\bigr)
$$

allowed requests, with $\gamma_0$ as in [normal_simple](4_simple.md#4_tables/4_simple::prop::normal_simple). The acting group on the contents is $J'$.

**Proof.**

**A family of nodes.** The action of $P$ is faithful since it is a subgroup of the image, and it is transitive by assumption. The transitive direct product bound of [YCL_4](../references.md#references::ref::YCL_4) gives $2^k\le t$. It needs no transitivity on the factor indices. Conjugation by the row image permutes the $T_i$, since these are the minimal normal subgroups of $P$. For a subset $I$ of the factor indices let $P_I=\prod_{i\in I}T_i$. Use one node $(I,O)$ for each orbit $O$ of $P_I$ on the rows, including singleton orbits for $I=\varnothing$.

The number of nodes is at most $2^k t\le t^2$. The action of $J'$ sends $I$ by conjugation on the factors and $O$ by the row action. This is explicit. Identify conjugates by membership of generators in the listed factors and form orbits by traversal. In particular a node stabilizer is a point stabilizer on this explicit list.

**The data at a node.** The object is the node name together with the original table restricted to $O$. Process nodes in order of increasing $|I|$. In a node orbit use a fixed reference and [encode](1_records.md#4_tables/1_records::lem::encode) under $J'$. For $I=\varnothing$ the reference stabilizer has a single row to handle, so [one](2_wreath.md#4_tables/2_wreath::lem::one) suffices. At every later move of a processed node its record can simply be right multiplied. The types at one level use the original restrictions in the common entrance dictionary, together with their reference names and stabilizers.

**Fixing one factor name.** At a nonempty reference $(I,O)$ let $G_0=J'_{(I,O)}$. Fix one target $i_0\in I$. For each index $i$ in its $G_0$-orbit choose $r_i\in G_0$ sending $i$ to $i_0$. The sets

$$
                     r_i G_1,\qquad G_1=(G_0)_{i_0}
$$

are exactly the left cosets of $G_1$ in $G_0$, since the source is $i_0^{g^{-1}}$ for $g\in G_0$. First move all data by $r_i$. In this branch use only the partition of $O$ into orbits of $P_{I\setminus\{i_0\}}$. The group $G_1$ preserves this partition. Every piece is represented by a node already processed, with its named record transported by the preliminary moves. These pieces cover $O$ disjointly. Hence the table of their records is equivariant under $G_1$ and determines the full restriction to $O$. The action used to move their records still takes place in $J'$.

**The remaining row action.** If there is just one piece, apply [one](2_wreath.md#4_tables/2_wreath::lem::one) under $G_1$. This case can occur for a transitive product even when $I$ has several indices. Otherwise write $\ell>1$ for the number of pieces. Every lift of an element of $P_I$ to $J'$ fixes the factor names by inner conjugation on $P$, and preserves $O$. It therefore belongs to $G_1$. Its induced group on the pieces is transitive, and the factors other than $T_{i_0}$ in $P_I$ act trivially there.

The image of $T_{i_0}$ on the pieces is consequently nontrivial and faithful by simplicity. It is normal in the row image of $G_1$ since this group fixes the chosen index. Use [normal_simple](4_simple.md#4_tables/4_simple::prop::normal_simple) on the $\ell$ records. In either case this produces a canonical restriction to $O$ under $G_1$ by applying a witness to the original data, and its full transporter in $G_1$.

The same $G_1$-procedure is used after every alignment. The least restriction and all tied branches give the full answer in $G_0$ by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). Restore the preliminary map to the reference and encode the result under $J'$. At the top node the index set is full and the orbit is the whole row set, so this is a full answer in $J'$.

**Cost.** Each node has at most $k\le t$ alignments, and in each alignment with $\ell>1$ there are at most $3\ell\log d$ further cosets in [normal_simple](4_simple.md#4_tables/4_simple::prop::normal_simple). Each of these takes $O((d+2)\ell^{\gamma_0})$ requests. Multiply by the bound $t^2$ on nodes and use $\ell\le t$. The indicated bound also covers the one-record cases. The levels are added because each node is computed once. Even when its content is used by many parents, only the record is moved. The original restrictions kept for the node types have at most $t$ entries by [dictionaries](1_records.md#4_tables/1_records::lem::dictionaries). Thus all group data, tables and local work are of local polynomial size. $\blacksquare$

---

<a id="4_tables/5_factors::def::series"></a>`def::series` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Definition (Fixed series and a visit).**
Fix $J\le H$ with a given primitive permutation image of degree $b\ge2$. Choose a chief series of that image and lift it to

$$
                  J=R_0\triangleright R_1\triangleright\cdots
                     \triangleright R_u,\qquad F_i=R_{i-1}/R_i,
$$

where $R_u$ is its kernel. Each $R_i$ is normal in $J$. For $0\le j\le u$, a visit at $j$ takes a table of $t\ge1$ rows with a specified $J$-action on the rows through $J/R_j$. The record action is by $J$ itself. The goal is a canonical table and full transporter in $J$. The row action of a visit can differ from the original primitive action.

Use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) on the fixed presentation for the series. Both this choice and subsequent calculations on the factors use the fixed ordered data, with groups represented as in [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

---

<a id="4_tables/5_factors::lem::children"></a>`lem::children` << [def::series](#4_tables/5_factors::def::series), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request)

**Lemma (Children of a parent orbit).**
At a visit, the $R_i$-orbits, for $i$ decreasing from $j$ to $0$, give a forest of $J$-invariant partitions. Let $B$ be an $R_{i-1}$-orbit and let its children be the $R_i$-orbits contained in it. The action of $R_{i-1}$ on the children is transitive and factors through $F_i$. If $F_i$ is nonabelian, a table on $s\ge2$ children under the parent stabilizer $J_B$ can be solved with the bound of [product](#4_tables/5_factors::lem::product) at $t=s$.

**Proof.**

Normality preserves each partition, and $R_j$ fixes the rows individually. Include the level in each name, so coincident orbits at consecutive levels give a parent with one child. A group element taking one point of $B$ to another within $R_{i-1}$ takes their children to each other. Elements of $R_i$ fix the child names.

By the chief factor structure in [YCL_4](../references.md#references::ref::YCL_4), $F_i$ is elementary abelian or a direct power of a nonabelian simple group. In the latter case its solvable radical is trivial. Apply [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) to $F_i$ itself to obtain the factors. Their action on the children is calculated from lifts. The kernel in $F_i$ is a product of factors. Indeed a nontrivial projection of a normal subgroup to a factor has a nontrivial commutator with that factor, because its center is trivial. This gives a nontrivial normal subgroup inside the factor and hence the entire factor. Remove the factors trivial on the children.

The resulting product in the row image is transitive, faithful and normal in the image of $J_B$ since $R_{i-1}$ is normal in $J$ and fixes $B$ setwise. It satisfies [product](#4_tables/5_factors::lem::product). The removal of factors affects only the description of the row image. All original actions on the records are retained, including the action of the row kernel. $\blacksquare$

---

<a id="4_tables/5_factors::lem::abelian"></a>`lem::abelian` << [def::series](#4_tables/5_factors::def::series), [4_tables/1_records::def::operations](1_records.md#4_tables/1_records::def::operations), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request)

**Lemma (An abelian link on the same series).**
In the setting of [children](#4_tables/5_factors::lem::children), suppose $F_i$ is abelian of order $f_i$ and there are at least two children of $B$. A full answer on the child table under $J_B$ takes at most $f_i$ visits at $i-1$, with $f_i$ rows each, and $O(f_i^2)$ further requests in $H$ for record operations. No new chief series is used.

**Proof.**

Fix a target child $C_0$. For every child $C$ choose $r_C\in J_B$ with $C^{r_C}=C_0$, possible by transitivity. The representatives enumerate all left cosets of $L=(J_B)_{C_0}$ in $J_B$. There are at most $f_i$ children. Work first on a pretranslated table $X$ after applying $r_C$.

For each $f\in F_i$ use a lift $\widehat f\in R_{i-1}$ and form an auxiliary row with the record of $X$ at $C_0^{\widehat f}$ and an additional marker with coset $L$. The child name is independent of the lift because $R_i$ fixes all children. Every child occurs. Use **all of $J$** on this auxiliary table, with row action

$$
                         f^h=(h^{-1}\widehat f h)R_i
                                   \qquad(h\in J).
$$

This is a well-defined right action by normality of the two terms of the series. It factors through $J/R_{i-1}$, since conjugation on the abelian quotient by $R_{i-1}$ is trivial. For $h\in L$ we have

$$
                    (C_0^{\widehat f})^h=C_0^{h^{-1}\widehat f h}.
$$

Thus the marked table is an injective $L$-equivariant encoding of the original child table. It need only be read as such an encoding when the marker is restored.

Compress each record pair under $J$ using [encode](1_records.md#4_tables/1_records::lem::encode) and [one](2_wreath.md#4_tables/2_wreath::lem::one). Canonicalize the resulting $f_i$ rows in the visit at $i-1$. From its witness on the original marked pairs read the extended target. If the common marker there is $Lh$, select $r\in Lh$ from its fixed coset encoding. By [reset](1_records.md#4_tables/1_records::lem::reset), applying $r^{-1}$ restores an $L$-image and right multiplying the complete extended transporter by $r^{-1}$ gives exactly its $L$-transporter. In particular repeated names give consistent records after restoration. Read one per child.

This computation is fixed under $L$ after each $r_C$. Return to $J_B$ by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) on all the child alignments. There is one smaller visit and at most $2f_i$ record operations per alignment, giving the stated bounds. $\blacksquare$

---

<a id="4_tables/5_factors::prop::visits"></a>`prop::visits` << [def::series](#4_tables/5_factors::def::series), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Proposition (Number and size of visits).**
A visit at $j$ has a deterministic solution using only the allowed requests. Counting itself and its recursive visits at abelian links, it makes at most

$$
             t^2\prod_{\substack{i\le j\\ F_i\ \mathrm{abelian}}}
                      (1+|F_i|^3)
                   \le t^2 b^{16}
$$

visits. Every new visit has at most $b^4$ rows. In particular a primitive table on the original $b$ rows takes at most $b^{18}$ visits. One visit with $t$ rows processes at most $ut$ parents, in addition to the individual leaves and a final ordered list of at most $t$ roots.

**Proof.**

For $j=0$ all rows are fixed and [one](2_wreath.md#4_tables/2_wreath::lem::one) on the ordered list suffices. At any visit, process the forest of [children](#4_tables/5_factors::lem::children) using [layers](1_records.md#4_tables/1_records::lem::layers). Each leaf or parent with one child uses one record operation. At a nonabelian link with several children use [product](#4_tables/5_factors::lem::product) via [children](#4_tables/5_factors::lem::children). At an abelian link use [abelian](#4_tables/5_factors::lem::abelian). Since every new visit is at $i-1<j$, induction on $j$ proves correctness including the full transporters. All roots are $J$-orbits, hence individually fixed. There are at most $t$ parents per level. These operations never start a fresh primitive calculation on the auxiliary rows.

Let $V_j(t)$ bound the total visit count. Writing $f_i=|F_i|$ for abelian links, the preceding construction gives

$$
              V_j(t)\le1+\sum_{\substack{i\le j\\ F_i\ \mathrm{abelian}}}
                                 t f_i V_{i-1}(f_i).
$$

Put $c_0=1$ and $c_j=\prod_{i\le j,\ F_i\ \mathrm{abelian}}(1+f_i^3)$. Then

$$
 \begin{aligned}
   c_j&=1+\sum_{\substack{i\le j\\ F_i\ \mathrm{abelian}}} f_i^3 c_{i-1},\\
   V_j(t)&\le1+t\sum_{\substack{i\le j\\ F_i\ \mathrm{abelian}}} f_i^3 c_{i-1}
                \le t^2 c_j
 \end{aligned}
$$

by induction, using $t\ge1$. The primitive group bound in [YCL_4](../references.md#references::ref::YCL_4) on the product of the orders of the abelian composition factors gives $\prod_i f_i\le b^4$, with the product over the abelian links. Indeed these links refine entirely into cyclic factors, and the other links into nonabelian simple factors. Since $1+f_i^3\le f_i^4$, we obtain $c_j\le b^{16}$.

Each abelian factor can therefore be enumerated on the fixed quotient presentation by traversal in at most $b^4$ elements. This bound concerns the listed factor, even if its action on the children has a kernel. Its conjugation row action is computed from the generators of $J$ by quotient membership. Only the fixed series and its prefixes enter the recurrence. $\blacksquare$
