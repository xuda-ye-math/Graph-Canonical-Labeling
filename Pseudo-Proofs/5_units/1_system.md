---
namespace: 5_units/1_system
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - ../4_tables/1_records.md
  - ../4_tables/7_local.md
---

# Two commuting unit corrections

The cost of a permutation search will depend on the number of letters, even when the group acts on many more coordinates. We work with row vectors and compose maps from left to right. All vector spaces, algebras and maps are explicit. We use the deterministic bit convention of [size](../1_model/2_machine.md#1_model/2_machine::def::size), including the characteristic of a finite field by value.

<a id="5_units/1_system::def::system"></a>`def::system` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction)

**Definition (A vector with two unit corrections).**

Use the two correction actions of [YCL_13](../references.md#references::ref::YCL_13), now with one vector as input. Fix a finite field $F$, an $m$-dimensional $F$-space $V$ and a group $H\le S_s$ given by generators. Fix lifts on those generators of a projective right action $\rho$ on $V$. Thus products for the same permutation agree up to a nonzero scalar of $F$. Use the identity for the empty word. Fix unital $F$-subalgebras $A,B\le\operatorname{End}_F(V)$ by bases. Members of different families among $A,B,\rho(H)$ commute elementwise.

Only $x\in V$ varies. Write $[x]$ for its **unit class**, the orbit $xA^\times B^\times$. A **label** is an element of $H$, including any kernel of the projective action. The rule $[x]^h=[x\rho(h)]$ is an action, since the unit corrections absorb every scalar discrepancy. An exact answer consists of a canonical image $x^*$ under

$$
                  x\longmapsto x\rho(h)ab,\qquad
                  a\in A^\times,\quad b\in B^\times,
$$

the whole coset $\{h:[x]^h=[x^*]\}$ on the given letters and a witness $(h,a,b)$. We also require unit recovery for any successful label with a specified lift. We can require $x^*$ to be the fixed representative of its unit class.

Call the input **full** if $[x]^h=[x]$ for every $h$. A restriction answer certifies fullness or gives a strict restriction<sup>[restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction)</sup>, a nonempty left coset $C(x)=gL\subsetneq H$ with

$$
                C(x\rho(h)ab)=h^{-1}C(x).
$$

The answer type is constant on the orbit. In particular $L=C(x)^{-1}C(x)$ is fixed on that orbit. Fullness and a strict restriction are mutually exclusive. For $x=0$, including the zero space, the exact image is zero and all labels work.

---

<a id="5_units/1_system::lem::pure"></a>`lem::pure` << [def::system](#5_units/1_system::def::system), [3_algebra/2_bimodules::def::bimodule](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::def::bimodule)

**Lemma (Fixed labels and choices of coordinates).**

Unit classes of vectors can be canonized with witnesses in polynomial time. A specified label can be tested between two vectors, and fullness can be tested, in the same bound. The following operations also take polynomial time.

- Canonize an ordered tuple of maps under one common domain unit and independent range units in specified unital algebras, or with the two roles exchanged.
- Find the full algebra of homogeneous stabilizer equations for these maps, project it to a specified factor and lift units of that projection.
- Given a unital algebra $D$ and an invertible map $t$, choose a representative of $D^\times t$ determined just by $D$ and this coset.

**Proof.**

For a vector use the product $B^{\mathrm{op}}\times A$. On the left let $(b,a)$ act by right multiplication by $b$ on the row, and on the right by right multiplication by $a$. This is a unital bimodule. Conjugation by units is exactly the independent pair of corrections. Apply [units](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::thm::units). To test a label first multiply by the specified lift, then compare unit representatives and compose witnesses. To test fullness it suffices to test the generators from $x$ to itself. One uses the aggregate answer, since an individual failed generator can change upon moving $x$.

For $N_i:P\to Q_i$ use the bimodule $\bigoplus_i\operatorname{Hom}(P,Q_i)$ over the product of the domain algebra and the range algebras. The action is

$$
                         N_i\longmapsto S^{-1}N_iT_i .
$$

Precomposition and postcomposition use the corresponding factors. This works on a direct sum of stable subspaces of maps, in particular for prescribed semilinear types over extension fields when the field maps fix the ground field. Restrict scalars to this ground field. Exchanging the common and the independent factors uses the same construction. For subspaces we also use [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces). Multiple subspaces with a common unit can be represented by their row bases with independent changes of row basis.

The equations $S N_i=N_i T_i$ give a unital tuple algebra by linear equations, including all singular solutions. A projection onto its image is a surjective algebra map. By [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) every unit of the image lifts to a joint unit. Thus one projected coordinate can be prescribed anywhere in that unit group. Prescribing several coordinates requires the joint image. For a subspace $U$ the analogous algebra is given by $Ua\subseteq U$. An invertible solution has equality and its inverse also preserves $U$.

Finally, compute the subspace $Dt$ in fixed row reduced coordinates. It does not depend on the supplied representative of $D^\times t$. With the same fixed coordinates on $D$, use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) to find a deterministic isomorphism from the left regular module $D$ to $Dt$. Its value on $1$ is $ut$ with $u\in D^\times$, by comparison with $d\mapsto dt$. Right modules work in the reverse order. We always retain the algebra as well as its units. Over $\mathbb F_2$ even the diagonal and the scalar algebras in dimension two have the same unit group. $\blacksquare$

---

<a id="5_units/1_system::def::normalized"></a>`def::normalized` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Normalized groups and local work).**

