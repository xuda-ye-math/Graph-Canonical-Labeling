---
namespace: 2_groups/4_strings
imports:
  - ../1_model/2_machine.md
  - 1_actions.md
  - 2_quotients.md
---

# Canonical images on short domains

We first solve an unrestricted group problem on a small set. The length of this set, as distinct from the degree of the cover, determines its cost.

<a id="2_groups/4_strings::def::string"></a>`def::string` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](1_actions.md#2_groups/1_actions::def::image)

**Definition (String and short domain).**
For an explicit permutation action on an ordered finite set $\Omega$, a string is a map $x$ from $\Omega$ to a set of fixed color names. Its action is $x^g(i^g)=x(i)$. Its length is $a=|\Omega|$. A subset is encoded by its characteristic string. For a fixed absolute constant $c$, call the domain short at $(d,N)$ if

$$
               a\le\big((d+2)(1+\log(N+2))\big)^c .
$$

Each use of this convention has a uniform exponent. In particular the convention does not allow an exponent growing with the depth of a recursion.

---

<a id="2_groups/4_strings::thm::short"></a>`thm::short` << [def::string](#2_groups/4_strings::def::string), [2_groups/1_actions::def::image](1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Short string selection and full transport).**
For any explicit action of any permutation quotient on $a$ points one can deterministically compute a canonical string and a full answer on the original group in time

$$
                  2^{O(\log^2(a+2))}N^{O(1)} .
$$

On a short domain the cost is $(Q_dN)^{O(1)}$.

**Proof.**

1. **A binary choice.** Take the actual permutation image $P\le S_a$ of the group and its ordered generating list from [presentation](2_quotients.md#2_groups/2_quotients::lem::presentation). Treat $a\le1$ directly. By [closure](2_quotients.md#2_groups/2_quotients::lem::closure) the composition factors of $P$ all embed in $S_b$ for $b=\max\{6,a\}$. The string theorem of [Ganz](../references.md#references::ref::Ganz) supplies a canonical image of a binary string in time $a^{O(\log b)}$ times a polynomial in the explicit input length. The binary input and compressed group have length polynomial in $a+2$. This gives the stated first factor.

2. **All maps on the small set.** The cited theorem includes transporters. For completeness, only its binary image selection is needed. In a point stabilizer chain let $P'$ be the next subgroup below a current group $U$. There are at most $a$ left cosets $rP'$ in $U$. To find a map from $z$ to $w$ in such a coset, test if $z^r$ and $w$ have equal $P'$-canonical images. If so, continue recursively in that one coset, with input $z^r,w$. The last group is trivial.

   To obtain the stabilizer of $z$, at each level use the test with $w=z$ and find one solution in each successful coset. All solutions in that coset differ on the right by the stabilizer of $z$ in the next group. Hence the collected elements generate the full stabilizer by induction up the chain. The number of binary calls is $O((a+2)^4)$, including the search for one map to the selected image.

3. **Other colors and the cover.** Sort the distinct colors occurring in $x$. Canonize their characteristic strings in that order, moving the entire string and keeping the full target stabilizer after each choice. The color set is invariant and the indicators determine $x$, so [fiber](1_actions.md#2_groups/1_actions::lem::fiber) applies. At most $a$ binary calculations suffice. Lift a final witness and take the full preimage of the stabilizer by [presentation](2_quotients.md#2_groups/2_quotients::lem::presentation). The kernel of the action on $\Omega$ is thereby retained.

4. **Cost.** The polynomial number of calls and the operations on the original cover fit the first bound. For a short set we have

   $$
   \begin{aligned}
       \log^2(a+2)
       &\le O_c\big(\log^2(d+2)+\log^2(2+\log(N+2))\big)\\
       &=O_c\big(r_d^2+\log(N+2)\big).
   \end{aligned}
   $$

   Here $\log^2(2+t)=O(1+t)$ for $t\ge0$. Exponentiating gives the second bound. $\blacksquare$

---

<a id="2_groups/4_strings::lem::graphs"></a>`lem::graphs` << [def::string](#2_groups/4_strings::def::string), [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (A bijection as a binary string).**
Let $P\le\operatorname{Sym}(E)\times\operatorname{Sym}(F)$ act on bijections $x:E\to F$ by $x^{(u,v)}=u^{-1}xv$. A canonical image and all maps to it reduce to one string problem on $E\times F$. The assertion holds for a group supplied with an action into $P$.

**Proof.**

Encode $x$ by the graph $\{(i,i^x):i\in E\}$. Its image is $\{(i^u,i^{xv}):i\in E\}$, exactly the graph of $u^{-1}xv$. The encoding is injective. Decode the chosen graph and lift the answer by [short](#2_groups/4_strings::thm::short). Use both coordinates even when the point names coincide. $\blacksquare$

---

<a id="2_groups/4_strings::lem::compact"></a>`lem::compact` << [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Faithful letter sets for simple factors).**
For explicitly presented nonabelian simple sections $T$ of groups in $\widehat\Gamma_d$ one can fix models by isomorphism type and realize their automorphisms on sets $Y(T)$ of size at most $3d\log d$. Isomorphisms between copies give bijections of these sets, compatibly with composition and inverses. The realization is faithful. Construction for a polynomial list of supplied sections and isomorphisms costs $(Q_dN)^{O(1)}$.

**Proof.**

Use the effective identification and compact action of [YCL_4](../references.md#references::ref::YCL_4). The minimum faithful degree $\mu(T)$ is at most $d$ by [closure](2_quotients.md#2_groups/2_quotients::lem::closure). For $A_j$ with $j\ge7$ take its $j$ letters. Otherwise use the orbit under $\operatorname{Aut}(T)$ of a chosen subgroup of index $\mu(T)$. The cited construction has cost polynomial in $Q_dN$ and gives

$$
             |\operatorname{Out}(T)|\le 3\log\mu(T),\qquad
             |Y(T)|\le 3\mu(T)\log\mu(T).
$$

For the second construction the chosen subgroup is maximal and self-normalizing, so its orbit under the inner automorphisms has size $\mu(T)$. This action of $T$ is faithful. The kernel of the full action intersects the inner group trivially and therefore centralizes it, since both are normal. An automorphism centralizing the inner group fixes each element of the centerless group $T$.

For a fixed list use one common model per type, choosing an identification $j_T:T\to T_0$ for each copy from the fixed data. Represent $f:T\to U$ by the permutation for $j_T^{-1} f j_U$ of the common model, tagging its source and target copies. The intervening identifications cancel in composition. This proves both compatibility and injectivity. $\blacksquare$

---

<a id="2_groups/4_strings::cor::compact_product"></a>`cor::compact_product` << [2_groups/2_quotients::def::factors](2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Products of simple factors).**
Let $M$ be a given direct product of $b$ nonabelian simple factors from $\widehat\Gamma_d$. Given automorphisms of $M$ are represented faithfully on a disjoint union of size at most $3bd\log d$ in time $(Q_dN)^{O(1)}$. Isomorphisms between such products can be encoded the same way.

**Proof.**

The factors are the minimal nontrivial normal subgroups of $M$. Indeed a normal subgroup with nontrivial projection to one factor contains that factor by taking commutators with it. Hence automorphisms and isomorphisms permute the factors. Identify their images by membership tests and use [compact](#2_groups/4_strings::lem::compact) on every restriction, keeping the factor names on the disjoint union. The restrictions determine the original map. $\blacksquare$
