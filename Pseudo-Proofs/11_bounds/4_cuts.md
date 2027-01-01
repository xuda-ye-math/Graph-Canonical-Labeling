---
namespace: 11_bounds/4_cuts
imports:
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../8_restriction/1_blocks.md
  - ../8_restriction/2_search.md
  - 1_local.md
  - 3_small.md
---

# Two cuts and a smaller faithful domain

One cut makes the action inside each block small in degree. A second cut uses the primitive actions on sibling blocks. The two resulting estimates serve different purposes. One reduces the degree and the other bounds the logarithm of a group order.

<a id="11_bounds/4_cuts::def::faithful_request"></a>`def::faithful_request` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (The input at a recursive node).**
A faithful request has $H\le S_s$ in $\widehat\Gamma_d$, subgroups $A,B\le H$, and $x\in H$. Pass the integer $d$, the ordered domain and the three compressed lists from [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) together with this member. It asks for the selected member of $AxB$. The input has

$$
               O((s+2)^3\log(s+2)+\log(d+2))
$$

bits. Embedded actions, quotient maps and return data for any other domain stay with the caller. In this file suppose $s>d$ and put $\sigma_s=(d+2)(1+\log(s+2))$.

---

<a id="11_bounds/4_cuts::lem::cut"></a>`lem::cut` << [def::faithful_request](#11_bounds/4_cuts::def::faithful_request), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks)

**Lemma (Terminal blocks and their parents).**
There is a fixed $H$-invariant partition $\mathcal B$ into blocks of size at most $\sqrt s$. After omitting the leaves that are entire orbits, the remaining block names are partitioned into sibling sets $C_\beta$ indexed by fewer than or equal to $\sqrt s$ parents. The stabilizer of each such parent induces a primitive group $R_\beta$ on $C_\beta$ with

$$
                  \log|R_\beta|
                     \le 14\lceil\log(d!)\rceil\log(s+2).
$$

All the partitions and actions are computable in polynomial time in $s+2$ on a compressed input.

**Proof.**

Start at the orbits of $H$. At a node of size greater than $\sqrt s$ take a maximal proper system of blocks for its setwise stabilizer on that node, allowing singleton children. More precisely choose a maximal proper block containing a fixed point, and take its translates. The action is transitive on the node and primitive on its children. The children have equal size and their setwise stabilizers are transitive inside them. Apply the same choice at all translates by transporting the partition. It is well defined since the old stabilizer permutes the parts.

One may compute a maximal block using the block algorithm of [YCL_3](../references.md#references::ref::YCL_3). Starting with the singleton partition, close pairs together with their translates under generators to get the least invariant equivalence containing a proposed merger. Accept a strict merger if the result is still proper, and continue until no such merger remains. A proper coarsening would allow such a pair, proving maximality. The forest has at most $2s$ nodes and each operation has polynomial cost.

Stop as soon as the size is at most $\sqrt s$. A parent of a terminal node has all its children terminal since they have equal size. Distinct such parents are disjoint, and each has more than $\sqrt s$ points. There are at most $\sqrt s$ of them. Each remaining leaf that is a whole orbit gives a fixed block name. Deleting just these names preserves faithfulness of the induced block image $P$. The sibling actions are sections of $H$. By [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) all simple factors have order at most $d!$, so the primitive order estimate of [YCL_4](../references.md#references::ref::YCL_4) gives the bound. This is the square-root cut of [YCL_12](../references.md#references::ref::YCL_12). $\blacksquare$

---

<a id="11_bounds/4_cuts::lem::second_partition"></a>`lem::second_partition` << [def::faithful_request](#11_bounds/4_cuts::def::faithful_request), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [11_bounds/1_local::def::scale](1_local.md#11_bounds/1_local::def::scale)

**Lemma (A small number of new blocks).**
Apply [localization](1_local.md#11_bounds/1_local::thm::localization) at the cut of [cut](#11_bounds/4_cuts::lem::cut). Each resulting group $G=(P\times E)\wr W$ has a faithful permutation model of degree polynomial in $s+2$ with an invariant partition $\mathcal C$. Its block image $Q$ acts faithfully on $b=|\mathcal C|$ names with

$$
           b\le\sqrt s\,\sigma_s^{O(1)}.
$$

For every new block $\gamma$ its induced internal group $L'_\gamma$ satisfies

$$
          \log|L'_\gamma|\le 14\lceil\log(d!)\rceil\log(s+2).
$$

**Proof.**

When $E=L_\alpha^2$ take two copies of $\alpha$, with at most $2\sqrt s$ points. For the remaining nontrivial alternative in [local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request),

$$
          \deg E\le 6d(\log d)\log|L_\alpha|
             \le 6d(\log d)\sqrt s\log(s+2),
$$

since $L_\alpha\le\operatorname{Sym}(\alpha)$. For the trivial factor take no points. Thus there is an explicit faithful domain for $E$ of size $a_E\le\sqrt s\,\sigma_s^{O(1)}$.

For each of the $q$ outer positions take a copy of the remaining block names of $P$, the domain of $E$ and one marker, using [product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product). This has degree at most $q(s+a_E+1)$, polynomial in $s+2$ since $q\le(d+2)^{O(1)}$ and $d<s$. The markers retain the full outer action even when no other points remain.

In each copy use each sibling set $C_\beta$ as a new block and every other point as a singleton block. This partition is invariant as a family, including the singleton blocks that move. With $h$ terminal parents,

$$
                     b=q(h+a_E+1)\le\sqrt s\,\sigma_s^{O(1)} .
$$

The stabilizer of a particular sibling set fixes the outer position. Its action on the set comes from the stabilizer of the old parent, since the union of those old children is exactly the parent. It is therefore contained in the corresponding $R_\beta$. A singleton has trivial internal action. The assertion follows from [cut](#11_bounds/4_cuts::lem::cut). $\blacksquare$

---

<a id="11_bounds/4_cuts::lem::proposals"></a>`lem::proposals` << [def::faithful_request](#11_bounds/4_cuts::def::faithful_request), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [11_bounds/1_local::def::scale](1_local.md#11_bounds/1_local::def::scale)

**Lemma (The two projections after the second cut).**
For each group $G$ of [second_partition](#11_bounds/4_cuts::lem::second_partition), apply [localization](1_local.md#11_bounds/1_local::thm::localization) there with its new partition. Each resulting selection request requires at most one further faithful request on $v$ points, with

$$
                      v\le\sqrt s\,\sigma_s^{C_1}
$$

for an absolute positive integer $C_1$. Over both localizations the total number of such proposals is polynomial in $s+2$. All work other than answering them costs $(Q_d(s+2))^{O(1)}$.

**Proof.**

Lift any section to the full group by [pullback](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pullback). A group after the second localization is

$$
               H'=(Q\times E')\wr W',\qquad
               W'\le S_{q'},\qquad q'\le(d+2)^{O(1)} .
$$

Use the projections to

$$
                  M=Q\wr W',\qquad J=E'\wr W'.
$$

Together they are injective, since they record all base components and the same outer permutation. Both groups are in $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure).

If $E'=(L'_\gamma)^2$, then $\log|E'|$ is short at the original scale by [second_partition](#11_bounds/4_cuts::lem::second_partition). In the conjugation alternative the degree of $E'$ is at most $6d(\log d)\log|L'_\gamma|$, also short. Its logarithmic order is thus bounded by the logarithm of a factorial of a short number, which is short as well. The trivial case is immediate. Consequently

$$
                 \log|J|\le q'\log|E'|+\log(q'!)
$$

is short. The same estimates hold at any supplied entry size enlarged to include $s$, as allowed in [scale](1_local.md#11_bounds/1_local::def::scale).

Use [joint](../2_groups/3_cosets.md#2_groups/3_cosets::lem::joint) with $M$ first. At this stage the sides of the double coset are independent and their image is the product of the two projected subgroups. By [pairs](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pairs) one request for $D(M)$ gives the first choice. Lift its full transporter, move the original member and retain the full preimage of the target stabilizer. Use [small_order](3_small.md#11_bounds/3_small::thm::small_order) on $J$ under the projection of this stabilizer, where the two sides may now be dependent. This second choice needs no recursive request.

Use one copy of the marked wreath action for $M$. By [second_partition](#11_bounds/4_cuts::lem::second_partition) the new faithful degree is

$$
                  v=q'(b+1)\le\sqrt s\,\sigma_s^{C_1}
$$

after increasing the fixed exponent. All the extra work to lift and intersect for the two projections is local by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport).

The first localization has polynomially many requests in $s+d+2$. Each group to which the second is applied has faithful degree polynomial in $s+2$. The second count is polynomial in that degree and $d+2$, independently of the length of the local algebra data. Multiply just these two counts by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). Compress lists on the new domains, and use [short_cost](1_local.md#11_bounds/1_local::lem::short_cost) for local changes of size. The remaining operations have only a fixed number of nested polynomial bounds in $Q_d(s+2)$. $\blacksquare$