A large alternating series is a subnormal series all of whose nontrivial factors are alternating of degree at least $1024$. The trivial group qualifies. A normalized group on $s$ letters is given as an internal direct product of such groups supported on disjoint sets of at most $s/12$ letters, with the remaining letters fixed. Keep the fixed letters. This is the normalization of [YCL_13](../references.md#references::ref::YCL_13) with parameter $1/12$. Every factor is perfect, by extension, and the same holds for the product.

Local work at degree $s$ means $2^{O(s)}N^{O(1)}$ deterministic bit operations, excluding only the specified recursive requests. All exponents are absolute. Here $N$ counts the current explicit data, including dimensions, degrees, field presentations, absolute field degrees and generator lists. A space of dimension $m'$ over an extension $F'$ is charged $m'[F':F]$ at a caller over $F$.

---

<a id="5_units/1_system::lem::forest"></a>`lem::forest` << [def::normalized](#5_units/1_system::def::normalized)

**Lemma (Persistent normalization).**

Starting on $s\ge1$ letters, one can reach a normalized subgroup by enumerated subgroup changes. After an arbitrary cut to a specified subgroup of the latest normalized group, one can normalize again. Throughout any such path on these letters the sum of the logarithms of the indices of the enumerated changes is $O(s)$. The cuts themselves require no enumeration. A nontrivial normalized group can be arranged in three independent parts of between $s/4$ and $s/2$ letters each.

**Proof.**

Use the persistent forest construction of [YCL_13](../references.md#references::ref::YCL_13). Retain the forest at cuts, including vertices whose local actions have become trivial. Take inverses of right transversal elements to obtain left transversals. A succession of enumerated changes can be combined to a single partition into left cosets of the final subgroup by multiplying the representatives in order.

The bound in that construction is on the sum for the entire path and the forest has at most $2s$ vertices. The three parts follow by grouping the factors and fixed singletons. For example, form each of the first two parts by stopping at $s/4$ letters. Neither exceeds $s/3$, leaving between $s/3$ and $s/2$ letters.

With fixed presentations and deterministic choices this operation depends on the group and retained forest, independently of the vector. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) and [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) for group data and words. In particular, to pass to a subgroup tested by membership of locally bounded index, use [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index) to recover its generators and the complete left coset partition. A word can be stored as a straight-line program and evaluated on the lifts. Keep the actual word whenever a scalar or unit discrepancy still matters. The normalization algorithm has the stated local cost. $\blacksquare$

---

<a id="5_units/1_system::def::probes"></a>`def::probes` << [def::system](#5_units/1_system::def::system), [def::normalized](#5_units/1_system::def::normalized)

**Definition (Allowed probes).**

A restriction procedure starts at a nontrivial normalized group and positive dimension $m$. Its local work may include any number of specified-label tests within the local bound. It can submit at most one family of recursive requests, only on a branch that returns a strict restriction. The allowed families, with a fixed absolute integer $c\ge1$, are as follows.

1. A single restriction on the same normalized group of charged dimension strictly smaller than $m$. Return its restriction directly, allowing a deterministic translation. No continuation on the intermediate problem is included.
2. At most $b^c$ exact requests on subgroups on the same letters, with a common integer $b\ge2$ and charged dimensions at most $m/b^{1/16}$.
3. At most $2^{cs}$ exact requests on groups on at most $3s/4$ letters, with charged dimensions at most $2^{cs}m$. An exact answer can also supply a restriction.

Count all actual submissions, including repetitions. Treat zero dimensions locally. In the second family one can ask for the exact image of a row class whose conversion to a vector requires a normalized group. On each left coset of such a group first move the input row by the representative, then convert with fixed data for that group. Require the same dimension bound and preservation of equivalence for each label in both directions. Allow direct local answers as well. Normalization and conversions are part of the calculation. All instances on the original letters inherit the forest.

These are specifications for reductions. No existence of an algorithm answering these probes is assumed.

---

<a id="5_units/1_system::lem::decode"></a>`lem::decode` << [def::probes](#5_units/1_system::def::probes), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Returning from a vector encoding).**

Let the legal rows carry an action of a subgroup $K$ on their unit classes, with polynomial or local pure canonization as appropriate. Suppose an encoding $E$ with fixed action data satisfies, for all legal $z,w$ and $k\in K$,

$$
                  [z]^k=[w]\quad\Longleftrightarrow\quad
                  [E(z)]^k=[E(w)].
$$

An exact vector answer gives a canonical row class and its full label coset even if the vector target is outside the encoding image. For a single nonfull row, a strict restriction of the encoding also gives a strict row restriction. These assertions allow different raw encodings of the same legal class when the equivalence holds for all choices.

**Proof.**

For an exact answer take any realizing label $g$, move the original row by $g$ and take its pure representative. A label $k$ reaches this class just when $kg^{-1}$ stabilizes $[z]$, equivalently when it stabilizes $[E(z)]$. Thus the exact label set returns unchanged. If two encoded vectors reach a common vector class using $g,g'$, apply the equivalence to $g(g')^{-1}$ between the sources. Their returned row classes coincide. For a restriction the same equivalence directly transfers covariance and nonfullness.

When the conversion is done on branches $rK$, use the same conversion for $K$ throughout, comparing the recovered pure representatives of the original rows. By [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) all branches attaining the chosen target return it, and the union of $r$ times their complete label sets is the entire transporter. This argument only uses the orbit after the preliminary movement. $\blacksquare$

---

<a id="5_units/1_system::lem::row_table"></a>`lem::row_table` << [def::probes](#5_units/1_system::def::probes), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (The first nonconstant table).**

Let an explicit table have a genuine $H$-action on rows with their contents taken modulo independent units. Suppose the table $F(x)$ changes to $F(x)^h$ under every input transition of label $h$. Assume specified transitions can be tested locally and pure representatives computed locally.

If the table is fixed by $H$, each row has the same pure representative on all equivalent inputs. Otherwise the first nonfixed row orbit in a fixed order gives a strict restriction, given exact images and full label sets for its rows under the stabilizer of a reference row. Besides obtaining these row answers the cost is local.

**Proof.**

Test all generators. For one orbit the property of being fixed by the entire group is unchanged by any group movement. In the fixed case $F(x')=F(x)$ with the same row names, so the assertion about representatives holds. Models of different rows may be chosen independently in this case, regardless of whether their simultaneous occurrence is attainable under shared units.

In the nonfixed orbit transfer each row to a fixed reference position. Canonize its class under the reference stabilizer and compute the entire transporter there. If the total movement is $b$ and the final reference object has stabilizer $U$, use its type and $U b^{-1}$ as in [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records). The stabilizer is available from the full transporter. This is a lossless equivariant record. Use [permutations](../4_tables/7_local.md#4_tables/7_local::cor::permutations), the case of [local](../4_tables/7_local.md#4_tables/7_local::thm::local) on the original $s$ letters with trivial local groups, to canonize the record table. Hence for a fixed target $Z$ on this orbit the computed set

$$
                     \{g:F(x)^g=Z\}
$$

with $F$ restricted to the orbit is nonempty, proper and transformed by left multiplication by $h^{-1}$. This work uses no vector requests beyond those to obtain the row answers. For a singleton orbit known to be nonfixed one can instead return a row restriction directly by [decode](#5_units/1_system::lem::decode).

Whenever the orbit of a row class under the reference stabilizer has locally bounded size, one may simply traverse it on pure representatives, recording one word per state. For every generator edge the word at the source followed by the generator and the inverse word at the destination gives a stabilizer element.

Telescoping along paths shows that these generate the full stabilizer, including the kernel of the action. Choosing the least representative and transporting this stabilizer gives the exact row answer. In particular, an abelian image of a group on $s\ge1$ letters has order at most $2^{s-1}$ by [YCL_14](../references.md#references::ref::YCL_14), so traversing its orbits has local cost whenever generator action and equality have local cost. $\blacksquare$
