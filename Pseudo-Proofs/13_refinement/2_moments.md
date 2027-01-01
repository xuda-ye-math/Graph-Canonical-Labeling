---
namespace: 13_refinement/2_moments
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../11_bounds/5_selection.md
  - 1_nonmodular.md
---

# Choosing an unordered family of subsets

New color classes have profiles on old classes. There is no prior order on the new classes. We choose the entire family of profiles under the actual old group.

<a id="13_refinement/2_moments::def::family"></a>`def::family` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (A listed family and its moments).**
Let $H\in\widehat\Gamma_d$, $d\ge5$, be an explicit permutation quotient acting on an ordered set $I$ of size $h$. A family is given by a list of subsets of $I$, with optional fixed color names and repetitions. The order of listing has no meaning. For $0<r<2^h$ distinct sets in an uncolored family $\mathcal A$ use rows $u_A=(1,\mathbf 1_A)$ with the first coordinate fixed. Over the integers put

$$
     M_j=\sum_{A\in\mathcal A}u_A^{\otimes j},
     \qquad B_s=(u_A^{\otimes s})_{A\in\mathcal A},
     \qquad M_{2s}=B_s^{\mathsf T}B_s ,
$$

where the last identity flattens the tensor into two blocks of $s$ indices. Take $M_0=r$. Use stages $s=1,2,4,\ldots$ ending at the first with

$$
                   2s\ge L=1+\lfloor\log w\rfloor,\qquad w=\min\{r,2^h-r\}.
$$

