---
namespace: 4_tables/7_local
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - 1_records.md
  - 3_labels.md
---

# Direct computation on movable positions

Here the parameter is the number of positions, even when an individual position contains a large set of letters. We first solve the action by pairs using only the positions and the listed local groups. This supplies the record operation needed to handle arbitrary row actions.

<a id="4_tables/7_local::def::listed"></a>`def::listed` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Listed local groups).**
Let the positions be a disjoint union of ordered sets $I_j$ with total size $k$. At every position of type $j$ the fiber is identified, by given fixed identifications, with a finite set $E_j$. A listed group $A_j\le\operatorname{Sym}(E_j)$ has order at most $M$, where $M\ge1$. The actions are faithful, and the lists and identifications are explicit. Let

$$
                Y\le\prod_j\bigl(A_j\wr\operatorname{Sym}(I_j)\bigr),
                \qquad H=Y/D,\qquad D\trianglelefteq Y .
$$

The subgroups $Y,D$ are given by generators. We include a distinguished marker in each fiber, extending the local action trivially there, so that every position permutation is visible. Write $E$ for the ordered union of the resulting fibers. Thus $Y$ acts faithfully on $E$. For $y\in Y$, let $\bar y$ be its permutation of positions and $y_i$ its arrow from the fiber at $i$ to that at $i^{\bar y}$ in the fixed identifications.

All these data are included in $N$. Fiber sizes can differ between types, and the size of a fiber need not be bounded in terms of $M$. The group $Y$ can impose arbitrary correlations among local arrows and position permutations. No restriction on composition factors is made.

---

<a id="4_tables/7_local::lem::halves"></a>`lem::halves` << [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (Halving the target positions).**
Let a presented group $P$ permute $r$ positions, carrying along an object at each position by a given action on named objects. Thus the output at $i^g$ depends only on $g$ and the object at $i$. Suppose that at a single fixed position, under any current subgroup preserving it, one can choose a canonical image and return the full transporter. Then one can do this on all positions with at most $2^{4r}$ visits including single-position calls. Apart from these calls, the work is $2^{O(r)}$ times a polynomial in the explicit presentations, the maximum sizes of the objects in the orbits and the costs of applying the action and comparing objects.

**Proof.**

The empty instance returns $P$. For one position use the hypothesis. For $r\ge2$ take a fixed target subset $J$ of size $\lfloor r/2\rfloor$. Enumerate its orbit under $P$, and for every possible source subset $I$ choose $p_I$ with $I^{p_I}=J$. These are obtained by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) on at most $2^r$ subsets. Every $p\in P$ is in exactly one of the sets $p_I P_J$, namely that for $I=J^{p^{-1}}$, where $P_J$ preserves $J$ setwise.

Move the whole input by $p_I$. Under $P_J$ first process the restriction to $J$. If $a$ is its witness and $S$ its full target stabilizer in $P_J$, move the whole current input by $a$. Process the complementary positions under $S$. If the latter transporter is $T$, the transporter on this branch, including the preliminary move, is

$$
                              p_I a T .
$$

Indeed the first part permits all and only $aS$ after the preliminary move, and the second answer retains exactly the elements of $S$ realizing its target. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber), the branch result depends only on the $P_J$-orbit of the pretranslated array. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) on all the $p_I P_J$ to choose the least array and recover every map to it.

For positive $r$ the number of visits satisfies

$$
        C(1)=1,\qquad
        C(r)\le1+2^r\bigl(C(\lfloor r/2\rfloor)+C(\lceil r/2\rceil)\bigr)
                      \quad(r\ge2).
$$

In particular $C(2)\le9$ and $C(3)\le81$. For $r\ge4$ use $r+1+4\lceil r/2\rceil\le4r-1$ to obtain $C(r)\le2^{4r}$ by induction. At each visit the subgroup and actions on the retained positions are computed in the original coordinates. Orbit traversal, compression by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and the union of tied answers have the stated cost. $\blacksquare$

---

