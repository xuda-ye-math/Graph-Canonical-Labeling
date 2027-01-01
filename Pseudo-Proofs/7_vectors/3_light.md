---
namespace: 7_vectors/3_light
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/2_bimodules.md
  - ../3_algebra/4_separation.md
  - ../4_tables/7_local.md
  - ../5_units/9_algorithm.md
  - 1_batches.md
  - 2_records.md
---

# Cyclic subspaces at moving positions

In a mixed action, a local group may have many more elements than there are positions. We use its order when solving a problem inside a batch. The number of times we recurse on the complement will depend much more mildly on this order. No restriction on composition factors or on the coefficient algebra beyond [mixed](1_batches.md#7_vectors/1_batches::def::mixed) is imposed.

<a id="7_vectors/3_light::def::width"></a>`def::width` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Widths and budget).**
At the initial $k$ positions define

$$
 \begin{aligned}
     a_i&=\max(1,\lceil\ell_i\rceil),\qquad h(a)=1+\lfloor\log a\rfloor,\\
     \omega&=\sum_i h(a_i),\qquad a_{\max}=\max(\{1\}\cup\{a_i:1\le i\le k\}).
 \end{aligned}
$$

Use the budget $u=\max(5,k,a_{\max}^3)$ and set $\lambda=\lceil\log(u+2)\rceil$, $t_0=\max(a_{\max},\lambda^2)$. Then $t_0^3=O(u)$ since $\lambda^6=O(u)$. These are the order widths of [YCL_7](../references.md#references::ref::YCL_7). Keep $u,\lambda,t_0$ unchanged on every complement. Retained positions keep their original local groups, even if the actual subgroup has shrunk. The size $N$ includes the parameters.

---

<a id="7_vectors/3_light::lem::family"></a>`lem::family` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [def::width](#7_vectors/3_light::def::width)

**Lemma (Batch family covering small supports).**
At a nonempty node with $D\le u$ current positions choose a nonempty complete class $E=\{i:a_i=a\}$ in a fixed order. Put

$$
        b=\max(1,\lfloor u/a\rfloor),\qquad f=\min(b,|E|).
$$

Take the first $f$ members $F_0$ of $E$ and use all distinct sets

$$
               B=F_0^g\cup I,\qquad
               g\in H,\qquad 1\le |I|\le t_0
$$

with $I$ chosen among the current positions. These batches are invariant as a family and cover every nonempty support of size at most $t_0$. They satisfy

$$
 \begin{aligned}
       \log|\mathcal B|&=O\bigl(fh(a)+t_0\lambda\bigr),\\
       |B|&\le f+t_0,\qquad
       \sum_{i\in B}\ell_i\le ba+t_0^2=O(u).
 \end{aligned}
$$

**Proof.**

The group preserves widths. Taking all translates and all $I$ gives invariance, and any desired support can itself be used for $I$. When $f<b$ we use the whole class and there is just one translate. Otherwise $f=b$ and $b\ge u/(2a)$. Therefore

$$
              |F_0^H|\le\binom ub
                      \le(\mathrm e u/b)^b\le(2\mathrm e a)^b .
$$

Here $\mathrm e$ is the base of the natural logarithm. Padding a list of at most $t_0$ positions by an extra symbol gives at most $(u+1)^{t_0}$ choices. These bounds give the logarithmic count and allow construction by generator traversal and explicit unions. The $f$ seed positions contribute at most $ba$ to the sum of local logarithms, the extras at most $t_0^2$. Here $a\le u$ and $ba\le u$. $\blacksquare$

---

<a id="7_vectors/3_light::lem::span_choice"></a>`lem::span_choice` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/2_records::def::batch_tasks](2_records.md#7_vectors/2_records::def::batch_tasks), [def::width](#7_vectors/3_light::def::width)

**Lemma (One first target before recursion).**
For the preceding batches, the first task for either $R=Q_B$ or $R=M_B$ has a solution using $2^{O(u)}N^{O(1)}$ bit operations at the node. It makes no complementary calls.

**Proof.**

Let $R^\circ$ consist of the elements of $R$ having identity local arrows at all positions. This condition defines a subgroup by the arrow product law. Its permutation action on the names in $B$ is faithful. For $g,g'\in R$, the arrow of $g^{-1}g'$ at $i^g$ is $g_i^{-1}g'_i$. Hence

$$
       gR^\circ=g'R^\circ\quad\Longleftrightarrow\quad
               g_i=g'_i\text{ for every source }i,
       \qquad [R:R^\circ]\le 2^{\sum_{i\in B}\ell_i}.
$$

Traverse the left cosets by multiplying on the **left** by generators, with these source arrays as equality keys. For an edge $gR^\circ\mapsto sgR^\circ=g'R^\circ$ store $(g')^{-1}sg$. Such elements generate the stabilizer $R^\circ$ of the initial coset by the Schreier argument. This works without assuming that $R^\circ$ is normal.

In a branch $gR^\circ$ first move the span by $\rho(g)$. Use [small_span](../5_units/9_algorithm.md#5_units/9_algorithm::cor::small_span) on the induced projective action of $R^\circ$ on $V$, given its faithful presentation on $|B|$ letters and the commuting algebra $C$. It returns a fixed subspace, a unit witness and all tags carrying the input into the target unit orbit.

The unit corrections on the right commute with group lifts and absorb their scalars. In each branch normalize the chosen subspace under the units by [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) and append that unit to the witness. The successful labels are unchanged by [normalize](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::normalize).

Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to compare these targets in fixed coordinates and recover all successful labels in $R$. A correction for any specified winning label can also be recovered by [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces).

By [family](#7_vectors/3_light::lem::family) the number of cosets is $2^{O(u)}$ and the small-domain exponent per call is $O(|B|)=O(u)$. Combine all of these results into **one** target, witness and transporter before asking for any tests on the complement. $\blacksquare$

---

<a id="7_vectors/3_light::def::probes"></a>`def::probes` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [def::width](#7_vectors/3_light::def::width)

**Definition (Position tests).**
Use the point bound of [YCL_4](../references.md#references::ref::YCL_4) and the tests of [YCL_6](../references.md#references::ref::YCL_6). For $s\ge1$ put

$$
                  \kappa(s)=12\cdot4096(1+\lfloor\log s\rfloor)^3+1 .
$$

On a batch $B$ take all ordered pairs $q=(I,J_0)$ of disjoint subsets of $B$ with

$$
       1\le |I|\le t_0+1,\qquad
                      |J_0|\le\kappa(|B|).
$$

Combine the initial nonempty subset of $B$ of size at most $t_0$ with the one extra trivial fixation. Remove any resulting overlap from the name conditions. Conversely a set of size $t_0+1$ splits into a set of size $t_0$ and one extra point. Thus the family of subgroups is unchanged. Names move by the permutation of positions. In $P=P(U)$ let $L_q$ fix each point of $I$ trivially and each name in $J_0$ pointwise, imposing no further condition on the local arrows at $J_0$. This gives $L_q\le P_q$. Conjugation preserves both kinds of fixation, as required in [tests](1_batches.md#7_vectors/1_batches::def::tests).

---

<a id="7_vectors/3_light::lem::test_cost"></a>`lem::test_cost` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [def::width](#7_vectors/3_light::def::width), [def::probes](#7_vectors/3_light::def::probes), [7_vectors/2_records::def::batch_tasks](2_records.md#7_vectors/2_records::def::batch_tasks)

**Lemma (Cost of the position tests).**
Both the number of names and every $[P:L_q]$ are at most $2^{O(t_0^2)}$. The test subgroups and the corresponding joint constraints in the batch tasks can be computed in time polynomial in the explicit data and this bound.

**Proof.**

Pad the two sets by ordered lists. Their total available length is $t_0+1+\kappa(|B|)$, with at most $u+1$ symbols. Trivial fixation costs at most $u2^{t_0}$ per position in index, by fixing the identity point of the regular fiber or the letter itself. A name alone costs at most $u$. Thus the logarithms in both counts are at most

$$
                  O\bigl((t_0+1)(\lambda+t_0)
                       +\kappa(|B|)\lambda\bigr)=O(t_0^2).
$$

First obtain $J_q$ in the joint group by traversing the orbit of the ordered pair of sets. This preserves each set setwise. Compute $L_q$ in $P$ and $N_q$ in $J_q$ by successive point stabilizations using [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). In $J_q$ from [test_row](2_records.md#7_vectors/2_records::lem::test_row) use exactly these conditions on its batch projection while keeping the group elements on the full domain. In particular no arbitrary subgroup intersection is used. $\blacksquare$

---

<a id="7_vectors/3_light::lem::small_support"></a>`lem::small_support` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row), [def::width](#7_vectors/3_light::def::width), [def::probes](#7_vectors/3_light::def::probes)

**Lemma (Exactness for small supports).**
Use the family of [family](#7_vectors/3_light::lem::family) and the position tests. Let $x'$ be the vector after a witness for the outer table and $S$ the stabilizer of the target table. The subgroup

$$
       K_{t_0}(S)=
       \left\langle Z\le S: Z=[Z,Z],\
                  |\operatorname{supp}(Z)|\le t_0\right\rangle
$$

is normal in $S$ and fixes $x'C$. For $D\ge1$ current positions, one can construct it and a solvable subgroup $R\le S$ satisfying

$$
                       [S:K_{t_0}(S)R]\le 2^{245D}
$$

in time $2^{O(D)}N^{O(1)}$ on the starting domains.

**Proof.**

A nontrivial perfect subgroup $Z$ in this definition has nonempty support because the action on regular fibers and letters is faithful. Choose a batch $B$ containing its support. Every element fixes the complement trivially. On each cut letter set its batch sign is trivial, since the sign is a homomorphism from a perfect group to an abelian group. Thus $Z\le M_B$, even when a short complement has been frozen.

Read $P,A,s,D_*$ on $U_B(x')$. By [support](2_records.md#7_vectors/2_records::lem::support) we have $Z\le P$ and $s(Z)\subseteq D_*^\times$. Fix $I_0=\operatorname{supp}(Z)$ and let $L\le P$ fix its positions trivially, including their local arrows. Disjoint supports make $L$ commute with $Z$. Use all $L_q$ with $I_0\subseteq I$, including $L$ itself.

For a surjection $\phi:D\to T$ from $D\le L$ to a nonabelian simple group, let $D_1$ be the kernel of the name action in $D$. If $\phi(D_1)=1$, the cubic point bound of [YCL_4](../references.md#references::ref::YCL_4) on the name image gives a set $J_0$ of at most $\kappa(|B|)$ names with proper stabilizer image. Use $I=I_0$ and omit the names already in $I_0$ from $J_0$.

Otherwise $\phi(D_1)=T$. The group $D_1$ lies in the product of local arrow groups. Its quotient map factors through some position $i$, since if all the projection kernels had full image then their iterated commutator would also have full image, yet would lie in their trivial intersection. An element of $D$ fixing $i$ trivially has commutators with $D_1$ in this kernel. Its image centralizes $T$ and so is trivial. Take $I=I_0\cup\{i\}$ and $J_0=\varnothing$. These are exactly the proper-image tests of [separate_units](../3_algebra/4_separation.md#3_algebra/4_separation::prop::separate_units).

The lift law holds by [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras). The support has size at most $t_0$, and the intersection defining $D_*$ includes every such test with point bound $\kappa(|B|)$. Thus [separate_units](../3_algebra/4_separation.md#3_algebra/4_separation::prop::separate_units) gives $s(Z)\subseteq A^\times$ with no semisimplicity assumption on $A$. By [support](2_records.md#7_vectors/2_records::lem::support) this fixes $x'C$.

The join is normal by conjugation of supports. For every subset $I$ of at most $t_0$ positions fix all outside fibers pointwise in $S$. Take its terminal derived subgroup. This group is perfect, supported on $I$ and contains every perfect subgroup supported there, by induction through the derived series. Generate $K_{t_0}(S)$ with these groups and compress after joins. There are at most $2^D$ subsets. Each calculation on the original regular domain is polynomial by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations).

Use the common solvable subgroup and residual index results of [YCL_6](../references.md#references::ref::YCL_6) on $S$, with trivial local groups at letters. Their requirements are $D\ge1$, $t_0\ge1$, $t_0\ge\log D$ and $t_0\ge\ell_i$ for every current position. All follow from [width](#7_vectors/3_light::def::width). They construct the asserted actual solvable subgroup and give the index bound. These choices can be made from $S$ and the fixed ambient data alone. $\blacksquare$

---

<a id="7_vectors/3_light::thm::light"></a>`thm::light` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [def::width](#7_vectors/3_light::def::width), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Theorem (Mixed canonical image for arbitrary listed groups).**
For the given mixed action, canonicalization of the cyclic subspace with all its labels costs

$$
                            2^{O(\omega+a_{\max}^3)}N^{O(1)}
$$

deterministic bit operations. In particular, given $v\ge\max(5,k)$ with $a_{\max}\le\lceil\log(v+2)\rceil^2$, the cost is $2^{O(\omega+v)}N^{O(1)}$. It works for every unital coefficient algebra commuting with the ambient lifts and makes no external requests.

**Proof.**

At a node return immediately for a zero object or no positions. Otherwise construct the batch family by [family](#7_vectors/3_light::lem::family) and apply [outer_table](2_records.md#7_vectors/2_records::prop::outer_table), with the first task solved by [span_choice](#7_vectors/3_light::lem::span_choice) and tests by [probes](#7_vectors/3_light::def::probes) and [test_cost](#7_vectors/3_light::lem::test_cost).

For the second task recurse on the retained complement. At least $B$ has been removed. Its coefficient algebra may have changed, but the required commutation and projective action hold by [lift_algebras](1_batches.md#7_vectors/1_batches::lem::lift_algebras) and [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions).

The bounds on retained widths have not increased. This defines the calculation by induction on the current number $D$ of positions. After solving the array use [small_support](#7_vectors/3_light::lem::small_support) and [recover](2_records.md#7_vectors/2_records::lem::recover) to obtain the exact image and all its labels.

We count recursive calls separately from local work. Each batch contributes at most $48^{|B|}$ branches, with at most $2^{O(t_0^2)}$ test names and as many test cosets per name. Write $n$ for the total number of children. The family bound, $|B|\le f+t_0$ and the call count in [outer_table](2_records.md#7_vectors/2_records::prop::outer_table) give

$$
                       n\le 2^{O(fh(a)+t_0^2)}.
$$

The enumerations in [span_choice](#7_vectors/3_light::lem::span_choice) contribute no factor to $n$. Every child removes a translate of the seed, consisting of $f$ positions of width $a$. Along any path these charged sets are disjoint. Hence $\sum fh(a)\le\omega$ for the initial widths.

When $f=b$ we have $f\ge u/(2t_0)$, so $t_0^2=O(f)$ because $t_0^3=O(u)$. When $f<b$ the whole width class disappears. This happens at most $t_0$ times on a path, contributing $O(t_0^3)=O(u)$ in total. Consequently the product of positive child counts along any path is at most $2^{O(\omega+u)}$. Dividing a unit mass equally among the children at each branch gives every leaf at least the reciprocal of this bound. The depth is at most $u$, so the total visits satisfy the same exponential estimate.

Outside its children a node takes $2^{O(u)}N^{O(1)}$ work. For this local bound one can use the crude estimate of $2^u$ distinct batches, each with $48^u$ or fewer sign branches. The seed orbit and the list of possible extra subsets each contain at most $2^u$ sets. Both tables use [local](../4_tables/7_local.md#4_tables/7_local::thm::local) with at most $u$ positions and maximum local order at most $2^{t_0}$. Their row data have length $2^{O(u)}N^{O(1)}$ by the test bounds and the compressed subgroup representations. Residual solvable calculations obey the same bound.

Along the recursion, keep the original field, a subspace of the initial $V$, restricted matrices and at most $(\dim_F V)^2$ basis matrices for the current coefficient algebra. The regular domains only lose positions. Recompute generator matrices on fixed bases and compress group answers on those domains. Prefix tables and temporary lists stay at the caller. These descriptions have a common polynomial bound in the initial $N$ by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts), independent of the depth. Multiply the visit bound by the local cost and use $k\le\omega$ and $u=\max(5,k,a_{\max}^3)$. The special case follows from $\lceil\log(v+2)\rceil^6=O(v)$. $\blacksquare$
