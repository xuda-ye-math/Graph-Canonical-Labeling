---
namespace: 2_groups/2_quotients
imports:
  - ../1_model/2_machine.md
---

# Permutation quotients and fixed-target algorithms

A quotient can have much smaller composition factors than its permutation cover. Keep both the cover and its denominator explicit throughout a calculation.

<a id="2_groups/2_quotients::def::section"></a>`def::section` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Covers, sections and supplied actions).**
A permutation presentation of $H$ consists of $L\le S_v$ and $R\trianglelefteq L$ given by generators with $H=L/R$ and projection $\pi$. A section of $H$ is a quotient $U/B$ with $B\trianglelefteq U\le H$. Lift $U,B$ to their full preimages in $L$ to present the section. Elements are given by lifts, subgroups by full preimages and a coset by a subgroup and one representative. A faithful permutation presentation has $R=1$.

A supplied action or homomorphism is given by the images of the generators. The images must satisfy the relations and kill the denominator in the target action. At a change of generators, evaluate their expressions in the previous generators. Use the actual image for an action on a smaller set. A section has fixed data only after fixing the ordered cover, denominator, coordinates and the maps used to describe it.

---

<a id="2_groups/2_quotients::def::factors"></a>`def::factors` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Restricted composition factors).**
Write $\widehat\Gamma_d$ for the class of finite groups all of whose composition factors embed in $S_d$, including the cyclic factors. We use $d\ge5$. Thus a prime dividing the order of a member is at most $d$. A chief series of $H$ is a series of normal subgroups of $H$ whose consecutive quotients are minimal nontrivial normal subgroups in the corresponding quotients of $H$.

---

