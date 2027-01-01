---
namespace: 15_topological/3_assembly
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../14_attachments/2_records.md
  - 1_cores.md
  - 2_closure.md
---

# Assembling the labeled pieces

Work at one fixed successful threshold $t$. Child interiors are disjoint, but their boundaries may overlap in the core. We first determine exactly what every child permits on its boundary. The criterion follows the matching argument of [YCZ_cores](../references.md#references::ref::YCZ_cores) and the single-input construction of [Ganz_topological](../references.md#references::ref::Ganz_topological).

<a id="15_topological/3_assembly::def::answer"></a>`def::answer` << [15_topological/1_cores::def::piece](1_cores.md#15_topological/1_cores::def::piece), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Definition (Answer for a piece).**
For a piece $(P,S)$ we require a labeled copy of $P$ on $[|V(P)|]$ with its boundary bit and all original colors, a labeling onto it and generators of $\operatorname{Aut}(P,S)$. This group preserves the boundary as a set. The copy must depend only on the marked isomorphism type and $t$. For a trial $v\in B_X$ use a second bit distinguishing $v$, and require the corresponding pointed answer. Compare copies by a fixed encoding of their order, adjacency, marks and colors.

Use original color names for comparison. If a local calculation uses ranks, restore the names before comparing copies or sending a type to the parent. Both orientations of each edge carry their own colors.

---

<a id="15_topological/3_assembly::def::attachment"></a>`def::attachment` << [def::answer](#15_topological/3_assembly::def::answer), [15_topological/1_cores::def::piece](1_cores.md#15_topological/1_cores::def::piece), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [14_attachments/2_records::def::records](../14_attachments/2_records.md#14_attachments/2_records::def::records)

**Definition (The record of a child).**
Suppose each child with interior $Z$ has an answer. Denote its canonical marked copy by $T$, its marked set by $S_T$, and the labeling by $\lambda_Z:P_Z\to T$. Write $s=|S_T|$ and let $\beta_T:[s]\to S_T$ be the increasing bijection in the labels of $T$. Define

$$
 \begin{aligned}
        \Theta_T&=\{\theta\in S_s:
                 \theta\beta_T=\beta_T a\text{ for some }a\in\operatorname{Aut}(T)\},\\
        y_Z&=\beta_T\lambda_Z^{-1}:[s]\longrightarrow U_Z\subseteq D,\\
        R_Z&=(T,\Theta_T y_Z).
 \end{aligned}
$$

Here $\operatorname{Aut}(T)$ includes the requirement to preserve the mark. The entire labeled copy is the type name. The record has $s\le t$ positions by the boundary test at the child. Use the multiset of these records on the core, with one occurrence for every child.

---

<a id="15_topological/3_assembly::lem::independence"></a>`lem::independence` << [def::attachment](#15_topological/3_assembly::def::attachment), [def::answer](#15_topological/3_assembly::def::answer), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (The boundary group and its lifts).**
The type, position group and record are independent of the child labeling onto its canonical copy. From the child answer we can compute $\Theta_T$, lift any of its elements to $\operatorname{Aut}(T)$ and generate the subgroup fixing $S_T$ pointwise, all in polynomial time.

**Proof.**

Conjugate the child group by $\lambda_Z$ to obtain $\operatorname{Aut}(T)$. Its action on the ordered marked set is a homomorphism to $S_s$ with image $\Theta_T$. The required operations are image, lift and kernel in [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Use the fixed generating list on $[s]$. Another labeling onto $T$ has the form $\lambda_Z a$ with $a\in\operatorname{Aut}(T)$. If $\theta\beta_T=\beta_T a$ then the new injection is $\theta^{-1}y_Z$, giving the same record. $\blacksquare$

---

<a id="15_topological/3_assembly::lem::extension"></a>`lem::extension` << [def::answer](#15_topological/3_assembly::def::answer), [def::attachment](#15_topological/3_assembly::def::attachment), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule)

**Lemma (Exact extension criterion).**
Consider two trial pieces with answers for their children. An isomorphism $f$ between the induced cores preserving the old boundary, trial vertex and original colors extends to an isomorphism of the pointed pieces if and only if postcomposition by $f$ matches their child multisets, including multiplicities.

**Proof.**

An extension respects the intrinsic cuts by [forest](1_cores.md#15_topological/1_cores::lem::forest). Thus it sends each child to one with the same marked copy $T$. For a matched pair $Z,Z'$ a child isomorphism has the form $\lambda_Z a\lambda_{Z'}^{-1}$ with $a\in\operatorname{Aut}(T)$. Its agreement with $f$ on the boundary is equivalent to

$$
                y_Z f=\theta y_{Z'},\qquad
                \theta\beta_T=\beta_T a .
$$

Indeed precomposing the child map by $y_Z$ gives $\beta_T a\lambda_{Z'}^{-1}$. This proves necessity.

Conversely, match the occurrences by equality of the transported records. For each pair solve the displayed equality for $\theta$ on the common image and lift it by [independence](#15_topological/3_assembly::lem::independence). Use $\lambda_Z a\lambda_{Z'}^{-1}$ on that child. All overlaps lie in $D$ and the maps there agree with $f$. Distinct interiors have no edges between them. Every neighbor of $Z$ in the core belongs to $U_Z$ and the matched map carries $U_Z$ onto $U_{Z'}$. These facts preserve adjacency, nonadjacency and every arc color. The child mark is local to the child, while the old boundary and trial vertex lie in $D$. The assembled map is an isomorphism. $\blacksquare$

---

<a id="15_topological/3_assembly::def::data"></a>`def::data` << [def::answer](#15_topological/3_assembly::def::answer), [def::attachment](#15_topological/3_assembly::def::attachment), [15_topological/2_closure::def::covariance](2_closure.md#15_topological/2_closure::def::covariance), [14_attachments/2_records::def::records](../14_attachments/2_records.md#14_attachments/2_records::def::records)

**Definition (All data of a trial).**
Take $\alpha_v H_v$ on $D$ as in [trials](2_closure.md#15_topological/2_closure::prop::trials). Write every record in the coordinates of $\alpha_v$ and include three disjoint kinds of records in one multiset.

- For each vertex of the core include a singleton of type given by its original color, its old boundary bit and its trial bit.
- For each orientation of each edge in the core include an ordered pair of type given by its arc color.
- For each child include $(T,\Theta_T y_Z\alpha_v)$.

The first two kinds use trivial position groups. For uncolored input use a single fixed color. All type names are compared in one fixed order. Let $\gamma:D\to[|D|]$ be the numbering after applying the witness of [bounded](../14_attachments/2_records.md#14_attachments/2_records::thm::bounded) under $H_v$, and let $K\le H_v$ be the returned target stabilizer.

---

<a id="15_topological/3_assembly::lem::trial"></a>`lem::trial` << [def::data](#15_topological/3_assembly::def::data), [def::answer](#15_topological/3_assembly::def::answer), [def::attachment](#15_topological/3_assembly::def::attachment), [15_topological/2_closure::def::covariance](2_closure.md#15_topological/2_closure::def::covariance)

**Lemma (One choice on the core).**
The selected multiset depends only on the pointed piece and $t$. In original coordinates $\gamma K\gamma^{-1}$ is precisely the image of the pointed automorphism group on $D$. From the selected multiset we obtain a canonical pointed copy and a labeling $F_v$ onto it extending $\gamma$.

**Proof.**

1. **A common action.** A pointed isomorphism sends child occurrences to child occurrences with the same types and transports their records by [extension](#15_topological/3_assembly::lem::extension). By [independence](#15_topological/3_assembly::lem::independence) this is independent of all child witnesses. The two numbering families correspond by [trials](2_closure.md#15_topological/2_closure::prop::trials), so the multisets in initial core coordinates are in one orbit of the same target group. Normalize the group on those coordinates by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The types and the subgroups on their ordered positions now agree exactly. Every record has at most $t$ positions, so [bounded](../14_attachments/2_records.md#14_attachments/2_records::thm::bounded) selects the same multiset.

2. **Exactness.** Every pointed automorphism induces a member of the allowed group in the coordinates of $\gamma$, by covariance. It preserves all three kinds of records, hence gives an element of $K$. Conversely for $k\in K$ the permutation $\gamma k\gamma^{-1}$ preserves the induced colored core and both bits by the first two kinds. By the third kind and [extension](#15_topological/3_assembly::lem::extension) it extends. These two inclusions prove the group equality.

3. **Decoding.** Put the core first. For each selected child record take its least injection $x$ by [coordinates](../14_attachments/2_records.md#14_attachments/2_records::lem::coordinates). Sort by $(T,x)$ and put the unmarked vertices of each $T$ in a fresh consecutive interval in their label order. Identify $\beta_T(i)$ with the core position $x(i)$. Keep the core bits and discard the child boundary bits. Equal records give identical copies on successive intervals with the same attachments. Their input order is immaterial.

   For the occurrence from $Z$, write $x=\theta y_Z\gamma$ and take a lift $a$ with $\theta\beta_T=\beta_T a$. Use $\lambda_Z a^{-1}$ before identifying the marked vertices. The equalities

   $$
               y_Z\lambda_Z a^{-1}=\theta^{-1}\beta_T,\qquad
               \theta^{-1}x=y_Z\gamma
   $$

   show that this map agrees with $\gamma$ on the boundary after identification. Thus the instructions realize an actual labeling $F_v$. Edges copied on overlaps agree since they are the images of the same core edges. This also proves the claim when the child list is empty. $\blacksquare$

---

<a id="15_topological/3_assembly::lem::kernel"></a>`lem::kernel` << [def::answer](#15_topological/3_assembly::def::answer), [def::attachment](#15_topological/3_assembly::def::attachment), [def::data](#15_topological/3_assembly::def::data)

**Lemma (The complete pointed group).**
One lift of each generator of $\gamma K\gamma^{-1}$, the individual child groups fixing their boundaries pointwise and exchanges of equal child records generate $\operatorname{Aut}(P,S)_v$. The additional calculations take polynomial time in the piece, child and group data.

**Proof.**

Use [trial](#15_topological/3_assembly::lem::trial) and the constructive part of [extension](#15_topological/3_assembly::lem::extension) for the lifts. It remains to generate the kernel of restriction to $D$. Such an element can permute only children with identical records in the original core coordinates. For each class of equal records exchange one chosen occurrence with each other occurrence in turn. For a transposition use the boundary-preserving identification furnished by [extension](#15_topological/3_assembly::lem::extension) with $f=1_D$ in one direction and its inverse in the other. Extend by the identity elsewhere.

These transpositions generate every permutation of that class. After correcting the child permutation, an element of the kernel acts separately on each child and fixes its boundary pointwise. Conversely all these actions can be extended independently by the identity. Obtain their generators by [independence](#15_topological/3_assembly::lem::independence) and conjugate back to the child vertices. This proves generation. All matching, lifting and group calculations are polynomial by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). In particular the possibly large permutation groups on repeated occurrences are introduced only after the selection. $\blacksquare$

---

<a id="15_topological/3_assembly::prop::piece"></a>`prop::piece` << [def::answer](#15_topological/3_assembly::def::answer), [def::data](#15_topological/3_assembly::def::data), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Forgetting the trial vertex).**
From the child answers and the successful cut we can compute the full answer for the marked piece in $(Q_tN)^{O(1)}$ bit operations. Here $N$ includes the explicit piece, threshold and child answers. The procedure makes no recursive calls on child pieces.

**Proof.**

For every $v\in B_X$ use [trials](2_closure.md#15_topological/2_closure::prop::trials), [trial](#15_topological/3_assembly::lem::trial) and [kernel](#15_topological/3_assembly::lem::kernel). Remove the trial bit from each output, retain the old mark and choose the least resulting labeled graph. The list before selection is preserved up to order by marked isomorphism, by [forest](1_cores.md#15_topological/1_cores::lem::forest). Use $F_v$ for any winning trial $v$.

Adjoin to its pointed group the maps $F_v F_w^{-1}$ for every winning $w$. Each is a marked automorphism since the unpointed labeled copies coincide. Conversely let $u$ be any marked automorphism. Then $w=v^u$ is a trial, and the two pointed inputs are isomorphic via $u$. The pointed outputs agree even at the distinguished position. Thus $w$ wins and

$$
              u F_wF_v^{-1}\in\operatorname{Aut}(P,S)_v,\qquad
              u=(uF_wF_v^{-1})(F_vF_w^{-1}).
$$

This proves completeness even if further ties occur only after removal of the bit. The argument does not require the trial set to be a single orbit.

Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to compress the resulting generating list on the original vertices. There are at most $|V(P)|$ trials. The position groups and the types come directly from the child answers, and the only group subject to the composition-factor bound in the core choice is $H_v$. By [bounded](../14_attachments/2_records.md#14_attachments/2_records::thm::bounded) and [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) the stated bound follows. $\blacksquare$
