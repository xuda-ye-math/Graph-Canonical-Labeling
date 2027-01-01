---
namespace: 14_attachments/3_orbits
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - 1_marks.md
  - 2_records.md
---

# Long injections with small position orbits

A record may have many positions even when the position group cannot move any one of them very far. Two copies of a single orbit suffice to find a mark. This gives an extension of [bounded](2_records.md#14_attachments/2_records::thm::bounded).

<a id="14_attachments/3_orbits::lem::prefix"></a>`lem::prefix` << [14_attachments/1_marks::def::mark](1_marks.md#14_attachments/1_marks::def::mark), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (First unequal projection).**
Suppose $\Theta<R\le\prod_{j=1}^l\operatorname{Sym}(O_j)$ on disjoint ordered blocks, each of size at most $k$. There is a deterministic construction of a mark for $\Theta<R$ with trivial prescribed subgroup in $(Q_{\max\{5,k\}}N)^{O(1)}$ bit operations.

**Proof.**

1. **Two copies of one block.** First replace the given blocks by the orbits of $R$, in order of their least positions. These orbits refine the given partition and have size at most $k$. Use $O_1,\ldots,O_l$ for this fixed list. Choose the first $j$ where the projections of $\Theta$ and $R$ to the first $j$ blocks differ. Write $a$ for restriction to the preceding blocks, $b$ for restriction to $O_j$, and $P=(a,b)(\Theta)$. Form

   $$
   \begin{aligned}
       L&=\{(r,c)\in R\times\operatorname{Sym}(O_j):(a(r),c)\in P\},\\
       p(r,c)&=r,\qquad \psi(r,c)=(b(r),c),\\
       U&=\psi(L),\qquad V=\psi(p^{-1}(\Theta)),\qquad D=\psi(\ker p).
   \end{aligned}
   $$

   This includes $j=1$ with the trivial preceding action. Since $a(\Theta)=a(R)$, the map $p$ is onto. Hence $D\trianglelefteq U$ and $D\le V$. Taking any lift of $r$ in $L$ and applying $\psi$ modulo $D$ gives a well-defined epimorphism $\pi:R\to U/D$.

2. **A proper subgroup.** We have

   $$
              \pi^{-1}(V/D)=\{r\in R:(a(r),b(r))\in P\}.
   $$

   Indeed put $a_0=a(r)$ and $b_0=b(r)$ and choose a lift $(r,c)$. If $(a_0,b_0)\in P$, replace $r$ by a member of $\Theta$ having that prefix and keep $c$. This gives $(b_0,c)\in V$.

   Conversely $\pi(r)\in V/D$ implies $(b_0,c)\in V$, since $D\le V$. Some $a'$ then satisfies $(a',c),(a',b_0)\in P$. Together with $(a_0,c)\in P$ this gives

   $$
                   (a_0,c)(a',c)^{-1}(a',b_0)=(a_0,b_0)\in P.
   $$

   The displayed inverse image contains $\Theta$ and is proper by choice of $j$. Thus $V<U$.

3. **A letter action.** The groups $U,V,D$ act on two copies of $O_j$. Apply [separate](1_marks.md#14_attachments/1_marks::thm::separate) to $D\le V<U$. Its letter action factors through $U/D$, so it pulls back along $\pi$ even if its kernel strictly contains $D$. Surjectivity makes the stabilizer of the pulled-back mark proper, and it contains $\Theta$.

   Find the first unequal projections by orders. For generators of $R$ lift $a(r)$ to $\theta\in\Theta$ and take $c=b(\theta)$. Adjoin generators for $\ker p=\{1\}\times b(\Theta\cap\ker a)$. These generate $L$ because they generate the image under $p$ and its kernel. For $p^{-1}(\Theta)$ use $(\theta,b(\theta))$ for generators of $\Theta$ and the same kernel. All operations use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Applying the letter action to each chosen lift gives the desired generator action on $R$. Finally $Q_{\max\{5,2k\}}\le Q_{\max\{5,k\}}^{O(1)}$. $\blacksquare$

---

<a id="14_attachments/3_orbits::thm::orbits"></a>`thm::orbits` << [14_attachments/2_records::def::records](2_records.md#14_attachments/2_records::def::records), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Cost in terms of the largest position orbit).**
Let $H\in\widehat\Gamma_d$ act on the target of the injections. Let $k$ be the largest orbit length of the groups $\Theta_\tau$ on their own positions, taking $k=0$ if there are no positions. A multiset of typed injections admits a deterministic full answer in

$$
                         (Q_{\max\{d,k\}} N)^{O(1)}
$$

bit operations. The number of positions in each injection is unrestricted.

**Proof.**

Use the orbits of $\Theta_\tau$ in order of their least elements as the initial blocks in [descent](2_records.md#14_attachments/2_records::lem::descent). All subsequent position groups there lie inside the product on these blocks. The construction in [prefix](#14_attachments/3_orbits::lem::prefix) supplies the required mark at every strict step. $\blacksquare$

---

<a id="14_attachments/3_orbits::cor::labelings"></a>`cor::labelings` << [14_attachments/2_records::def::records](2_records.md#14_attachments/2_records::def::records), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Full labeling cosets).**
For a multiset of typed records on $m$ points in which all injections are bijections, the group acting on the target may be the full symmetric group $S_m$. A canonical multiset, a labeling and generators of its full automorphism group can be computed in $(Q_{\max\{5,k\}}N)^{O(1)}$ bit operations, with $k$ the largest position orbit length.

**Proof.**

The empty multiset allows all labelings. Otherwise take the least occurring type and abbreviate its group to $\Theta$. For each distinct record $\Theta x$ of this type use $x^{-1}$ as the initial labeling of the common ground set onto $[m]$. Exactly the labelings in $x^{-1}\Theta$ send this record to $\Theta$. On that branch use [orbits](#14_attachments/3_orbits::thm::orbits) on the whole multiset with group $\Theta$ acting on $[m]$. Its action embeds in a product of symmetric groups of degrees at most $k$, so [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) permits parameter $\max\{5,k\}$.

Changing a representative affects the normalized input only by $\Theta$. Relabeling the ground set permutes the trials up to the same action. Choose the least resulting multiset. It contains the record $\Theta$ of the chosen type. Any labeling reaching it must send some tried record to this occurrence. The corresponding normalized input has the winning output in its orbit and therefore the same canonical image. Thus all labelings onto the winning multiset are exactly the union of the winning branch answers.

Write a winning answer as $A_i t_i$ in source coordinates, conjugating the returned group if necessary. Fix a winner $t$. Right multiplication of the whole union by $t^{-1}$ gives the source automorphism group. It is generated by the $A_i$ and the maps $t_i t^{-1}$, since each such generator lies in the translated union and the subgroup they generate contains every translated coset. The number of trials is at most the explicit list length. $\blacksquare$

---

<a id="14_attachments/3_orbits::rem::comparison"></a>`rem::comparison` << [14_attachments/2_records::def::records](2_records.md#14_attachments/2_records::def::records)

**Remark (Parameters of the two actions).**
For a set of full labeling cosets with a single common position group, inversion of the maps gives the convention of [Wiebking](../references.md#references::ref::Wiebking). In this case [labelings](#14_attachments/3_orbits::cor::labelings) replaces the factor $2^{O(k)}$ by $2^{O(\log^2(k+2))}$. For partial injections, [orbits](#14_attachments/3_orbits::thm::orbits) charges for both $d$ and $k$. The result of [Ganz_topological](../references.md#references::ref::Ganz_topological) allows arbitrary position groups with a bound $N^{O(\log d)}$.
