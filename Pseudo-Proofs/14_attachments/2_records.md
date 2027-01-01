---
namespace: 14_attachments/2_records
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../13_refinement/2_moments.md
  - 1_marks.md
---

# A common choice for overlapping boundaries

Two attachments may meet the core at the same vertices. Even if the attachments are isomorphic, their possible identifications with the core need not agree. We keep every allowed identification of each attachment and choose all records under one permutation of the core. The input is the typed family of [Ganz_topological](../references.md#references::ref::Ganz_topological). We adapt the coordinates on occupied cosets of [YCZ_marks](../references.md#references::ref::YCZ_marks) to injections with varying image sets. We first bound the cost in terms of the number of positions in a record.

<a id="14_attachments/2_records::def::records"></a>`def::records` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Typed injections).**
Fix $d\ge5$ and a permutation quotient $H\in\widehat\Gamma_d$ acting on a finite ordered set $I$. Each type $\tau$ has a fixed name, a set $[s_\tau]=\{0,\ldots,s_\tau-1\}$ of positions and a position group $\Theta_\tau\le S_{s_\tau}$ specified by generators. The moving object is an unordered multiset of records

$$
       (\tau,\Theta_\tau x),\qquad
       x:[s_\tau]\hookrightarrow I,\qquad
       (\tau,\Theta_\tau x)^g=(\tau,\Theta_\tau xg).
$$

One representative injection per occurrence suffices. Multiplicities may be in binary. Distinct records may have equal or overlapping images. Names, position orders, position groups, the ordered cover and the supplied action of $H$ are fixed. Ignore zero multiplicities. The size $N$ includes all explicit data.

A full answer consists of a canonical multiset under $H$, a witness to it, and the full preimage of its stabilizer on the original cover. Output injections are represented by the least members of their cosets. Every update by a witness acts on the entire moving multiset.

---