<a id="4_tables/7_local::lem::joint"></a>`lem::joint` << [def::listed](#4_tables/7_local::def::listed), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Lemma (A simultaneous pair of actions).**
For $P\le H^2$ acting on $H$ by $x\mapsto a^{-1}xb$ for $(a,b)\in P$, a canonical member of the orbit and the full transporter in $P$ can be computed in $2^{O(k)}M^{O(1)}N^{O(1)}$ bit operations, with no external request.

**Proof.**

By [lift_pairs](1_records.md#4_tables/1_records::lem::lift_pairs) work with the full preimage of $P$ in $Y^2$ and any lift of $x$. In this proof $x,a,b$ denote elements of $Y$. When $k=0$, $Y$ is trivial, so return the input, the identity pair and the whole acting group.

For $k>0$ begin with $\sigma=\bar x$, the position permutation. At each position $i$ place the value $i^\sigma$. A pair sends the row to $i^{\bar a}$ and the value to $(i^\sigma)^{\bar b}$. This is the permutation $\bar a^{-1}\sigma\bar b$. Apply [halves](#4_tables/7_local::lem::halves). At one fixed row the column value ranges over an orbit of at most $k$ points. Select its least value and take all point transporters.

Lift the step to the whole member and retain the full subgroup of pairs fixing the chosen position permutation, now written $\sigma$. In this subgroup

$$
                            \bar a\sigma=\sigma\bar b .
$$

The remaining data are the local bijections $x_i$ from the fiber at $i$ to that at $i^\sigma$. For the stabilizing pairs the action on these data is

$$
                i\longmapsto i^{\bar a},
                \qquad x_i\longmapsto a_i^{-1}x_i b_{i^\sigma}.
$$

In fact a point starting at $i^{\bar a}$ goes back along $a_i$, then forward through $x_i$ and finally along $b_{i^\sigma}$. The last fiber is at $(i^{\bar a})^\sigma$, as needed.

Apply [halves](#4_tables/7_local::lem::halves) a second time, with these local bijections as the position objects. When $i$ is fixed, so is its partner $i^\sigma$ on the other side. Enumerate the **joint image** of the current subgroup on these two fibers. It has at most $M^2$ elements by the fixed identifications. Use its action to choose the least bijection in the local orbit and all elements carrying the input to it. Take the complete preimage, including the joint kernel, by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). This allows precisely the choices compatible with the previously fixed positions.

The chosen permutation and arrows determine $x$ uniquely in $Y$. Use [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) for the two successive stages and project by [lift_pairs](1_records.md#4_tables/1_records::lem::lift_pairs) to $P$. Both halving calculations retain groups on the original two copies of the cover. Their visit bounds and the costs polynomial in the joint lists and the explicit sizes give the stated bit bound. $\blacksquare$

---

<a id="4_tables/7_local::cor::intersections"></a>`cor::intersections` << [def::listed](#4_tables/7_local::def::listed), [4_tables/1_records::def::operations](1_records.md#4_tables/1_records::def::operations), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Corollary (Records and intersections in the listed setting).**
The operation on one record in $H$ and internal coset intersection in $H$ both take $2^{O(k)}M^{O(1)}N^{O(1)}$ time without any external request. The same holds in $Y$ and its subgroups with their supplied embeddings.

**Proof.**

For a record $Ux$ under $B$, apply [joint](#4_tables/7_local::lem::joint) to $P=U\times B$ and obtain a canonical $z\in UxB$. Choose $Uz$ as target. A different representative of $Ux$ gives the same double coset. Project the transporter of pairs to its second coordinate. The result is exactly

$$
                         B\cap x^{-1}Uz,
$$

since $a^{-1}xb=z$ with $a\in U$ is equivalent to $xb\in Uz$. Thus this calculation provides the operation of [operations](1_records.md#4_tables/1_records::def::operations) directly.

For a prescribed $y$, use the same procedure on $x,y$ under $U\times B$. Distinct canonical members mean the transporter is empty. For a common target $z$, right multiply the full transporter from $x$ to $z$ by the inverse of any one pair from $y$ to $z$. The result is the full transporter from $x$ to $y$. Its second projection is $B\cap x^{-1}Uy$.

In particular set $x=1$, $y=uv^{-1}$ and multiply that projection on the right by $v$ to get $Uu\cap Bv$. Image formation and compression use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Taking trivial denominator and the given subgroup in place of $Y$ proves the additional cases. $\blacksquare$

---

<a id="4_tables/7_local::lem::letters"></a>`lem::letters` << [def::listed](#4_tables/7_local::def::listed), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (A table on all fiber letters).**
Let $P\le Y$ act on the whole faithful set $E$ by its given permutations, and let the record subgroups be arbitrary subgroups of $Y$. One can canonicalize a table on $E$ with full transporter in $P$ in $2^{O(k)}M^{O(1)}N^{O(1)}$ time.

**Proof.**

Regard each fiber with its array of records as one position object. An element of $P$ moves the position, applies the indicated local bijection to the rows of the fiber and multiplies each record by that same element of $P$. This is an action of the kind required in [halves](#4_tables/7_local::lem::halves).

At a single fixed fiber the current subgroup $B\le P$ induces a group of at most $M$ permutations of its letters. Enumerate this image with one actual lift per permutation. For each lift move the whole array in the fiber and use the pointwise fiber kernel to canonicalize its records in fixed letter order, by [ordered](1_records.md#4_tables/1_records::lem::ordered) and [intersections](#4_tables/7_local::cor::intersections). The lifts run through all left cosets of the kernel, so [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) gives the full answer in $B$.

The count for [halves](#4_tables/7_local::lem::halves) uses $k$ positions. A single-position calculation costs at most $M$ times a polynomial number of direct record operations. The explicit length of the fiber is included in $N$. Thus the stages together satisfy the stated bound, even when there are more than $M$ letters in a fiber. $\blacksquare$

---

<a id="4_tables/7_local::lem::weight"></a>`lem::weight` << [def::listed](#4_tables/7_local::def::listed), [4_tables/3_labels::def::labels](3_labels.md#4_tables/3_labels::def::labels), [4_tables/3_labels::def::rule](3_labels.md#4_tables/3_labels::def::rule)

**Lemma (Subdivision by fibers).**
Suppose $k\ge1$ and $\pi$ in the label problem is the identity on a group $P\le Y$ acting faithfully on $E$. Let $u=\lceil\log(2M)\rceil$. For a nonempty active orbit $O$ of $\bar M$, let $s(O)$ count the fibers meeting it. Then

$$
       w=\max_O\left(3(s(O)-1)+u\,\mathbf 1_{\{|O|>1\}}\right)
$$

is admissible for a fixed rule. It is at most $3(k-1)+u$.

**Proof.**

In the intransitive case partition the active set into the orbit of its first point and the rest. In both children of [grouping](3_labels.md#4_tables/3_labels::lem::grouping) the subgroup $\bar M$ is unchanged and the remaining active orbits are old ones. Thus the maximum cannot increase.

Suppose the active set $A$ is transitive and has at least two points. Put $s=s(A)$ and $L=\bar M^\Delta$, using the restriction to active and common points. If $s>1$, the nonempty intersections of $A$ with the fibers are permuted transitively. Choose the first $\lfloor s/2\rfloor$ such fibers and let $L'$ stabilize the union of their intersections with $A$. Its index $I$ satisfies $2\le I\le 2^s$ by the orbit on the possible unions. Every child orbit meets at most $\lceil s/2\rceil$ fibers. The weight therefore decreases by at least $3\lfloor s/2\rfloor\ge\log I$.

For $s=1$ take the pointwise stabilizer $L'$ of $A$ in $L$. Every element of $\bar M$ preserves the unique fiber in question, so its action on $A$ factors through its local image, of order at most $M$. Now $2\le I\le M$, and the new active orbits are singletons with weight zero. The weight decreases by $u\ge\log I$.

In both cases use [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) on the subset or the ordered tuple in question and lift by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). These traversals are polynomial in the index and explicit sizes. This proves the rule of [rule](3_labels.md#4_tables/3_labels::def::rule) with the displayed maximum. $\blacksquare$

---

<a id="4_tables/7_local::prop::orbits"></a>`prop::orbits` << [def::listed](#4_tables/7_local::def::listed), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [4_tables/3_labels::def::labels](3_labels.md#4_tables/3_labels::def::labels), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Proposition (Arbitrary rows on the faithful cover).**
For $G\le Y$ and any specified row action of $G$, a table with record subgroups in $Y$ has a canonical image and full transporter in time $2^{O(k)}M^{O(1)}N^{O(1)}$. The row action may depend on the local arrows.

**Proof.**

If $k=0$, the group is trivial. In this case or for an empty row set return the input, the identity and the whole group. In the remaining case fix a row orbit of size $m_i>0$, choose its reference row and let $V\le G$ be the row stabilizer. Identify the rows with $V\backslash G$ by a transporter to each row from the reference. Apply [labels](3_labels.md#4_tables/3_labels::def::labels) with

$$
                P=Q=G,\qquad \pi=\operatorname{id}_G,\qquad
                \bar M=V,\qquad A=E,\qquad C=\varnothing .
$$

By faithfulness of the action on $E$, the full-domain labels are exactly the right cosets $V\gamma$. This representation of the orbit table by the corresponding unordered set of labels and records is equivariant and injective. It uses the generators of the actual row action only to find $V$ and its cosets. In particular no factorization through the position action is assumed.

Solve by [sparse](3_labels.md#4_tables/3_labels::prop::sparse) with [weight](#4_tables/7_local::lem::weight). Its two terminal operations are supplied by [intersections](#4_tables/7_local::cor::intersections) and [letters](#4_tables/7_local::lem::letters). Apply the returned witness to the orbit table in the original coordinates. The orbit table has thereby been canonicalized under $G$, with its entire transporter. Compress it into a record by [encode](1_records.md#4_tables/1_records::lem::encode). Since the separate row orbits are fixed setwise, combine their records in order by [ordered](1_records.md#4_tables/1_records::lem::ordered) and [intersections](#4_tables/7_local::cor::intersections). The resulting common group element is imposed on **all** orbits. This step retains correlations even when different orbit tables were reached by incompatible individual witnesses.

For the count write $m=\sum_i m_i$ and $w_0=3(k-1)+u$ with $u=\lceil\log(2M)\rceil$. The total number of sparse visits and the largest number of simultaneous labels before filling in dummy entries satisfy

$$
 \begin{aligned}
    \sum_i 2^{4w_0}(2|E|-1)m_i^3
        &\le 2^{4w_0}(2|E|-1)m^3,\\
    \max_i 2^{w_0}m_i &\le 2^{w_0}m .
 \end{aligned}
$$

The second bound also pays for listing the fragments of a parent before separating its branches. Each visit calls the full-domain terminal at most once and makes $O(2^{w_0}m+|E|+1)$ direct record operations. The terminal calculation may itself use the halving algorithm and the direct pair algorithm. These are a fixed number of substitutions. In particular neither of them calls the sparse procedure.

All intermediate groups use the original cover, and [dictionaries](1_records.md#4_tables/1_records::lem::dictionaries) retains the types by arrays of bounded length in the entrance coordinates. Thus the visit sizes are polynomial in $N+2^{w_0}m$. The visit count, the work per visit and the terminal bounds multiply to $2^{O(k)}M^{O(1)}N^{O(1)}$ because $|E|,m\le N$ and $2^u\le4M$. $\blacksquare$

---

<a id="4_tables/7_local::thm::local"></a>`thm::local` << [def::listed](#4_tables/7_local::def::listed), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Direct algorithms on listed local groups).**
Let $H=Y/D$ have the given presentation on $k$ movable positions of listed local groups of order at most $M$. Both of the following problems have deterministic algorithms taking at most

$$
                         2^{O(k)}M^{O(1)}N^{O(1)}
$$

bit operations, with no external requests. Each returns a canonical image, a witness and a compressed full transporter in the specified acting group.

1. Canonicalize $x\in H$ under $x\mapsto a^{-1}xb$ for any given subgroup $P\le H^2$, including ordinary double cosets.
2. Canonicalize a table under any given subgroup $G\le H$ with any explicit row action and record subgroups in $H$.

**Proof.**

1. **Correlated pairs.** Apply [joint](#4_tables/7_local::lem::joint) directly. For an ordinary double coset $AxB$, take $P=A\times B$. The resulting member depends only on the fixed data and that double coset.

2. **Tables in the quotient.** Let $\eta:Y\twoheadrightarrow H$ be the quotient map. Work under $\widetilde G=\eta^{-1}(G)$, lifting the row action by composition with $\eta$. Replace $Ua$ in each record by $\eta^{-1}(U)\widetilde a$, with $\eta(\widetilde a)=a$. This is the full inverse image of the coset. Keep the original type names, including their encodings in $H$. The lifted data are independent of all chosen representatives, and their translation by $g\in\widetilde G$ is exactly the lift of translation by $\eta(g)$.

   Use [orbits](#4_tables/7_local::prop::orbits) on $Y$. Intermediate label fragments may move under the denominator, so all their transporter calculations are performed in the covering group. At return the complete lifted table is again an array of full preimages, and its transporter is the full inverse image of the quotient transporter to its projection. Project the witness and stabilizer by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). If an input row is an ordered tuple, first encode that tuple on the cover by [ordered](1_records.md#4_tables/1_records::lem::ordered) and [encode](1_records.md#4_tables/1_records::lem::encode), using [intersections](#4_tables/7_local::cor::intersections). The additional work is polynomial in the explicit tuple lengths times the same local bound. $\blacksquare$

---

<a id="4_tables/7_local::cor::permutations"></a>`cor::permutations` << [def::listed](#4_tables/7_local::def::listed), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Small permutation domains).**
On any given permutation group on $k$ letters, or any of its explicit sections, the two tasks of [local](#4_tables/7_local::thm::local) take $2^{O(k)}N^{O(1)}$ bit operations. More generally, for listed local groups, if $k+\log M=O(\log^2(d+2)+\log N)$ the time is polynomial in $Q_dN$.

**Proof.**

Use $k$ positions with trivial local groups and take the prescribed subgroup as the faithful cover. Any section is then an allowed quotient. For the last bound substitute the estimates for $k,\log M$ into [local](#4_tables/7_local::thm::local). $\blacksquare$
