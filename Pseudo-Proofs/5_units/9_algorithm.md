---
namespace: 5_units/9_algorithm
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - 1_system.md
  - 8_layers.md
---

# Exact canonical images on a small permutation domain

A probe can simplify the vector space and lose some constraints. A continuation uses the original vector space with all its constraints, but only one subgroup coset. We keep these two operations separate both in the proof of correctness and in the time bound.

<a id="5_units/9_algorithm::lem::exact_search"></a>`lem::exact_search` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (From strict restrictions to an exact image).**

The reduction of [normalized_answer](8_layers.md#5_units/8_layers::prop::normalized_answer) gives a terminating deterministic algorithm for the exact vector task on arbitrary $H\le S_s$, including all the requests permitted by [probes](1_system.md#5_units/1_system::def::probes). The canonical target is constant on each orbit for the fixed action data. The algorithm recovers all its labels.

**Proof.**

As in [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart), a proper coset is used by moving the input to the common target subgroup. Use the ordered letter set for fixed presentations of subgroups and cosets and reduced bases for linear spaces. All group choices can be made from fixed data by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). Evaluate lifts of chosen generator words by straight-line programs.

In ordinary vector problems two choices differing by a scalar have the same action on unit classes. If needed choose the scalar representative of a lift by scaling its first nonzero entry to one. For a normalizing system given by whole unit cosets use [pure](1_system.md#5_units/1_system::lem::pure). An inherited forest, all fixed action coordinates and the conversion for a row are the same for inputs compared under the same subgroup.

At zero dimension or zero vector return the zero vector and all labels. At the trivial group use the pure representative. Otherwise apply [forest](1_system.md#5_units/1_system::lem::forest) and let $K$ be the resulting normalized subgroup. Take all **left** cosets $gK$ of $K$ in $H$. On each move $x$ first by $g$ and solve under the same $K$. If $K=H$ go directly to the normalized calculation, without an identity split. On a translated row requiring conversion, move the row first and convert on $K$ with common data, using [decode](1_system.md#5_units/1_system::lem::decode) to recover the actual row class.

On a normalized nontrivial instance invoke [normalized_answer](8_layers.md#5_units/8_layers::prop::normalized_answer). A same-group restriction probe of smaller charged dimension calls only that restriction procedure and returns the restriction to its caller. All other probes are solved exactly. If a probe on fewer letters needs a restriction and is known nonfull, the full transporter to an exact canonical class is a strict restriction. In fact its target is fixed and its transporter is proper by nonfullness, with covariance by the action law.

On a full answer at the enclosing exact problem take the pure representative and all labels. On a strict restriction $C(x)=gL$ continue **once** on the enclosing original instance, moving $x$ by $g$ and using $L$ with its inherited lifts. Keep the original field, dimension and coefficient algebras of that instance, even if the restriction was obtained at the end of a long chain of decreasing dimensions. Use the returned target and multiply the returned labels by $g$ on the left.

Every subgroup submitted on the same letters, including $L$, inherits the current forest as a cut. An unchanged normalized group keeps its normalization. Only a drop in the number of letters starts a fresh forest. Between calls, local row conversions terminate and do not trigger a repeated normalization of the same group.

The lexicographic measure consisting of the number of letters, the group order and the positive dimension charged over the initial field strictly decreases at every nonlocal descent. Enumerated nonidentity splits and continuations decrease the group order on the same letters. Same-group requests decrease the charged dimension. The local loops in [normalized_answer](8_layers.md#5_units/8_layers::prop::normalized_answer) terminate, so induction on this measure is valid.

We verify the exact answers in that induction. For a continuation, a movement by $h$ of the input changes $C(x)$ to $h^{-1}gL$. Hence $L$ is unchanged and the two moved inputs sent to the continuation are in the same $L$-orbit of unit classes. Their fixed subgroup data agree. By induction the targets coincide. Let $g_*\in gL$ be one attaining label. Any other label $k$ attaining the same unit class satisfies $[x]^{kg_*^{-1}}=[x]$. Covariance implies

$$
                        (kg_*^{-1})C(x)=C(x).
$$

Thus $k\in gL$. The one continuation gives the full set, including any kernel of the action.

For a coset split compare the actual targets in the original coordinates, taking their pure representatives. A movement of the input by $h$ pairs the branch $gK$ at the moved input with $hgK$ at the old one. The branch inputs are equivalent for $K$. If a branch can reach the selected minimum, its preliminary input is in the same $K$-orbit as that minimum.

It must return that minimum, since the same canonical procedure on $K$ was applied in the branch that produced it. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to combine **all** tied branches. This also works after row conversion because [decode](1_system.md#5_units/1_system::lem::decode) gives the canonical original class and all its labels on each branch.

The union so obtained is a coset since it is a transporter for an action. Given one label $w$ in it, right multiply the union by $w^{-1}$ and generate the resulting source subgroup using each branch subgroup and its translated representative. Compression on the original letters keeps its kernel. Finally, recover units for any attaining label by the specified-label test of [pure](1_system.md#5_units/1_system::lem::pure) in the original vector problem. $\blacksquare$

---

<a id="5_units/9_algorithm::lem::visits"></a>`lem::visits` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (Number of visits).**

Let $s_0,m_0\ge1$ be the initial degree and dimension and $F_0$ the initial field. Fix $c$ for all probe bounds. The exact search visits at most $2^{O(s_0)}m_0^{O(1)}$ instances including restriction calls. The charged dimension over $F_0$ at every positive-dimensional visit is at most

$$
                          M_*=m_0 2^{4cs_0}.
$$

**Proof.**

Use the tree count of [YCL_13](../references.md#references::ref::YCL_13) with the following organization of the single-input search. Keep one child per enumerated coset at each nonidentity normalization. Contract a chain of the single smaller restriction calls into its enclosing calculation. At its end attach the probes requiring exact answers and the possible original continuation as **siblings**.

The continuation retains the dimension at the start of the chain. The bounds for all probes remain valid relative to that dimension, since the intervening dimensions could only decrease. In particular no intermediate restriction gets a continuation of its own.

Write $s_j$ for the letter counts where fresh forests start along a path, including $s_0$. Write $b_e$ for the parameter on an edge to an exact probe on unchanged letters. The letter sets of the new forests have size at most three quarters of the previous size. Relative extension degrees multiply along the path. For a visit with field $F$ and dimension $m$ this gives

$$
         \sum_j s_j\le4s_0,\qquad
         1\le m[F:F_0]
             \le \frac{m_0 2^{c\sum_j s_j}}{\prod_e b_e^{1/16}}
             \le M_*.
$$

Consequently $\sum_e\log b_e\le16\log M_*$. A contracted chain has length at most $M_*$ by strict decrease of a positive integer. A translated row request admitting positive dimension can charge a locally answered terminal branch as dimension one over the caller's field. Requests for which no positive dimension fits are local, including at most $2^{O(s)}$ normalized translates each, and can be handled entirely at the caller.

On any fixed set of $s_j$ letters the strict subgroup chain has at most $10s_j$ inclusions by the mass bound of [YCL_4](../references.md#references::ref::YCL_4). Hence at most $40s_0$ strict continuations and nonidentity normalization steps occur on the path in total. By [forest](1_system.md#5_units/1_system::lem::forest) the logarithms of all the enumerated indices sum to $O(s_0)$, regardless of the indices at cuts. Since $b_e\ge2$, there are at most $16\log M_*$ exact probe edges on unchanged letters. There are at most $4s_0$ degree drops. Thus the contracted depth is $O(s_0+\log M_*)$.

Give the root weight one. Divide weight equally among children at each normalization. At a node with probes and a continuation, give half the weight to the continuation and half to the probes. If only one kind is present give it the whole weight. Divide the probe weight equally among the probes. The logarithm of the reciprocal leaf weight is bounded by the contracted depth plus

$$
             O\left(\sum_j s_j\right)+c\sum_e\log b_e+c\sum_j s_j .
$$

The first term pays for normalizations. The next two pay for actual probe branching on unchanged and decreased degrees. In particular a continuation edge costs at most one bit even when its siblings are numerous. The leaf weights sum to one. Thus at most $2^{O(s_0+\log M_*)}$ leaves occur. Multiply by one plus the depth, then by $1+M_*$ to restore the contracted chains. This proves the claimed count. $\blacksquare$

---

<a id="5_units/9_algorithm::thm::small"></a>`thm::small` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra)

**Theorem (Canonical vector with two unit corrections).**

Let $H\le S_s$ act projectively on an explicit finite-dimensional space over a finite field $F$. Let $A,B$ be unital endomorphism algebras commuting elementwise with one another and with the lifts. There is a deterministic algorithm of bit cost $2^{O(s)}N^{O(1)}$ selecting an actual vector $x^*$ in

$$
                       \{x\rho(h)ab:h\in H,\ a\in A^\times,\ b\in B^\times\}
$$

constant throughout that orbit. It returns the entire coset of labels taking $x$ to the unit class of $x^*$ and one realizing triple. For any such label and any specified lift the units can be recovered. No faithfulness of the matrix action is required.

**Proof.**

Correctness and termination follow from [exact_search](#5_units/9_algorithm::lem::exact_search). For the bit bound use [visits](#5_units/9_algorithm::lem::visits), treating trivial groups, zero dimensions and the empty letter set directly. At extension steps use fresh coordinates over the prime field as in [YCL_13](../references.md#references::ref::YCL_13).

In particular a basis for an extension over the old field times the old prime-field basis gives fresh structure constants by multiplication. One may return to a power basis in polynomial time in the absolute degree and characteristic. The absolute degree is at most $M_*$ times the starting one by the charged dimension bound. The characteristic never changes.

At a recursive call transmit the vector and algebra bases in the actual charged space, at most $m^2$ matrices per algebra in dimension $m$. Use compressed generators on the current letters with one lift matrix each and a forest of linear size. The fixed-coordinate constructions of [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and [pure](1_system.md#5_units/1_system::lem::pure) prevent arbitrary generator witnesses from becoming extra inputs to canonical choices.

Word circuits can be evaluated before passing the matrices. Return the target vector, a compressed coset and the requested witness. Keep the larger tensor, operator and row representations, basis changes and recovery data at the caller. When a row is converted only after normalization, that conversion is local on each translate and it is the converted space which is sent. In particular the more general row request does not expose the internal space of one conversion to the following one.

Thus every ordinary input and reply has bit length polynomial in $M_*,s_0$ and the original data with an absolute exponent. The polynomial dependence is never iterated on the length of a parent's temporary spaces. The local work per visit, including coset operations and witness recovery, is $2^{O(s_0)}N^{O(1)}$ in the initial data since $m_0\le N$. Summing over the visits gives the claimed bound. $\blacksquare$

---

<a id="5_units/9_algorithm::cor::small_span"></a>`cor::small_span` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra)

**Corollary (A subspace with a common unit).**

Let $H\le S_s$ have a projective right action on an explicit finite-dimensional $F$-space $V$, and let $C\le\operatorname{End}_F(V)$ be a unital algebra commuting with all lifts. For a subspace $U\le V$ write $[U]_C=\{Uc:c\in C^\times\}$. In deterministic $2^{O(s)}N^{O(1)}$ bit operations one can choose an actual subspace $U^0$ constant on the orbit of $U$ under all labels and common units, return $h,c$ with $U\rho(h)c=U^0$ and return the full coset

$$
                        \{k\in H:[U\rho(k)]_C=[U^0]_C\}.
$$

One can recover a common unit for any specified successful label and lift.

**Proof.**

If the rank is zero, return the zero space, the whole group and identity witnesses. Otherwise let $X$ be any row basis of rank $r$. Apply [small](#5_units/9_algorithm::thm::small) to the single vector $X$ in the space of $r$ by $\dim_F V$ matrices, with action

$$
                     X\longmapsto L X\rho(h)c,\qquad
               L\in\operatorname{GL}_r(F),\quad c\in C^\times .
$$

Left multiplication uses the opposite full matrix algebra and right multiplication uses $C$. They commute with one another and with the lift on the rows. The left units absorb any initial change of row basis. The returned matrix has rank $r$, and its row space $U^0$ is constant on the stated orbit.

Equality of the row spaces at a fixed label with one common $c$ is equivalent to the matrix equation for some $L$. Therefore the entire vector label set and the unit witnesses give exactly the requested answer. The dimension $r\dim_F V$ is used only once at this entrance to the vector algorithm, preserving the bit bound. $\blacksquare$