<a id="14_attachments/2_records::lem::tuples"></a>`lem::tuples` << [13_refinement/2_moments::def::family](../13_refinement/2_moments.md#13_refinement/2_moments::def::family), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Sets of tuples with moving markers).**
Let $K\in\widehat\Gamma_d$ be a permutation quotient acting on two disjoint finite ordered sets of markers and letters. Given a multiset of pairs $(c,A)$ with a marker $c$ and a finite set $A$ of tuples of letters, one can find a full answer in $(Q_dN)^{O(1)}$ bit operations. The action on tuples preserves positions. Fixed colors and binary multiplicities are allowed.

**Proof.**

For any multiset of colored subsets, consolidate equal subset and color pairs by addition, adjoining the positive sum to the color. This encoding is equivariant and invertible. Thus [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families) applies even to binary multiplicities. Bit lengths of sums grow by at most one plus the logarithm of the list length.

First take the union of all the tuple sets, without repetitions. Encode a tuple $(w_1,\ldots,w_l)$ by the subset $\{(i,w_i):1\le i\le l\}$ of the product of the index range and the letters. Indices are fixed and the maximum tuple length is invariant, taken to be zero for an empty union. This distinguishes tuples even with repetitions, including the empty tuple. Choose the whole union by [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families). Move all pairs and pull the complete target stabilizer back to the original cover, including the kernel of the action on the union data.

The sorted list of tuples now present is fixed as a set. The retained group acts on that list by lookup. Encode each pair by a subset of the disjoint union of this list and the markers, containing exactly its marker and the entries of its tuple set. Apply [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families) to this second action and pull its stabilizer back inside the retained group on the original cover. An element invisible on the tuple union can still move a marker. It must pass this second test too. Since the union was a projection of the multiset, [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) gives exactly the full answer.

No power of the alphabet indexed by the tuple length has been listed. Both domains have polynomial size in the explicit input. $\blacksquare$

---

<a id="14_attachments/2_records::def::parents"></a>`def::parents` << [def::records](#14_attachments/2_records::def::records), [14_attachments/1_marks::def::mark](1_marks.md#14_attachments/1_marks::def::mark)

**Definition (Occupied parents).**
Fix one type and suppress its name. Write $s=s_\tau$ and $\Theta=\Theta_\tau$. For an intermediate group $\Theta\le R\le S_s$ the parent of $\Theta x$ is $C=Rx$. Its multiplicity is the sum over the records with this parent. An occupied parent has positive multiplicity. When the parent multiset has been chosen, let $K$ be its full stabilizer within the group allowed before the choice.

Write $\rho_C$ for the lexicographically least injection in $C$. The list of occupied parents is ordered by these injections. For $g\in K$ put

$$
                    k_C(g)=\rho_C g\rho_{C^g}^{-1}.
$$

An inverse injection is used only on its image.

---

<a id="14_attachments/2_records::lem::coordinates"></a>`lem::coordinates` << [def::parents](#14_attachments/2_records::def::parents), [def::records](#14_attachments/2_records::def::records), [14_attachments/1_marks::def::mark](1_marks.md#14_attachments/1_marks::def::mark)

**Lemma (Coordinates for a finer parent).**
Let $(\Omega,Z)$ be a mark for $\Theta<R$, and $J=\operatorname{Stab}_R(Z)$. There is an explicit $K$-action on marked copies of $\Omega$, one per occupied parent, in which the map

$$
             Jx\longmapsto (C,Z^{x\rho_C^{-1}}),\qquad C=Rx,
$$

is well defined, injective and equivariant. The actions and images of the listed records take polynomial time in the input and the explicit mark.

**Proof.**

1. **Choosing the coordinates.** Two injections $x,y$ lie in the same $R$-coset precisely when their image sets agree and $xy^{-1}\in R$. To find $\rho_C$ from $x$, choose the smallest possible value at the first position using its $R$-orbit, update the representative, and continue in the stabilizer of that position. After each step the pointwise stabilizer of the treated positions gives exactly the remaining choices by injectivity. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). This works equally for the final group $\Theta$.

2. **The action.** Both $\rho_Cg$ and $\rho_{C^g}$ lie in $C^g$. Thus $k_C(g)\in R$, and cancellation on the common image gives

   $$
                  k_C(gh)=k_C(g)k_{C^g}(h).
   $$

   Move the marker $C$ to $C^g$ and a letter $(C,w)$ to $(C^g,w^{k_C(g)})$. This is a right action. Evaluate the needed permutations of $\Omega$ by constructive membership in $R$. All coordinates depend only on the chosen parent multiset and fixed data.

3. **The recorded object.** The exponent $x\rho_C^{-1}$ belongs to $R$. Multiplication on the left by $J$ leaves the tuple set unchanged. For two injections over $C$, equality of the tuple sets is equivalent to

   $$
                (x\rho_C^{-1})(y\rho_C^{-1})^{-1}=xy^{-1}\in J .
   $$

   Different parents have different markers. Finally

   $$
               (x\rho_C^{-1})k_C(g)=xg\rho_{C^g}^{-1}
   $$

   gives equivariance. In particular any representative of the original record can be used since $\Theta\le J$. $\blacksquare$

---

<a id="14_attachments/2_records::lem::descent"></a>`lem::descent` << [def::records](#14_attachments/2_records::def::records), [def::parents](#14_attachments/2_records::def::parents), [14_attachments/1_marks::def::mark](1_marks.md#14_attachments/1_marks::def::mark), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Descending from a product of symmetric groups).**
Fix $q\ge d$ and for each type an ordered partition of its positions into $\Theta$-invariant blocks of size at most $q$. Start with $R_0$ the product of the full symmetric groups of these blocks. Suppose that whenever $\Theta<R\le R_0$, a mark for $\Theta<R$ can be constructed from the fixed group data in $(Q_q N)^{O(1)}$ bit operations. Then the full answer for the records can be computed within the same bound.

**Proof.**

1. **First parents.** Process the types in fixed name order. Work in the full target stabilizer of the types already chosen, using [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) at every choice. Empty injections are fixed. For one remaining type put $R=R_0$. The subset

   $$
           \{(B,x(i)): B\text{ a block},\ i\in B\}
   $$

   specifies $Rx$ exactly, since each block can be permuted freely. Choose this multiset of subsets with block names fixed by [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families), consolidating counts as in [tuples](#14_attachments/2_records::lem::tuples). Apply the witness to all original records and keep the full stabilizer $K$ on the cover. This initializes [parents](#14_attachments/2_records::def::parents).

2. **A strict step.** If $R>\Theta$, take the supplied mark and compute $J=\operatorname{Stab}_R(Z)$. For this calculation use [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families) on the tuples encoded as position-tagged subsets, conjugating its target stabilizer back by its witness. The group $R$ is in $\widehat\Gamma_q$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). We have $\Theta\le J<R$.

   Apply [coordinates](#14_attachments/2_records::lem::coordinates) and choose the resulting multiset under $K$ by [tuples](#14_attachments/2_records::lem::tuples). Move the original records by the witness, recompute the $J$-parents from them and retain the full target stabilizer. Injectivity makes the moved $J$-parents a canonical multiset. Their projection to the $R$-parents is determined by them, so no stabilizing maps have been lost. Set $R=J$.

3. **Termination and size.** Every strict step at least halves the order, hence there are at most $\log(s!)$ such steps for this type. At $R=\Theta$ the parents are precisely the records. The complete stabilizer permits all further choices and the witnesses compose. Before each call normalize group presentations by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The action on each new domain is computed from the original action restricted to the current subgroup. In particular no previous alphabet or tuple list becomes part of the next mark input.

   The number of occupied parents never exceeds the original list length. The groups on positions stay on $s$ points and the group acting on the records stays on the original cover. Construct each mark afresh. All auxiliary domains at one stage are polynomial in its size and $N$. There is a fixed number of nested calls per stage, and the stages and types contribute only a polynomial factor by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). This proves the claimed uniform bit bound. $\blacksquare$

---

<a id="14_attachments/2_records::thm::bounded"></a>`thm::bounded` << [def::records](#14_attachments/2_records::def::records), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Simultaneous canonization of short injections).**
Let $H\in\widehat\Gamma_d$ be given on a permutation cover. If every record has at most $d$ positions, an arbitrary multiset of typed injections has a deterministic full answer in $(Q_dN)^{O(1)}$ bit operations. There is no restriction on overlaps or multiplicities.

**Proof.**

For each nonempty position set take one block and start with $S_s$. Apply [separate](1_marks.md#14_attachments/1_marks::thm::separate) with trivial prescribed kernel subgroup at each strict step. Since $s\le d$, [descent](#14_attachments/2_records::lem::descent) applies with $q=d$. The empty position set needs no step. $\blacksquare$
