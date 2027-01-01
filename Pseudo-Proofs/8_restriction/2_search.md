---
namespace: 8_restriction/2_search
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../4_tables/1_records.md
  - ../4_tables/6_general.md
  - 1_blocks.md
---

# A single descending search

The block kernel can be large. We seek one strict restriction before returning to the original list. At a quotient step it suffices to find a feature that still moves.

<a id="8_restriction/2_search::def::search"></a>`def::search` << [8_restriction/1_blocks::def::blocks](1_blocks.md#8_restriction/1_blocks::def::blocks), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction)

**Definition (Current group and moving rows).**
Fix a paired cover $\widetilde G$ for one search. Its block kernel $K_0$, block image $P_0$ and all $F_\alpha$ remain the same during that search. At an intermediate stage use

$$
        R\trianglelefteq\widetilde G,\quad R\le K_0,\qquad
        G=\widetilde G/R,\quad K=K_0/R,\quad G/K=P_0 .
$$

The current input $X$ is a table with row set $I$ acted on through $P_0$. Each row has a single record, also in every table feature passed to this search. Its acting group and ambient group are both $G$. Write its row at $i$ as $X_i=(\tau_i,U_{\tau_i}a_i)$. The initial denominator is trivial and the first table is that of [block_records](1_blocks.md#8_restriction/1_blocks::lem::block_records). More generally any moving table satisfying these conditions is allowed. The task is a strict restriction under $G$, or a certificate that $X$ is fixed. All fixed data are the same across the orbit being treated.

A row equality $X_i^g=X_{i^g}$ concerns the record after right multiplication at its new index. An element of $K$ fixes all indices. Movement and equality can be tested on generators by comparing types and cosets.

---

<a id="8_restriction/2_search::def::local_request"></a>`def::local_request` << [8_restriction/1_blocks::def::blocks](1_blocks.md#8_restriction/1_blocks::def::blocks), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Definition (Permitted local groups).**
For this partition allow requests for $D((P\times E)\wr W)$, or a section of this group, where

$$
 \begin{gathered}
 W\le S_q,\quad W\in\widehat\Gamma_d,\quad
                1\le q\le (d+2)^{O(1)},\\
 E=1,\qquad E=L_\alpha^2,\qquad\text{or}\qquad
 E\in\widehat\Gamma_d,\quad
         \deg E\le 3r d\log d,\quad 1\le r\le2\log|L_\alpha|
 \end{gathered}
$$

for some $\alpha$ in the last two cases. The last degree is for an explicit faithful action. The top group may be trivial on one position. A fixed polynomial exponent bounds the top degree uniformly. By [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) one may lift a request whose base is a section of $P\times E$ without changing its top group.

---

<a id="8_restriction/2_search::lem::target"></a>`lem::target` << [def::search](#8_restriction/2_search::def::search), [2_groups/2_quotients::def::compatible](../2_groups/2_quotients.md#2_groups/2_quotients::def::compatible), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Recovering a restriction from a chosen feature).**
Let $Z$ be a nonfixed equivariant table feature of $X$ in $G$. A chosen canonical $Z_*$ and any $t$ sending $Z$ to $Z_*$ yield a strict restriction on $X$ in additional time polynomial in $Q_dN$. This applies also when the choice was made using a subgroup $S\le G$ after proving $Z^G=Z^S$.

**Proof.**

For a table with source records $(\tau_i,U_{\tau_i}a_i)$ and target records $(\sigma_j,U_{\sigma_j}b_j)$, the entry from row $i$ to row $j$ is empty for different types and otherwise equals

$$
              a_i^{-1}U_{\tau_i}b_j\ \cap\
                          \{g\in G:i^g=j\}.
$$

Each is a coset or empty. Composition of a forward record map, an inverse and another forward map proves the rectangle condition of [compatible](../2_groups/2_quotients.md#2_groups/2_quotients::def::compatible). Evaluate the entries and solve the constraints by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport). In particular comparing $Z_*$ with itself yields all of $G_{Z_*}$. The preimage of the selected target among maps from $Z$ is $tG_{Z_*}$.

Since $Z$ moves, this subgroup is proper. On $X^g$ the coset is $g^{-1}tG_{Z_*}$ by equivariance and the common choice of target, proving [restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction). Even in the equal-orbit case, elements of $G$ outside $S$ can stabilize $Z_*$. The calculation just given includes them. $\blacksquare$

---

<a id="8_restriction/2_search::lem::projection"></a>`lem::projection` << [def::search](#8_restriction/2_search::def::search), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction)

**Lemma (Independent normal orbits on the rows).**
For $1\ne S\trianglelefteq G$ with $S\le K$, the table

$$
           (X/S)_i=(\tau_i,(U_{\tau_i}S/S)\bar a_i)
                       \quad\text{in } G/S
$$

is equivariant and records exactly the independent $S$-orbits of the rows. If it moves, one search at the larger denominator given by the preimage of $S$ suffices. If it is fixed, for each $g\in G$ and $i\in I$ there exists $s^{(i)}\in S$ with

$$
                            X_i^{s^{(i)}g}=X_{i^g}.
$$

**Proof.**

The preimage of the indicated quotient coset is $U_{\tau_i}a_iS$ by normality. Its members describe precisely all the possible row cosets obtainable by an independent element of $S$. The indices are unchanged by $S$. Right multiplication therefore commutes with this projection, and a moving projection supplies a proper restriction by [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart). The preimage denominator is strictly larger and lies in $K_0$.

For a fixed projection and a given $g$, the record $X_i^g$ and $X_{i^g}$ belong to the same $S$-orbit. Move the correcting element to the left of $g$ by normality. This argument gives one element per row. Equality of the projected tables alone does not imply that all rows admit a common correction.

For example take $a=(1\ 2)$ and $b=(3\ 4)$ on the two corresponding blocks, $H=\langle a,b\rangle$, $\widetilde G=H\times1$, $R=1$ and $z=1$. Identify $G=K$ with $H$. The row stabilizers are $\langle b\rangle$ and $\langle a\rangle$.

For $S=\langle ab\rangle$ the projection is fixed. Yet $g=a$ requires $ab$ on the first row and $1$ on the second. $\blacksquare$

---

<a id="8_restriction/2_search::lem::descent_rule"></a>`lem::descent_rule` << [def::search](#8_restriction/2_search::def::search), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [def::local_request](#8_restriction/2_search::def::local_request)

**Lemma (Changing the feature at a descent).**
Suppose a table $Z$ on rows acted on through $P_0$ is computed equivariantly from $X$ on the orbit being treated. If $Z/S$ moves for a nontrivial normal $S\le K$, a single restriction on $Z/S$ suffices for the current search. If a canonical image of $Z$ itself can be computed and $Z$ moves, one can return immediately. At $K=1$ the search needs only permitted local requests.

**Proof.**

The first case applies [projection](#8_restriction/2_search::lem::projection) to $Z$ and lifts by [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart). The next invocation needs only its new table, the same paired cover and the new denominator. The second case is [target](#8_restriction/2_search::lem::target). In either case the current search has no second descendant. For $K=1$ the group is the explicit image $P_0\le P$. Apply [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) to $X$ in this group and use [target](#8_restriction/2_search::lem::target) if it moves. Lift the resulting base group requests into [local_request](#8_restriction/2_search::def::local_request) with $E=1$ by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath). $\blacksquare$

---

<a id="8_restriction/2_search::lem::alphabet"></a>`lem::alphabet` << [def::search](#8_restriction/2_search::def::search), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (Discarding old descriptions at a descent).**
Throughout a single search, fixed names can be replaced by ordered integers and every subgroup and coset in the next table can be re-encoded on the original two copies of $[s]$. A table passed down on $m$ rows requires a polynomial in $s+m+2$ bits after this replacement.

**Proof.**

Sort the distinct types occurring in the table using the fixed coordinates of their defining data. The set of types does not change on its orbit. Store their order and the dictionary to their previous descriptions in the caller. Include the subgroup of each type, replacing it by its fixed encoding on the original cover. For a quotient by a normal subgroup take its full preimage there. A coset contributes one additional permutation.

The new row action is given on compressed generators, evaluated by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Its domain, the partition and the paired cover data have size polynomial in $s+m+2$. This encoding suffices to test movement, apply record updates and recover an answer as an element and a subgroup of the original cover. The dictionary lets the caller interpret that answer. A deeper call never needs to expand the history of a name. $\blacksquare$