<a id="2_groups/2_quotients::lem::closure"></a>`lem::closure` << [def::section](#2_groups/2_quotients::def::section), [def::factors](#2_groups/2_quotients::def::factors)

**Lemma (Sections and products).**
The class $\widehat\Gamma_d$ is closed under sections, extensions and finite direct products. In particular if $H,W$ are members and $W$ acts on $q$ letters, then $H^q\rtimes W$ for the coordinate permutation action is a member, also when $q>d$.

**Proof.**

Every nontrivial simple section $T$ of $S_d$ is an image of a subgroup $Y\le S_d$ of least possible order among such subgroups. The stabilizer in $Y$ of a moved point has proper image in $T$ by minimality. This image has index at most $d$. The coset action of $T$ is nontrivial, hence faithful by simplicity.

Intersect a composition series of $H$ with a subgroup. The consecutive factors embed in the old factors. Refining the resulting series gives simple sections of $S_d$ and hence the required embeddings. A quotient retains a sublist of the factors, and in an extension the two lists concatenate. This proves the remaining assertions. $\blacksquare$

---

<a id="2_groups/2_quotients::lem::presentation"></a>`lem::presentation` << [def::section](#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Computing with a fixed cover).**
On a cover of degree $v$, one can deterministically perform membership, order, point orbit, pointwise stabilizer and constructive membership computations in polynomial time. There is an encoding of every subgroup on this cover by at most $(v+1)^2$ permutations depending only on that subgroup and the point order. Cosets also have fixed encodings. One can compute images, kernels, lifts of elements in the image and full preimages of subgroups and cosets *within the image* for homomorphisms between permutation presentations.

**Proof.**

Use the stabilizer chain and straight-line programs of [YCL_3](../references.md#references::ref::YCL_3). A straight-line program keeps one copy of each instruction, allowing an earlier value to be reused. Thus new generators can be evaluated also in supplied actions without expanding words.

At level $i$ of the chain of a subgroup of $S_v$, fix the preceding points. For each feasible image of point $i$ take the least permutation giving it, prescribing each later image greedily in order. With a prefix fixed the next feasible images form a point orbit transported by one solution of the prefix. Update the solution by a point transporter and use the next pointwise stabilizer. The same procedure in a supplied coset gives its least member.

At each level any group element fixing the prefix can have its next image canceled by multiplying by the inverse of the selected representative on the right. The remaining element fixes one more point. This proves generation with at most $v^2$ choices when $v>0$. The empty chain denotes the trivial group. Apply this encoding to full preimages on the cover, including the denominator in any subgroup preimage. A representative for a coset is chosen from its full lifted coset.

For a homomorphism $L/R\to M/S$, use the paired generators on disjoint copies of the covers together with $R\times1$ and $1\times S$. Projection onto the second cover presents the image. Its pointwise stabilizer there projects onto the full preimage of the kernel on the first cover. Lifting by constructive membership in the second projection gives a first coordinate for each desired element. Lift the given subgroup generators and adjoin the whole kernel. Lift a coset representative in the same way. An arbitrary subgroup of the codomain first requires intersection with the image. $\blacksquare$

---

<a id="2_groups/2_quotients::lem::bounded_index"></a>`lem::bounded_index` << [def::section](#2_groups/2_quotients::def::section)

**Lemma (Recovering a subgroup of bounded index).**
If $U\le H$ has index $b$ and a membership test, its generators and representatives for all $rU$ can be found with a polynomial in $b$ and the presentation size many elementary group operations and membership tests. When generators of $U$ are supplied, the traversal needs polynomial work in the presentation size per coset. For an action on an object given by explicit coordinates, orbit traversal and stabilizer recovery have the same bound in terms of the orbit size and the cost of evaluating and comparing objects.

**Proof.**

Use a symmetric generating list and traverse from $U$ by left multiplication, testing $rU=r'U$ by $r^{-1}r'\in U$. Record $r'^{-1}s r$ whenever $s r U=r'U$, with identity as representative of $U$. These elements lie in $U$. Following any word that returns to $U$ writes it as a product of the recorded elements by canceling consecutive representatives. This proves generation. The analogous right traversal uses the inverses of the representatives.

If generators of $U$ are given, use the least member of the lifted coset as a key in an ordered dictionary. The key length and $\log b$ are polynomial in the presentation size, so all generator steps from one coset take polynomial work in that size. For an explicit orbit use equality of images to test the corresponding cosets. Include the denominator on lifting and compress by [presentation](#2_groups/2_quotients::lem::presentation). $\blacksquare$

---

<a id="2_groups/2_quotients::prop::operations"></a>`prop::operations` << [def::section](#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Structural calculations on a permutation quotient).**
For arbitrary denominator the following operations take deterministic polynomial time in the size of the presentation and the supplied actions.

- Compute chief and composition series, the solvable radical, a Sylow subgroup for a specified prime and the normalizer of a Sylow subgroup of a normal subgroup.
- Find a minimal nontrivial normal subgroup of the ambient group inside a specified nontrivial normal subgroup. When the radical is trivial, list all minimal normal subgroups and their simple direct factors.
- Compute the centralizer of a normalized section, the kernel of a given linear action, normal closures, derived series and linear coordinates in an elementary abelian section.
- Form intersections of two subgroups when one normalizes the other, and pair two maps over a common image when generators of that image and lifts are available.

All subgroup replies can be retained on the original cover.

**Proof.**

For the series, radical, Sylow calculations, minimal normal subgroups, linear kernel and centralizer use the quotient algorithms of [YCL_4](../references.md#references::ref::YCL_4). The centralizer for $D$ normalizing $A$ and $B\trianglelefteq A$ is $\{g\in D:[g,A]\le B\}$, computed in $\langle D,A\rangle/B$ and pulled back. The linear kernel calculation uses a genuine action of the permutation cover. Affine maps can be written as linear maps with an extra coordinate. For a projective action, conjugation on the full endomorphism space kills precisely the scalar ambiguity.

For normal closure adjoin conjugates under a symmetric generating set whenever a membership test fails. Each enlargement at least doubles the order. Apply this also to the commutators of generators to compute a derived subgroup, and repeat to get the derived series up to its stable term. The number of strict changes is at most $\log|L|$. In an elementary abelian section build a basis by testing membership in the span so far. A straight-line program in the selected generators and denominator gives coordinates by adding coefficient vectors modulo the prime.

If $A$ normalizes $B$, use the kernel of $A\to\langle A,B\rangle/B$ for $A\cap B$. For equality of images, lift the same generating list in both projections and add the two independent kernels. Any pair with common image differs from a word in the paired lifts by those kernels. These calculations use [presentation](#2_groups/2_quotients::lem::presentation) and the agreement construction of [YCL_3](../references.md#references::ref::YCL_3). Compress every resulting subgroup back on its own cover. $\blacksquare$

---

<a id="2_groups/2_quotients::def::compatible"></a>`def::compatible` << [def::section](#2_groups/2_quotients::def::section)

**Definition (Compatible matching constraints).**
For a group $H$ acting on $\Lambda$, let $T_{ij}$ be empty or a right coset in $H$ for each $i,j\in\Lambda$. The constraints are compatible when

$$
 g\in T_{ij}\ \Longrightarrow\ i^g=j,\qquad
 T_{ij}T_{i'j}^{-1}T_{i'j'}\subseteq T_{ij'}.
$$

A solution is an element $g$ with $g\in T_{i,i^g}$ for every $i$. The three factors in the inclusion describe a step forward, a step backward and another step forward. Taking the same three steps between solutions shows that any nonempty solution set is closed under $a b^{-1} c$ and hence is a coset.

---

<a id="2_groups/2_quotients::prop::transport"></a>`prop::transport` << [def::section](#2_groups/2_quotients::def::section), [def::factors](#2_groups/2_quotients::def::factors), [def::compatible](#2_groups/2_quotients::def::compatible), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Intersection and transport to a specified target).**
Suppose the actual quotient $H=L/R$ belongs to $\widehat\Gamma_d$. In deterministic time $(Q_d N)^{O(1)}$ one can intersect two cosets in $H$, solve compatible matching constraints and find all maps from one given string to another under any explicit action of $H$. A nonempty answer $Kz$ gives a lift of $z$ and generators of $\pi^{-1}(K)$ on the original cover.

**Proof.**

Apply the explicit transport corollary of [YCL_24](../references.md#references::ref::YCL_24) with parameter $d$ and the given denominator. Its size parameter is at most the size used here. For string transport from $x$ to $y$, put all elements mapping $i$ to $j$ in the entry precisely when $x(i)=y(j)$. Equality of colors gives compatibility. The source subgroup of a nonempty answer is the full stabilizer of $x$.

Repeated intersections on the same group may be done in sequence, compressing each nonempty answer by [presentation](#2_groups/2_quotients::lem::presentation). If constraints are supplied in a larger group containing the allowed subgroup, intersect with that subgroup first, paying for intersection in the larger group under its own hypotheses. The bound on composition factors concerns the quotient in which the intersection is performed. This result tests specified targets and constraints. It supplies no choice of a target in a new orbit. $\blacksquare$
