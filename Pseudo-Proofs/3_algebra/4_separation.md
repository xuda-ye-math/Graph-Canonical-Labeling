---
namespace: 3_algebra/4_separation
imports:
  - 1_tools.md
---

# What a family of proper-image tests detects

The separation argument of [YCL_6](../references.md#references::ref::YCL_6) applies to two different systems of tests here. The group in the conclusion is perfect, which lets us restrict the tests to nonabelian simple quotients.

<a id="3_algebra/4_separation::def::tests"></a>`def::tests`

**Definition (A separating family for a commuting perfect group).**
Let $Y,L$ be subgroups of a finite group $\Pi$, with $Y$ perfect and $[Y,L]=1$. Let $\mathcal L$ be a family of subgroups of $L$ containing $L$. Require that for each $D\le L$ and each surjection $\phi:D\to T$ onto a **nonabelian** simple group, some $L'\in\mathcal L$ satisfies $\phi(D\cap L')<T$.

---

<a id="3_algebra/4_separation::lem::perfect_orbit"></a>`lem::perfect_orbit` << [def::tests](#3_algebra/4_separation::def::tests)

**Lemma (The orbit test).**
In any right action of $\Pi$, if $i^Y\subseteq i^{L'}$ for every $L'\in\mathcal L$, then $Y$ fixes $i$.

**Proof.**

Let $\mathcal O=i^Y$ and $D$ its setwise stabilizer in $L$. Every $\ell\in L$ with $i^\ell\in\mathcal O$ preserves $\mathcal O$ by commutation. Thus each $D\cap L'$ is transitive on $\mathcal O$, as is $D$.

A permutation commuting with a transitive group is determined by its value on one point. Hence the centralizer of a transitive group has order at most the size of the domain. The commuting transitive images of $D$ and $Y$ on $\mathcal O$ are therefore regular and are each other's full centralizers. They are isomorphic since on a regular group the centralizer acts by the opposite regular action, isomorphic via inversion.

The image of $D$ is consequently perfect. Each $D\cap L'$ maps onto it since it is transitive and the action of the image is regular. If $|\mathcal O|>1$, this nontrivial perfect image has a nonabelian simple quotient by taking a maximal proper normal subgroup. This contradicts [tests](#3_algebra/4_separation::def::tests). $\blacksquare$

---

<a id="3_algebra/4_separation::def::lift_law"></a>`def::lift_law` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra), [def::tests](#3_algebra/4_separation::def::tests)

**Definition (Lifts modulo a unit group).**
Take a unital matrix algebra $A\le\operatorname{End}_F(U)$. Let $s(g)$ for $g\in\Pi$ be invertible maps normalizing $A$ and satisfying

$$
                    s(g)s(h)\in s(gh)A^\times .
$$

For $D\le\Pi$ put $B_D=\sum_{\ell\in D}s(\ell)A$. The normalization and multiplication rules make this a unital algebra containing $A$. Indeed $s(1)\in A^\times$ by the rule at $1,1$.

---

<a id="3_algebra/4_separation::prop::separate_units"></a>`prop::separate_units` << [def::tests](#3_algebra/4_separation::def::tests), [def::lift_law](#3_algebra/4_separation::def::lift_law)

**Proposition (A perfect group detected by lift algebras).**
If $s(Y)\subseteq B_{L'}$ for every $L'\in\mathcal L$, then $s(Y)\subseteq A^\times$. The algebra $A$ may have nonzero radical.

**Proof.**

1. **Reduce to a faithful graded action.** Work over a finite splitting field $k$ for the centers of the blocks of $A/J(A)$. No algorithm constructs this field. In $A_k=A\otimes_F k$ the ideal $J=J(A)\otimes_F k$ is nilpotent with split semisimple quotient, so is the radical. The lifts preserve the filtration by $U_kJ^j$ of the extended module. On its graded space

   $$
                   M=\bigoplus_{j\ge0}U_kJ^j/U_kJ^{j+1}
   $$

   the kernel of the $A_k$-action is exactly $J$. It contains $J$ and is nilpotent since elements in the kernel lower the filtration and $A_k$ is faithful on $U_k$.

2. **Separate the block names.** Write the representation of $\bar A=A_k/J$ as

   $$
             M=\bigoplus_i X_i\otimes_k Z_i,\qquad
             \bar A=\bigoplus_i\operatorname{End}_k(X_i)\otimes 1_{Z_i}.
   $$

   Indeed each central projection gives copies of the natural module of one matrix algebra. The lifts permute the summands genuinely since discrepancies in $\bar A^\times$ preserve them. For $y\in Y$ write $s(y)$ in $B_{L'}$. The image of summand $i$ under that expression lies in the sum of summands indexed by $i^{L'}$. Its image under $s(y)$ is the nonzero summand at $i^y$. Thus [perfect_orbit](#3_algebra/4_separation::lem::perfect_orbit) applies and $Y$ fixes every summand.

3. **Separate multiplicities.** On a fixed summand a lift of an element preserving its name has the form $c_g\otimes d_g$. An automorphism of the full matrix algebra is realized by changing a basis of matrix units, and a map commuting with all those units acts on the multiplicity space alone. The class of $d_g$ modulo scalars gives a projective representation since discrepancies act only on the first factor.

   For $\ell\in L$ fixing this name, $d_\ell$ and $d_y$ commute up to a scalar. At fixed $\ell$ that scalar is a character of $Y$, by multiplying the conjugation equations for two elements of $Y$. Perfection makes it trivial. Take the diagonal block at this name in an expression $s(y)\in B_L$. Only $\ell$ fixing the name contribute, so

   $$
                    c_y\otimes d_y=\sum_\ell b_\ell\otimes d_\ell .
   $$

   The right side commutes with $1\otimes d_{y'}$ for every $y'\in Y$. Thus all the $d_y$ commute, and their projective image is both abelian and perfect. Each $d_y$ is scalar. On the whole graded space the lifts of $Y$ lie in $\bar A^\times$.

4. **Return to the original space.** Lift these graded units to $A_k^\times$ by [generators](1_tools.md#3_algebra/1_tools::lem::generators). After correcting by such a unit each lift acts trivially on all graded quotients and still normalizes $A_k$. The group of normalizers with this property is a subgroup of a block unitriangular group, hence solvable. Its image in the normalizer modulo $A_k^\times$ contains the image of $Y$. This latter image is perfect, so it is trivial.

   We have $s(y)\in A_k^\times$ for all $y\in Y$. Membership in the original $F$-space $A$ is a linear system over $F$, so an $F$-matrix lying in $A_k$ lies in $A$. Invertibility gives membership in $A^\times$ by [algebra](1_tools.md#3_algebra/1_tools::def::algebra). $\blacksquare$
