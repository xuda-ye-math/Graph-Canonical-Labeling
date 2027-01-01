---
namespace: 15_topological/2_closure
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../13_refinement/2_moments.md
  - ../13_refinement/3_history.md
  - 1_cores.md
---

# Numbering the vertices of a closure

Refinement determines a set of singletons. It need not specify their relative order. We adapt the history in [history](../13_refinement/3_history.md#13_refinement/3_history::def::history) to a movable set of seeds and a final partition that need only be partly discrete, as required in the closure method of [Ganz_topological](../references.md#references::ref::Ganz_topological).

<a id="15_topological/2_closure::def::covariance"></a>`def::covariance` << [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [15_topological/1_cores::def::closure](1_cores.md#15_topological/1_cores::def::closure)

**Definition (Covariant families of numberings).**
A numbering of a set $A$ is a bijection $\alpha:A\to I$ to an ordered interval of size $|A|$. A numbering family is $\alpha H$ for a group $H\le\operatorname{Sym}(I)$. Fix which isomorphisms $f$ of the data are to be respected. They must send $A$ onto its counterpart $A'$. The families are covariant if for every such $f$ the target intervals agree and

$$
                          \alpha H=(f|_A)\alpha' H'.
$$

This implies $H=H'$ by taking all differences of numberings in target coordinates. Conversely for equal groups it suffices that the two displayed representatives differ on the right by a group element. An individual numbering need not be invariant. A group of allowed numberings can be larger than the induced automorphism group.

---

<a id="15_topological/2_closure::lem::subset"></a>`lem::subset` << [def::covariance](#15_topological/2_closure::def::covariance), [13_refinement/2_moments::def::family](../13_refinement/2_moments.md#13_refinement/2_moments::def::family), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Numbering a distinguished subset).**
Suppose a covariant family $\alpha H$ on $A$ has $H\in\widehat\Gamma_t$ and $Y\subseteq A$ is carried to the corresponding subset by all specified isomorphisms. In $(Q_tN)^{O(1)}$ bit operations one can obtain a covariant family on $Y$ by selecting its target set and restricting to it. The target group remains in $\widehat\Gamma_t$.

**Proof.**

Choose the single subset $Y^\alpha$ by [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families), move $\alpha$ by the witness and retain the full set stabilizer of the answer in $H$. Corresponding subsets started in one orbit, so they reach the same subset. Two maps giving this subset differ on the right by an element of that stabilizer by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). Restrict to the subset, order it by the ambient order and take the permutation image there by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). This preserves the family identity and the group bound by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Any old point fixed by the group that belongs to the chosen subset stays fixed in the induced action. $\blacksquare$

---

<a id="15_topological/2_closure::def::layer"></a>`def::layer` << [def::covariance](#15_topological/2_closure::def::covariance), [15_topological/1_cores::def::closure](1_cores.md#15_topological/1_cores::def::closure), [13_refinement/3_history::def::history](../13_refinement/3_history.md#13_refinement/3_history::def::history)

**Definition (Numbering the current classes).**
A state consists of the actual partition at the current stage of a closure and a covariant family $\beta K$ numbering its classes. Corresponding states have the same ordered class sizes in their numbered positions. The group $K$ preserves sizes. Each initial seed occupies a singleton position. As the process proceeds, a singleton has exactly one child, even when other classes change.

Keep the parent maps between successive numbered layers. Seed positions thus have distinguished descendants as a set. The action at each layer must project along the parent maps to an allowed action on the preceding layer. This keeps track of all previous singleton restrictions. As usual we normalize the generating lists of the groups on the ordered positions.

---

<a id="15_topological/2_closure::lem::initial"></a>`lem::initial` << [def::layer](#15_topological/2_closure::def::layer), [15_topological/1_cores::def::closure](1_cores.md#15_topological/1_cores::def::closure), [def::covariance](#15_topological/2_closure::def::covariance), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Starting with movable seeds).**
Let the given seed family be covariant under all isomorphisms under consideration, with target group in $\widehat\Gamma_t$. In $(Q_tN)^{O(1)}$ bit operations we can initialize the state with a group in $\widehat\Gamma_t$ inducing only allowed actions on the seed positions.

**Proof.**

Use the seed positions first. Choose the original color string on them as a family of colored singletons by [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families). Move the seed numbering by the witness and retain the full stabilizer in the given seed group. For the nonseeds use one position per nonempty initial color class in color order. Extend the group trivially there.

All seed classes have size one, and any other size is attached to a fixed color. The chosen string agrees for corresponding inputs by covariance. The induced bijection on the seed positions after the choice lies in the retained group by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). The remaining positions correspond identically. The subgroup bound follows by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). $\blacksquare$

---

<a id="15_topological/2_closure::lem::round"></a>`lem::round` << [def::layer](#15_topological/2_closure::def::layer), [15_topological/1_cores::def::closure](1_cores.md#15_topological/1_cores::def::closure), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A change of partition).**
Given a state with group $K\in\widehat\Gamma_t$, one proper refinement round or simultaneous split gives another such state in $(Q_tN)^{O(1)}$ bit operations.

**Proof.**

1. **Refinement.** Use the construction of [round](../13_refinement/3_history.md#13_refinement/3_history::lem::round) with additional arc colors. For each new class $C$ with old parent position $i_C$ and old position set $I$, form the subset

   $$
    \{(0,i_C),(1,|C|)\}
       \ \cup\
       \{(2,j,\ell,a_C(j,\ell)):j\in I,\ \ell\in\mathcal P\}.
   $$

   The palette $\mathcal P$ is the ordered set of pairs of opposite arc colors occurring on oriented edges of the graph used in the closure. The number $a_C(j,\ell)$ counts neighbors of any member of $C$ in position $j$ with that ordered color pair. Include zero counts. Only $i_C$ and $j$ move. The parent and the counts distinguish all children. For pair closure the graph used here is complete.

   An isomorphism between corresponding inputs carries the row family to the other one up to $K$, by covariance on the parents. Choose the family by [families](../13_refinement/2_moments.md#13_refinement/2_moments::thm::families) and move the old numbering by the witness. Sort the selected rows and number their actual classes accordingly. The retained group acts on these rows by lookup. Take this action as the new group. It preserves the sizes and projects to the previous group by the parent tags. After the two selections the bijection on parents belongs to the common stabilizer, and distinctness forces exactly its induced bijection on the children. This proves covariance.

2. **Splitting.** As in [children](../13_refinement/3_history.md#13_refinement/3_history::lem::children), replace a position of size $a$ with $2\le a\le t$ by an interval of $a$ singletons and every other position by one successor. Use the parent order to arrange the intervals. Number the singletons in each interval arbitrarily. Lift each old generator by equal offsets in corresponding intervals and adjoin the independent full symmetric groups inside the split intervals.

   Every lift of an allowed parent permutation differs from the equal-offset lift by these internal permutations. This absorbs arbitrary choices of order and gives covariance. The extension kernel is a product of symmetric groups of degrees at most $t$.

In both cases the new group is in $\widehat\Gamma_t$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Representatives can change within the old numbering family before adding the new layer. Project the change to all earlier layers by the recorded parent maps. The counts, colors and domains have polynomial length in the explicit graph data. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to take images and compress on the new positions. $\blacksquare$

---

<a id="15_topological/2_closure::prop::closure"></a>`prop::closure` << [def::covariance](#15_topological/2_closure::def::covariance), [def::layer](#15_topological/2_closure::def::layer), [15_topological/1_cores::def::closure](1_cores.md#15_topological/1_cores::def::closure), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Partial closure with an allowed seed action).**
For either closure, a covariant family on the seeds with group in $\widehat\Gamma_t$ extends to a covariant numbering family on the closure with group in $\widehat\Gamma_t$. The restrictions of the output numberings to the seeds belong to the given family after identifying the initial seed positions with their singleton descendants. The cost is $(Q_tN)^{O(1)}$ bit operations.

**Proof.**

Start by [initial](#15_topological/2_closure::lem::initial) and apply [round](#15_topological/2_closure::lem::round) at each proper change. Corresponding inputs undergo the same operations. A round making no change can be omitted, as only covariance and the size constraints are needed. At joint stability take the invariant set of positions of size one. Restrict the numbering and group to them, taking the permutation image and using the inherited order. The positions of the original seeds have unique descendants and all intervening actions respect the parent maps. Thus the restrictions have the stated property. In particular a seed fixed by the initial group has a fixed descendant.

There are at most as many changes as vertices. Each state uses at most that many positions, and the orders and generating lists are computed on those positions afresh by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). By [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) the exponent of $Q_tN$ is independent of the number of changes. $\blacksquare$

---

<a id="15_topological/2_closure::prop::trials"></a>`prop::trials` << [def::covariance](#15_topological/2_closure::def::covariance), [15_topological/1_cores::def::piece](1_cores.md#15_topological/1_cores::def::piece), [15_topological/1_cores::def::rule](1_cores.md#15_topological/1_cores::def::rule), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (A family on the core for each trial).**
In a successful piece, for each $v\in B_X$ we can construct a numbering family $\alpha_v H_v$ on $D$ with $H_v\in\widehat\Gamma_t$ fixing the position of $v$. A marked isomorphism $f:(P,S)\to(P',S')$ sends the trials bijectively to the trials of the other piece, with

$$
                      \alpha_v H_v=(f|_D)\alpha'_{v^f}H'_{v^f}.
$$

The cost per trial is $(Q_tN)^{O(1)}$ bit operations. No child labeling is needed.

**Proof.**

By [forest](1_cores.md#15_topological/1_cores::lem::forest) the isomorphism preserves all the sets in the rule. On $W$ use [closure](#15_topological/2_closure::prop::closure) for the pair coloring and the single seed $v$ in its unique position. Since $v\in B_X$, the closure contains $X$. Apply [subset](#15_topological/2_closure::lem::subset) to $X$. The position of $v$ remains fixed. This family is covariant for all isomorphisms of pieces carrying the trial vertex to its counterpart.

On $S$ allow every numbering, taking $\operatorname{Sym}(S)$ in target coordinates. This is permitted since $|S|\le t$. Use consecutive intervals for $S$ and $X$ in that order, with the product group. These sets are disjoint. The product belongs to $\widehat\Gamma_t$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Apply [closure](#15_topological/2_closure::prop::closure) once more to the ordinary closure of $S\cup X$ in $P$. This gives the asserted family and preserves the fixed position of $v$. $\blacksquare$