Thus $1\le L\le h$. Computing $w$ needs just $h+1$ bits. These are the incidence moments of [YCZ](../references.md#references::ref::YCZ). The large tensor spaces specify the mathematics and will not be stored.

---

<a id="13_refinement/2_moments::lem::distinguish"></a>`lem::distinguish` << [def::family](#13_refinement/2_moments::def::family)

**Lemma (Exact order of separation over every field).**
For $0<r<2^h$ and over every field, $M_j$ distinguishes all uncolored families of $r$ distinct sets on $I$ if and only if $j\ge L$.

**Proof.**

Two different families have a symmetric difference containing between one and $2w$ sets, by considering also their complements in the power set. As long as more than one remains, choose a point separating two remaining sets. Retain the smaller of the two nonempty sides according to membership of that point. This at least halves the number and no point is used twice. At most $L$ such tests isolate one set.

Multiply the corresponding coordinate functions or their complements. On indicator vectors this polynomial isolates the chosen set within the symmetric difference. The difference of its sums over the two families is $1$ or $-1$. The constant coordinate pads every monomial of degree at most $j$ to degree $j$, so the difference is a linear combination of entries of the difference of the two moments. It remains nonzero in every characteristic. This is the separation argument of [YCZ](../references.md#references::ref::YCZ).

For necessity take the even subsets of $L$ fixed points on one side and the odd subsets on the other. For a given tensor entry of order $j<L$ toggle one unused point among these $L$ points. This pairs the two families without changing the entry. Thus all lower moments agree over the integers. Both families have size $2^{L-1}$. Since $2^{L-1}\le w$ we have

$$
                        0\le r-2^{L-1}\le 2^h-2^L.
$$

Add the same $r-2^{L-1}$ other subsets to both families. They remain distinct and still agree at all smaller orders. $\blacksquare$

---

<a id="13_refinement/2_moments::lem::prime"></a>`lem::prime` << [def::family](#13_refinement/2_moments::def::family), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (An invariant prime with a polynomial search bound).**
For $0<r<2^h$ choose the least prime $p>h$ such that for every stage $s$,

$$
             \operatorname{rank}_{\mathbb F_p}(B_s^{\mathsf T}B_s)
                          =\operatorname{rank}_{\mathbb F_p}B_s .
$$

This choice is invariant under permutations of $I$ and of the list. Its value and the time to find it are polynomial in the explicit input.

**Proof.**

1. **Testing.** Renaming points and reordering sets only permute rows and columns of $B_s$. Compute a column basis $C$ over a trial field. Write $B_s=CR$ with $R$ of full row rank. Since $R$ has a right inverse, the two ranks agree precisely when $C^{\mathsf T}C$ is nonsingular. Start with the columns of $B_1$. Pairwise entrywise products of basis columns, including squares, span the next column space by bilinearity. Each test therefore uses only polynomially many columns of length $r$.

2. **Existence.** Over the rationals take at each stage an independent spanning set of actual zero-one columns. The determinant of its Gram matrix is a positive integer at most $r^r$ by the Gram determinant inequality. Their product $\Delta$ has bit length polynomial in $r+2$ since there are $O(1+\log\log(r+2))$ stages. At every prime avoiding $\Delta$ all these Gram minors stay nonzero. The rank of each integer matrix $B_s$ cannot increase on reduction, so every such prime passes the tests.

3. **Size.** Apply the prime count used in [YCZ](../references.md#references::ref::YCZ). Put $b=h+1+\lceil\log\Delta\rceil$ and $a=8(b+1)^2$. At most $b$ primes are at most $h$ or divide $\Delta$. In the factorial formula for the valuation of $\binom{2a}a$ at a prime $q$, each power of $q$ up to $2a$ contributes at most one. Thus, writing $\pi(x)$ for the number of primes at most $x$,

   $$
          2^a\le \frac{2^{2a}}{2a+1}\le\binom{2a}a
                              \le (2a)^{\pi(2a)} .
   $$

   Since $a/\log(2a)>b$, some prime through $2a$ works. The program tests primes in increasing order and needs neither $\Delta$ nor the choices of rational bases. $\blacksquare$

---

<a id="13_refinement/2_moments::lem::doubling"></a>`lem::doubling` << [def::family](#13_refinement/2_moments::def::family), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (One compressed doubling with the entire stabilizer).**
Work in the prime field selected by [prime](#13_refinement/2_moments::lem::prime) and in the actual image $J\le S_I$ of $H$. Suppose $M_{2s}$ and all preceding selected moments are fixed, with their common stabilizer $K\le J$. If there is a next stage, $M_{4s}$ can be chosen under $K$ using a vector of dimension at most $r^4$. The family can be moved accordingly with a witness and the full new stabilizer. The cost per step is $(Q_dN)^{O(1)}$ including the construction of the next coordinates.

**Proof.**

1. **Common coordinates.** The rank test and row space inclusion give

   $$
                U_s=\operatorname{row} B_s=\operatorname{row} M_{2s}.
   $$

   This space is determined by the selected moment and preserved by $K$. Initially use the reduced row basis of $M_2$. At later steps use the reduced row basis inside the common space from the preceding step, as specified below. The basis is the same for all presentations with the same selected moments, even when $K$ acts nontrivially on it. Write $a_A$ for the coordinates of $u_A^{\otimes s}$ in this basis.

2. **Selection.** The compressed version of $M_{4s}$ is

   $$
                         Z=\sum_{A\in\mathcal A}a_A^{\otimes4}
                                  \ \in U_s^{\otimes4}.
   $$

   The coordinate embedding is injective and $K$-equivariant, so the transporters of this vector agree with those of the full tensor. Since $p>h$ and $K\le S_I$, we have $p\nmid |K|$. The image $K$ belongs to $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Apply [coprime](1_nonmodular.md#13_refinement/1_nonmodular::prop::coprime) in dimension at most $r^4$. Move every set and row by the witness and retain the full target stabilizer. In particular the group on which the order argument is made is the actual permutation image on $I$.

3. **Updating.** Denote the selected tensor again by $Z$, flattened with two indices on each side. With $D$ the full row embedding of $U_s^{\otimes2}$, we have

   $$
                    M_{4s}=D^{\mathsf T}ZD .
   $$

   The embedding $D$ has a right inverse. Thus $Z$ has the same rank as $M_{4s}$, equal by the next prime test to the dimension of the span of the updated rows $a_A^{\otimes2}$. Every row of $Z$ belongs to that span, so its reduced row basis gives exactly the next space in compressed coordinates.

   Express the updated rows in this basis and restrict the tensor-square action of the new stabilizer to it by linear equations. To evaluate the old action on new generators use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Only the compressed arrays are needed. Their dimensions and the degree of the current permutation group are polynomial in the original data. This proves the claim. $\blacksquare$

---

<a id="13_refinement/2_moments::thm::families"></a>`thm::families` << [def::family](#13_refinement/2_moments::def::family), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Canonical images of explicit subset families).**
For an explicitly listed family with arbitrary repetitions and fixed color names one can compute a canonical image, a witness and its full target stabilizer on the original cover in deterministic $(Q_dN)^{O(1)}$ bit operations.

**Proof.**

Group the distinct subsets by the vector of multiplicities of their colors in the entire list. Use a single color for uncolored inputs. Process the classes of equal vectors in lexicographic order of the vectors with a common ordered color dictionary. These vectors and their order are invariant under the action. Move the whole list on receiving a witness and continue in the target stabilizer by [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). It suffices to treat one uncolored family of distinct sets. The empty family and the full power set are fixed. This also covers the empty ground set.

Take the actual permutation image on $I$ and use [prime](#13_refinement/2_moments::lem::prime). The initial tensor $M_2$ is a string on ordered pairs with the extra point fixed. Use [strings](../11_bounds/5_selection.md#11_bounds/5_selection::thm::strings) in that image, move the family by the witness and retain the target stabilizer. Perform [doubling](#13_refinement/2_moments::lem::doubling) until the last stage. At that stage [distinguish](#13_refinement/2_moments::lem::distinguish) makes the moved family uniquely determined. No inversion of the moment map is required.

The family stabilizer preserves every one of its moments and the last moment determines the family. Thus the retained group is exactly the stabilizer of the selected family. Lift through the image map with the whole kernel by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). All intermediary group data can be rewritten on the initial permutation domain. There are only polynomially many classes and stages, with a polynomial bound on the size of every fresh input to [coprime](1_nonmodular.md#13_refinement/1_nonmodular::prop::coprime). The cost follows. $\blacksquare$
