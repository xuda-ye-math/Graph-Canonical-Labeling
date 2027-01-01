---
namespace: 4_tables/4_simple
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - 1_records.md
  - 2_wreath.md
  - 3_labels.md
---

# A transitive simple group on the rows

Fix an ambient permutation quotient $H\in\widehat\Gamma_d$ and use the allowed requests of [short_request](2_wreath.md#4_tables/2_wreath::def::short_request). All row actions are explicit. A group acting on the records may be much larger than its row image. We will always multiply records in the original group.

<a id="4_tables/4_simple::def::simple"></a>`def::simple` << [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Definition (Simple row image and its models).**
Let $P\le H$ have row image a transitive nonabelian simple group $T$ on $\ell>1$ rows. Write $\pi:P\twoheadrightarrow T$ for the row map. Fix a reference row $o$ and set $V=T_o$. Identify the row $o^\gamma$ with $V\gamma$ for $\gamma\in T$, so each $p\in P$ acts by right multiplication by $\pi(p)$ on these cosets.

Write $\mu(T)$ for the least index of a proper subgroup. The natural alternating case means $T\simeq A_v$ for some $v\ge7$, irrespective of the given row action. Use its natural model on $v$ letters in this case, and a multiplication table for all other types. Choose the reference and all identifications deterministically from the fixed ordered action, independently of the records.

---

<a id="4_tables/4_simple::lem::models"></a>`lem::models` << [def::simple](#4_tables/4_simple::def::simple), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Cost of the models).**
One can construct the indicated model, the row map in its coordinates and the image of $V$ in local polynomial time. We have $\mu(T)\le d$, with $v=\mu(T)$ in the natural alternating case, and $|T|\le Q_d^{512}$ in the other case.

**Proof.**

By [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure), $T$ is a simple section in $\widehat\Gamma_d$. Its embedding in $S_d$ has a nontrivial point orbit, giving $\mu(T)\le d$. The simple group order estimate of [YCL_4](../references.md#references::ref::YCL_4) gives $\mu(A_v)=v$ for $v\ge5$ and, outside the stated natural family,

$$
                        \log |T|\le512\log^2\mu(T).
$$

The effective simple group construction of [YCL_4](../references.md#references::ref::YCL_4) applies to the given simple section. Its hypothesis on nonabelian composition factors follows from the stronger condition defining $\widehat\Gamma_d$. It identifies the type, obtains the action on the natural letters in the alternating case, and permits enumeration and multiplication in every other case. This includes $A_5,A_6$ in the enumeration case.

Use point stabilizers, generator images and lifts by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to identify $V$ and evaluate the maps in either direction. In the natural case the induced map on $T$ is faithful, so one can pass back from the natural letters to the original row permutations. In the other case the list of $|T|$ elements and its multiplication table have local polynomial length and their construction uses no requests. $\blacksquare$

---

<a id="4_tables/4_simple::lem::chain"></a>`lem::chain` << [def::simple](#4_tables/4_simple::def::simple), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Refining a coset tree).**
Outside the natural alternating case, there is an absolute integer $\beta\ge1$ such that $O(\ell^\beta)$ allowed requests of top degree at most $d^\beta$ and local polynomial work give the canonical table and full transporter.

**Proof.**

Use [models](#4_tables/4_simple::lem::models) and the coset chain refinement theorem of [YCL_6](../references.md#references::ref::YCL_6). Its input is the multiplication table of a nonabelian simple group outside the natural alternating family and a subgroup $V$ of index $\ell$. In polynomial time in the table size it produces, after removing repetitions, a chain

$$
         T=T_0>T_1>\cdots>T_f=B,\qquad B\le V,\qquad
         [T:B]\le\ell^\beta,\qquad
         [T_i:T_{i+1}]\le\mu(T)^\beta\le d^\beta .
$$

In the rooted tree of right cosets the parent of $T_{i+1}\gamma$ is $T_i\gamma$. The children of any parent have the indicated bounded count. The leaves map onto the old rows by $B\gamma\mapsto V\gamma$. Pull the old record back to every leaf over its row. This is an equivariant injection on tables, since the leaf projection is equivariant and onto. Multiple copies over a row remain consistent under every element of $P$.

Apply [layers](1_records.md#4_tables/1_records::lem::layers) to the tree. It has fewer than $2[T:B]$ nodes because the chain is strict. At a leaf use [one](2_wreath.md#4_tables/2_wreath::lem::one). At an internal reference use [short_table](2_wreath.md#4_tables/2_wreath::lem::short_table) on the child records, with the row action of the full node stabilizer. The remaining root record, if used separately, costs one request. Apply a returned witness to the original table. Its transporter is the same as for the chosen leaf table by injectivity. Only the tree nodes require requests. The subgroup and tree construction from the multiplication table uses local work alone. $\blacksquare$

---

<a id="4_tables/4_simple::lem::alternating"></a>`lem::alternating` << [def::simple](#4_tables/4_simple::def::simple), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [4_tables/3_labels::def::labels](3_labels.md#4_tables/3_labels::def::labels), [4_tables/3_labels::def::rule](3_labels.md#4_tables/3_labels::def::rule)

**Lemma (Natural alternating letters).**
For the natural alternating case there is an absolute integer $\alpha\ge1$ such that a canonical table and its full transporter require at most

$$
                      O\bigl((d+2)\ell^{15\alpha+5}\bigr)
$$

allowed requests of top degree at most $d$, in addition to local polynomial work.

**Proof.**

Write $E$ for the $v$ natural letters of [models](#4_tables/4_simple::lem::models). Apply the small-index support lemma of [YCL_6](../references.md#references::ref::YCL_6) to $V\le A_v$, $v\ge7$, $[A_v:V]=\ell$. It gives a $V$-invariant set $X\subseteq E$ with

$$
                      A_X\le V,\qquad |E\setminus X|\le\alpha(1+\log\ell).
$$

Here $A_X$ acts trivially outside $X$. The construction uses polynomially many operations in the natural degree with membership tests in $V$. Equivariance under relabeling implies $V$-invariance, since conjugation by members of $V$ preserves $V$. These tests can be done in the natural image.

Set $Q=T$ in its natural model, $\bar M=V$, $A=E\setminus X$ and $C=\varnothing$. Then $T_{(A)}=A_X\le V$. By [restriction](3_labels.md#4_tables/3_labels::lem::restriction), the labels $L_A(\gamma)$ are in bijection with the right cosets $V\gamma$. Attach the original record of the corresponding row. The resulting unordered set of $\ell$ labeled records is equivariant and determines the table. To construct it, take one transporter from $o$ to each original row. Choices within a coset are immaterial. Because $\ell>1$, the initial active set is nonempty.

At an intransitive step of [sparse](3_labels.md#4_tables/3_labels::prop::sparse), choose the active orbit containing the first active letter and its complement. At a transitive step on $a\ge2$ active letters, let $L'$ be the setwise stabilizer in $L=\bar M^\Delta$ of the first $\lfloor a/2\rfloor$ active letters. Transitivity gives $I=[L:L']\ge2$, and the subset orbit has size at most $2^a$. Traverse it to obtain the stabilizer and cosets by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index), lifting to $\bar M$ by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

Take $w$ equal to three times the largest current active orbit size. Grouping does not increase it. Every orbit after subdivision has size at most $\lceil a/2\rceil$, so the decrease in weight is at least

$$
                          3\lfloor a/2\rfloor\ge a\ge\log I .
$$

This is an admissible rule. Use [one](2_wreath.md#4_tables/2_wreath::lem::one) for the record operations and [short_table](2_wreath.md#4_tables/2_wreath::lem::short_table) on the entire letter set at a terminal with one active point. This last table has $v\le d$ rows, with dummy entries outside the occupied points. No subdivision traverses subsets of the entire letter set unless the active set itself has that size.

Initially $w\le3\alpha(1+\log\ell)$. The bound of [sparse](3_labels.md#4_tables/3_labels::prop::sparse) on visits and the simultaneous bound on labels are respectively

$$
 \begin{aligned}
     2^{4w}(2|A|-1)\ell^3 &= O\bigl(\ell^{12\alpha+4}\bigr),\\
                    2^w\ell &= O\bigl(\ell^{3\alpha+1}\bigr).
 \end{aligned}
$$

Here $1+\log\ell=O(\ell)$. At any visit the number of requests is at most a constant times $2^w\ell+d+1$, with $w$ at entrance. Multiplication gives the asserted estimate. The same bounds control local sizes and all the subset traversals. The full transporter is recovered by the sparse calculation and the initial bijection of names, including any kernel on the rows. $\blacksquare$

---

<a id="4_tables/4_simple::prop::normal_simple"></a>`prop::normal_simple` << [def::simple](#4_tables/4_simple::def::simple), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [4_tables/2_wreath::def::short_request](2_wreath.md#4_tables/2_wreath::def::short_request), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Proposition (One normal transitive simple subgroup).**
Let $G_1\le H$ act on $\ell>1$ rows, and suppose a transitive nonabelian simple normal subgroup $T$ of its row image $Y$ is given. For an absolute integer

$$
                        \gamma_0=\max(\beta,15\alpha+5)
$$

using the constants of [chain](#4_tables/4_simple::lem::chain) and [alternating](#4_tables/4_simple::lem::alternating), one can canonicalize the table with full transporter by at most $O((d+2)\ell^{\gamma_0})$ requests per left coset of the preimage of $T$. There are at most $3\ell\log d$ such cosets. Top degrees are at most $d^{\max(1,\beta)}$, and the total local work is polynomial in $Q_dN$.

**Proof.**

The kernel of conjugation on $T$ is $C_Y(T)$. The preimage of the inner automorphisms is $T C_Y(T)$. A centralizing element fixing a point fixes its whole $T$-orbit, hence is the identity on the row set. Thus $|C_Y(T)|\le\ell$. The outer automorphism bound in [YCL_4](../references.md#references::ref::YCL_4) gives $|\operatorname{Out}(T)|\le3\log\mu(T)$, and $\mu(T)\le d$ by [models](#4_tables/4_simple::lem::models). Consequently

$$
              [Y:T]\le |C_Y(T)|\,|\operatorname{Out}(T)|
                       \le3\ell\log d .
$$

Take $P$ to be the full preimage of $T$ in $G_1$. Obtain all left cosets $rP$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). Move the table by $r$, then use the same $P$-procedure in each branch. Now the row image is precisely $T$, so [chain](#4_tables/4_simple::lem::chain) or [alternating](#4_tables/4_simple::lem::alternating) applies. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to select the least image and recover the full transporter in $G_1$. In particular, the alternating calculation only has to realize the row action of $T$ itself on the natural letters. All the other actions on those rows were already applied by the representatives $r$. $\blacksquare$
