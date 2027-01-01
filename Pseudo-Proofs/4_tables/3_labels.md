---
namespace: 4_tables/3_labels
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - 1_records.md
---

# Sparse sets of labels

A row name may range over a large set of injections even though only a few names occur in the input. The set of names present can move. We use restriction and subdivision of labels as in the table analysis of [YCL_6](../references.md#references::ref::YCL_6), and prove the selection and transporter rules for a single input.

<a id="4_tables/3_labels::def::labels"></a>`def::labels` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Definition (Restricted labels with records).**
Fix $P\le H$ and an explicit surjection $\pi:P\twoheadrightarrow Q\le\operatorname{Sym}(E)$ on an ordered set $E$. Fix disjoint sets $A,C\subseteq E$ and a group $\bar M\le Q$ preserving $A,C$ individually. Write $\Delta=A\cup C$. For a $\bar M$-invariant $B\subseteq\Delta$ and $\gamma\in Q$ use the label

$$
             L_B(\gamma)=\{(m\gamma)|_B:m\in\bar M\}.
$$

A label is a set of injections with prescribed domain $B$. Store $\gamma$ and the fixed group data. The input $X$ is an unordered set of $t$ distinct labels $L_\Delta(\gamma)$, each with one record in $H$. The restrictions $L_C(\gamma)$ are equal **within this input**. The common restriction itself is moving data. Call $A$ the active set.

For $g\in P$, postcompose each injection by $\pi(g)$ and multiply each record on the right by $g$. The resulting labels are $L_\Delta(\gamma\pi(g))$. The parameters $P,\pi,Q,\bar M,A,C$ are unchanged. The goal is a canonical set in this orbit and the full transporter in $P$. The ordering on such objects is obtained by sorting their labels and contents in fixed coordinates.

---

<a id="4_tables/3_labels::lem::restriction"></a>`lem::restriction` << [def::labels](#4_tables/3_labels::def::labels), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table)

**Lemma (A label is a record).**
Two labels on $B$ are either disjoint or equal. Writing $Q_{(B)}$ for the pointwise stabilizer, the condition for equality and a record for the label are

$$
 \begin{aligned}
      L_B(\gamma)=L_B(\delta)
      &\quad\Longleftrightarrow\quad
         \gamma\delta^{-1}\in\bar M Q_{(B)},\\
      L_B(\gamma)&\quad\longleftrightarrow\quad
         U_B\widetilde\gamma,\qquad
         U_B=\pi^{-1}(\bar M Q_{(B)}),\qquad \pi(\widetilde\gamma)=\gamma .
 \end{aligned}
$$

The second line denotes a record with the fixed type of this label. Restriction, comparison and right translation of labels take polynomial work in the group and domain descriptions.

**Proof.**

If $(m\gamma)|_B=(n\delta)|_B$ for some $m,n\in\bar M$, then $m\gamma\delta^{-1}n^{-1}\in Q_{(B)}$. Since $\bar M$ normalizes $Q_{(B)}$, this gives the condition in the first line. Conversely, write $\gamma=u m\delta$ with $u\in Q_{(B)}$ and $m\in\bar M$. For every $n\in\bar M$,

$$
                  (n\gamma)|_B=(n u m\delta)|_B=(n m\delta)|_B,
$$

since $n$ preserves $B$. This proves equality of the sets of maps and the asserted disjointness. The condition is exactly equality of the displayed right cosets. Every representative reconstructs the same label, and postcomposition is right multiplication on the coset. To restrict, keep a representative and change the domain. To compute $U_B$, form a pointwise stabilizer in $Q$, adjoin $\bar M$ and take the full preimage. These operations and fixed coset encodings use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). No list of injections is required. $\blacksquare$

---

<a id="4_tables/3_labels::lem::grouping"></a>`lem::grouping` << [def::labels](#4_tables/3_labels::def::labels), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table)

**Lemma (Intransitive active set).**
Suppose $t\ge2$ and $A=A_1\sqcup A_2$ is a fixed partition into two nonempty $\bar M$-invariant sets. Group the labels by restriction to $B=C\cup A_1$. The problem reduces to one problem on each group with active and common sets $A_2,B$, followed by one problem on the groups with active and common sets $A_1,C$. All use the same $P,\pi,Q,\bar M$. The last transporter is exactly the original transporter to the decoded target.

**Proof.**

Let $X_r$ be the subcollection with restriction $r$ to $B$. Restrictions are computed by [restriction](#4_tables/3_labels::lem::restriction). For $g\in P$,

$$
                       (X^g)_{r^g}=(X_r)^g.
$$

Each lower problem uses the **entire** $P$ and the original full labels. Its nonempty output determines its own common restriction. Given its canonical image $Y_r=X_r^{h_r}$ and $S_r=P_{Y_r}$, encode $X_r$ by

$$
                  \bigl(\operatorname{code}(Y_r,S_r),\,S_r h_r^{-1}\bigr).
$$

This is [encode](1_records.md#4_tables/1_records::lem::encode) applied to an object whose name can already be read from it. There is no need to enumerate the orbit of $r$. Return $Y_r$ in the common entrance dictionary before assigning a type, as in [dictionaries](1_records.md#4_tables/1_records::lem::dictionaries).

In the upper problem the labels are the distinct $r$, which agree on $C$, and the records are the displayed encodings. This assignment is equivariant by the restriction identity and the translation rule for records. It is injective since every group can be decoded and their union recovers the input. A witness for the upper canonical image acting on $X$ gives its unique decoded target. Equivariance and injectivity identify the full transporters. Only one computation is used per lower group, regardless of later moves of its record. $\blacksquare$

---

<a id="4_tables/3_labels::lem::fragments"></a>`lem::fragments` << [def::labels](#4_tables/3_labels::def::labels), [4_tables/1_records::def::operations](1_records.md#4_tables/1_records::def::operations)

**Lemma (Subdivision at a transitive active set).**
Suppose $t\ge2$, $|A|\ge2$ and $\bar M$ acts transitively on $A$. Let $L=\bar M^\Delta$ be the induced group, choose a fixed proper subgroup $L'<L$ and let $\bar M'$ be its full preimage in $\bar M$. Set

$$
                I=[L:L'],\qquad J=[L^C:(L')^C].
$$

The problem reduces to $J$ problems with the same $A,C$ and $\bar M'$ in place of $\bar M$, each with $tI/J$ labels. Preparing them requires at most $2t$ operations on one record in addition to listing the $I$ cosets and polynomial work in the expanded arrays. The solutions give the full parent transporter.

**Proof.**

**Subdivision.** For each right coset $L'\tau$ in $L$, choose a lift $\widetilde\tau\in\bar M$ of its representative. The parent label $L_\Delta(\gamma)$ is partitioned into the labels for $\bar M'$ with representatives $\widetilde\tau\gamma$. Indeed restriction to $\Delta$ identifies the choices in $\bar M$ with $L$, and distinct restrictions remain distinct after postcomposition by $\gamma$. Changing the representative of the parent permutes the parts. Call these new labels fragments. No fragment occurs for two distinct parents by [restriction](#4_tables/3_labels::lem::restriction).

Let $K=\ker(L\to L^C)$. Restriction to $C$ gives $J=[L:L'K]$ possibilities, each attained by $[L'K:L']=I/J$ fragments of any parent. The family $\mathcal R(X)$ of possible restrictions is the same for every parent. In fact it is the decomposition of the original common set of injections on $C$ into orbits under precomposition by $(L')^C$. In particular, every parent occurs for every $r\in\mathcal R(X)$.

**Contents.** For each $r$ take *all* fragments with that restriction. Attach to each the pair consisting of its complete parent label and the original parent record. Encode the parent label by [restriction](#4_tables/3_labels::lem::restriction), then apply [ordered](1_records.md#4_tables/1_records::lem::ordered) and [encode](1_records.md#4_tables/1_records::lem::encode) under $P$ to the pair. This costs at most two operations per parent, and its record is reused for all the fragments. Its label component moves. The procedure for encoding a pair is fixed for the whole family.

Denote the resulting set by $F_r(X)$. Let $D$ decode the attached pairs and discard repetitions. Postcomposition commutes with the precomposition used in subdivision, so

$$
 \begin{aligned}
        \mathcal R(X^g)&=\mathcal R(X)^g,\\
               F_r(X)^g&=F_{r^g}(X^g),\\
              D(F_r(X))&=X .
 \end{aligned}
$$

The last equality uses $I/J\ge1$. These are identities on the actual records, with local dictionary indices restored.

**Selection.** Use one and the same canonical procedure on all $F_r(X)$, with $r$ as moving data. Let its target be $Y_r$ and its transporter $T_r$. Choose

$$
                    X^*=\min_{r\in\mathcal R(X)} D(Y_r).
$$

Every candidate is an actual translate of $X$. The preceding identities show that an input translation merely reindexes the orbits of the fragment sets. Thus $X^*$ is constant on the parent orbit.

**All maps.** Choose any branch giving $X^*$ and let $Y$ be its complete fragment target. It is nonempty and has one common restriction $s$ on $C$. Since $Y$ is an actual translate from that branch, $Y=F_s(X^*)$. The precise formula is

$$
                       T_P(X,X^*)=\bigcup_{r:\,Y_r=Y} T_r .
$$

An element on the right succeeds by decoding. If $X^g=X^*$, put $r=s^{g^{-1}}$. Then $r\in\mathcal R(X)$ and $F_r(X)^g=Y$. Since $Y$ is already the output of the same canonical procedure on that orbit, $Y_r=Y$ and $g\in T_r$. This proves the formula without identifying two different fragment targets merely because their decodings agree.

For compression take any $h$ in the union. If $T_r=h_r S_r$, the target stabilizer is generated by the $h^{-1}h_r$ and the generators of the $S_r$ for the indicated branches. Indeed the union left multiplied by $h^{-1}$ is precisely this stabilizer. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) on the original cover. $\blacksquare$

---

<a id="4_tables/3_labels::def::rule"></a>`def::rule` << [def::labels](#4_tables/3_labels::def::labels)

**Definition (Subdivision rule and weight).**
A rule depends only on the fixed data at a label problem. When $A$ is intransitive with at least two points it gives the two invariant parts for [grouping](#4_tables/3_labels::lem::grouping). When $A$ is transitive with at least two points it supplies $L'$ and the cosets with lifts for [fragments](#4_tables/3_labels::lem::fragments). Require that these choices take polynomial work in the current explicit descriptions and, in the transitive case, $I$.

For nonempty $A$, a weight $w\ge0$ is admissible if it does not increase at either kind of child of a grouping, and at subdivision every child has weight at most $w-\log I$. The fixed data in a child are represented on the same group covers and on subsets of the same domain.

---

<a id="4_tables/3_labels::prop::sparse"></a>`prop::sparse` << [def::labels](#4_tables/3_labels::def::labels), [def::rule](#4_tables/3_labels::def::rule), [4_tables/1_records::def::operations](1_records.md#4_tables/1_records::def::operations), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Reduction and count for sparse labels).**
Assume a subdivision rule with admissible weight. Allow the operation on one record for the indicated subgroups of $H$, and a procedure for a table on all of $E$ under $P$ through the row action $\pi$, with full transporters. Then the label problem has a deterministic reduction to these two operations. If the entrance values satisfy $a=|A|\ge1$ and $t\ge1$, the total number of label problems visited, including the entrance, is at most

$$
                         B(w,a,t)=2^{4w}(2a-1)t^3 .
$$

At any visit the number of labels, even if all fragments of that visit are present at once, is at most $2^w t$ in terms of the entrance values. At each visit there is at most one full-domain table call and $O(2^w t+|E|+1)$ operations on one record. The other work at a visit and the lengths passed to these operations are polynomial in $N+2^w t$ for the original explicit size $N$.

**Proof.**

**Terminals.** For $t=0$ return the empty set and $P$. For $t=1$ encode the label by [restriction](#4_tables/3_labels::lem::restriction) and use [ordered](1_records.md#4_tables/1_records::lem::ordered) on the label and the content. If $A$ is empty, agreement on $C=\Delta$ permits at most one label. These rules also cover the cases excluded from the displayed count.

If $A=\{a_0\}$, the group $\bar M$ fixes $a_0$. All injections of a given label agree there. This value, together with the common restriction on $C$, determines the entire label, since every injection on $C$ in that restriction extends by the same value at $a_0$. Hence distinct labels give distinct points $a_0^\gamma$. At each such point put a record encoding the complete label and its content as an ordered pair, using [encode](1_records.md#4_tables/1_records::lem::encode). At unused points put a distinct dummy type with subgroup $H$.

This one-record table on $E$ is equivariant for $P$ and injective. The table answer therefore gives both the canonical set and all its maps. At most two operations per occupied point are needed before that call.

**Recursion.** At a nonterminal visit apply [grouping](#4_tables/3_labels::lem::grouping) or [fragments](#4_tables/3_labels::lem::fragments) according to the action on the active set. Grouping strictly reduces the size of that set in every child. Subdivision retains its size but reduces the weight by at least one. Thus the recursion terminates, and the two lemmas and the terminal rules prove correctness inductively.

**Counting.** For a grouping with active sizes $a_1,a_2$ write $t_i$ for the lower group sizes and $h$ for their count. Since $\sum_i t_i=t$, both $\sum_i t_i^3$ and $h^3$ are at most $t^3$. The sum of all child bounds is at most

$$
          2^{4w}\left((2a_2-1)\sum_i t_i^3+(2a_1-1)h^3\right)
          \le 2^{4w}(2a-2)t^3 .
$$

This leaves at least one visit for the parent. At subdivision the sum of the child bounds is at most

$$
        J\,2^{4(w-\log I)}(2a-1)(tI/J)^3
                       =\frac{B(w,a,t)}{I J^2}.
$$

Here $I\ge2$, and $a,t\ge2$, so the parent visit also fits. At a terminal with $a,t\ge1$ the bound is at least one. This proves the count by induction.

Along an edge the product of the current number of labels and two to the current weight cannot increase. In a subdivision, even before allocating labels to children, the factor $I$ for the total number of fragments is at most two to the current weight. This proves the simultaneous size bound.

**Work and representations.** Compute induced actions by restriction, and represent every label by the coset in [restriction](#4_tables/3_labels::lem::restriction). In a subdivision the $J$ classes are found by comparing these cosets on $C$. In a grouping each returned lower target is the image of a subarray retained by the parent. For a subdivision restore the complete fragment targets in the dictionary of the parent before testing their equality.

The representation argument of [dictionaries](1_records.md#4_tables/1_records::lem::dictionaries) thus keeps each type at a visit to a fixed polynomial in the original cover and the bounded number of entries. Each frame of the recursion needs the current parameters, arrays and inverse dictionaries, with no expanded histories.

The count of new record operations follows from the pair constructions and the terminal cases. Traversal, sorting and all other operations are polynomial in the asserted size. $\blacksquare$
