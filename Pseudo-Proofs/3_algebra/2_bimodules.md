---
namespace: 3_algebra/2_bimodules
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - 1_tools.md
---

# Choosing a representative under all units of a finite algebra

A two-input test for conjugacy supplies a witness to a known target. To select the target we instead fix one simple bimodule quotient at a time. Two separate arguments are needed for scalar extensions. We must descend the chosen point and bound the total degree used on a path.

<a id="3_algebra/2_bimodules::def::bimodule"></a>`def::bimodule` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra)

**Definition (Algebra conjugation on a bimodule).**
Let $V$ be a finite dimensional unital $A$-bimodule. Both $A\times V\to V$ and $V\times A\to V$ are $F$-bilinear, and $(ax)b=a(xb)$. Keep the field, algebra, bimodule, their bases and their structure maps fixed. The right action of $A^\times$ on $V$ is

$$
                 x^g=g^{-1}xg.
$$

Its target stabilizer is the unit group of the linear centralizer algebra $C_A(x)=\{a\in A:ax=xa\}$. For $m\ge1$ matrix multiplication gives $M_m(V)$ the structure of an $M_m(A)$-bimodule. Scalar extension to $L/F$ acts on both the algebra and the bimodule, denoted $A_L$ and $V_L$.

---

<a id="3_algebra/2_bimodules::lem::witness"></a>`lem::witness` << [def::bimodule](#3_algebra/2_bimodules::def::bimodule)

**Lemma (Conjugacy to a specified element).**
For $x,y\in V$, one can find a unit $g$ satisfying $g^{-1}xg=y$ or certify that none exists in deterministic polynomial time in the algebra and module data.

**Proof.**

Form $Z=\operatorname{diag}(x,y)$ and compute by linear equations

$$
               B=\{b\in M_2(A):b Z=Z b\}.
$$

Both diagonal coordinate projections $u,v$ belong to this unital algebra. The equation $ub=bv$ forces the two diagonal blocks of $b$ to vanish. For an invertible such $b$, both off-diagonal blocks are units, as follows also by multiplying by its inverse on both sides. The upper right block $g$ satisfies $gy=xg$. Conversely $g$ and $g^{-1}$ in these positions give a unit in $B$ interchanging the projections. Apply [idempotents](1_tools.md#3_algebra/1_tools::lem::idempotents) inside $B$. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::descent"></a>`lem::descent` << [def::bimodule](#3_algebra/2_bimodules::def::bimodule)

**Lemma (Descent using only the chosen point).**
Let $L/F$ be a fixed extension of degree $m$ and $y\in V_L$ conjugate under $A_L^\times$ to $x\otimes1$ for some $x\in V$. From $y$ and the fixed data alone one can choose an element of $x^{A^\times}$ in deterministic polynomial time including $m$ in the data.

**Proof.**

1. **Restriction of scalars.** Replace the scalars of $y$ by their regular $m$-by-$m$ matrices in a fixed $F$-basis of $L$, obtaining $Z\in M_m(V)$. The regular representation preserves products. Bilinearity on both sides makes the substitution compatible with the two actions. Therefore $Z$ is conjugate under $M_m(A)^\times$ to $xI_m$. Compute

   $$
               B=C_{M_m(A)}(Z)\simeq M_m(C_A(x)).
   $$

   The isomorphism on the right is only used to justify the construction.

2. **Choosing one summand.** Every block size of $B/J(B)$ is a multiple of $m$. Indeed for $D=C_A(x)$, the ideal $M_m(J(D))$ is nilpotent with semisimple quotient $M_m(D/J(D))$, so is the radical. In each matrix block of $B/J(B)$ choose the standard diagonal projection of rank **one $m$-th of that block size**. Lift the combined idempotent to $u\in B$ by [idempotents](1_tools.md#3_algebra/1_tools::lem::idempotents).

   Transport $E_{11}$ from $xI_m$ to $Z$ by any of the conjugacies just proved to exist. Its block ranks are precisely the prescribed ranks, since on $M_m(M_j(E))$ it has rank $j$. Hence it is conjugate to $u$ in $B^\times$. There is thus a unit $b\in M_m(A)$ with $b^{-1}ub=E_{11}$ and $b^{-1} Z b=xI_m$ simultaneously.

3. **An effective choice.** Compute only a unit $b_0$ with $b_0^{-1}u b_0=E_{11}$, using [idempotents](1_tools.md#3_algebra/1_tools::lem::idempotents) in $M_m(A)$. The unit $b^{-1}b_0$ commutes with $E_{11}$ and is block diagonal relative to the first summand. Its first block is a unit of $A$. It follows that

   $$
                       (b_0^{-1}Z b_0)_{11}\in x^{A^\times}.
   $$

   All choices in this expression use only $y$ and the fixed coordinates. The temporary dimensions increase by a factor of at most $m^2$. If a witness from $x$ is needed after the choice, use [witness](#3_algebra/2_bimodules::lem::witness). $\blacksquare$

---

<a id="3_algebra/2_bimodules::def::state"></a>`def::state` << [def::bimodule](#3_algebra/2_bimodules::def::bimodule)

**Definition (A partially chosen point).**
At a step of the algorithm let $C\le A$ be a unital subalgebra, $U\le V$ a $C$-subbimodule, $z$ a reference point and $w$ the current conjugate of the input. Require

$$
                w-z\in U,\qquad za-az\in U\quad(a\in C).
$$

The affine space $z+U$ is invariant under $C^\times$. Across two inputs in the same original orbit the data $C,U,z$ must coincide, and the current points must be conjugate under $C^\times$. Initially $(C,U,z,w)=(A,V,0,x)$.

---

<a id="3_algebra/2_bimodules::lem::quotient_step"></a>`lem::quotient_step` << [def::state](#3_algebra/2_bimodules::def::state)

**Lemma (A simple quotient and its translation).**
Suppose $U\ne0$ and choose a maximal proper $C$-subbimodule $U'\le U$ using only the fixed data. A canonical choice of the residue of $w$ modulo $U'$ and a unit realizing it can be computed in polynomial work with at most one additional task of ordinary conjugation on a simple bimodule over $C/J(C)$.

**Proof.**

Use [algebras](1_tools.md#3_algebra/1_tools::prop::algebras) on the module for the left and right actions, equivalently on a module for $C\otimes_F C^{\mathrm{op}}$, to choose $U'$. Put $W=U/U'$, $v=w-z+U'$ and $\delta(a)=za-az+U'$. Multiplication gives

$$
 \delta(ab)=\delta(a)b+a\delta(b),\qquad
 v^g=g^{-1}\big(vg+\delta(g)\big)\quad(g\in C^\times).
$$

Let $J=J(C)$. The subbimodules $JW$ and $WJ$ vanish, since equality with the nonzero simple bimodule would contradict nilpotence. Thus $\delta(J)$ is stable under both actions by the derivation identity. If nonzero it equals $W$. The unit $1+j$ for $j\in J$ acts by $v\mapsto v+\delta(j)$. Solve $\delta(j)=-v$ and take zero as the target.

Otherwise $\delta$ descends to $S=C/J$. We claim that a fixed $d_0\in W$ solves $\delta(a)=d_0a-ad_0$ on $S$. To see existence, use a separability element $\sum_i a_i\otimes b_i$ with

$$
             \sum_i a_i b_i=1,\qquad
             \sum_i s a_i\otimes b_i=\sum_i a_i\otimes b_i s
             \quad(s\in S).
$$

Over a splitting field the blocks are full matrix algebras because finite fields are perfect. In each block use $\sum_i E_{i1}\otimes E_{1i}$ and sum over the blocks. These linear equations therefore have a solution over $F$. Applying $a\otimes b\mapsto a\delta(b)$ to the second relation gives the claim with $d_0=-\sum_i a_i\delta(b_i)$. The algorithm solves directly for $d_0$ over $F$ in fixed coordinates.

Consequently $v^g+d_0=g^{-1}(v+d_0)g$. Choose the ordinary conjugacy image of $v+d_0$ under $S^\times$ and subtract $d_0$. Any linear lift to $C$ of a witnessing unit is invertible modulo the nilpotent radical and hence invertible. No common splitting field was constructed. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::update"></a>`lem::update` << [def::state](#3_algebra/2_bimodules::def::state)

**Lemma (The full subgroup after a choice).**
Let $U'$ and the quotient coordinate be as in [quotient_step](#3_algebra/2_bimodules::lem::quotient_step). Move $w$ by the computed unit. For a fixed linear lift $u_*$ of the chosen coordinate set

$$
      z'=z+u_*,\qquad C'=\{a\in C:z'a-az'\in U'\}.
$$

Then $C',U',z'$ and the moved point satisfy the same state conditions, and $(C')^\times$ is the entire stabilizer of the chosen residue in $C^\times$.

**Proof.**

The identity belongs to $C'$ and the commutator identity for products gives closure because $U'$ is a bimodule for the **old** $C$. A unit of $C$ fixes $z'+U'$ exactly when it lies in $C'$, and its inverse lies there by [algebra](1_tools.md#3_algebra/1_tools::def::algebra). The moved point lies in the new coset. If two current points were related by $h\in C^\times$ and were moved by $g_1,g_2$, the new points are related by $g_1^{-1}hg_2$. This unit preserves $z'+U'$ and thus belongs to $(C')^\times$. All fixed data now agree, and $\dim U'<\dim U$. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::centers"></a>`lem::centers` << [def::bimodule](#3_algebra/2_bimodules::def::bimodule)

**Lemma (Only the two active centers).**
For ordinary conjugation on a nonzero simple bimodule $W$ over $S=\prod_k M_{n_k}(E_k)$ choose the unique left and right active blocks $i,j$. Put $e_k=[E_k:F]$. The calculation is polynomial over $F$ if $e_i=e_j=1$. Otherwise it uses one bimodule task over an extension of degree $m=\operatorname{lcm}(e_i,e_j)$, plus work polynomial in the given data and $m$. The new algebra is a product of full matrix algebras over the new field and the new relative module dimension is $\dim_F W$.

**Proof.**

The central projections on the left and right decompose $W$ into subbimodules. Simplicity leaves just one ordered pair of blocks. Keep their product $S_0$, retaining only one copy if $i=j$. Omitted components can be restored with identity elements.

When both centers are $F$, choose a nonzero $v_0\in E^{(i)}_{11} W E^{(j)}_{11}$, where upper indices name blocks and lower indices name matrix units. Such an element exists by multiplying a nonzero corner with matrix units. The vectors

$$
              E^{(i)}_{a1} v_0 E^{(j)}_{1b}
$$

are independent by multiplying back to isolate each coefficient. Their span is a nonzero subbimodule, hence all of $W$. This identifies the action with ordinary matrix equivalence when $i\ne j$ and similarity when $i=j$. For equivalence take the matrix in rank normal form. For similarity take a fixed ordered sum of companion blocks for the elementary divisors.

To compute these blocks, factor the characteristic polynomial. For each irreducible $f$, the successive differences of $\dim\ker f(X)^k$, divided by $\deg f$, count the blocks for $f$ of length at least $k$, by the cyclic decomposition over $F[t]$. This specifies the matrix uniquely in the chosen order. In both cases [witness](#3_algebra/2_bimodules::lem::witness) gives a unit.

In the remaining case take the degree $m$ extension $L/F$ from [algebras](1_tools.md#3_algebra/1_tools::prop::algebras). Each active $E_k\otimes_F L$ is the product of $e_k$ copies of $L$ by the distinct embeddings of $E_k$ into $L$. Apply one task to the whole $W_L$ under $(S_0)_L^\times$. When $i=j$ both actions still use the same algebra element. Descend the selected image by [descent](#3_algebra/2_bimodules::lem::descent), and obtain an $F$-witness by [witness](#3_algebra/2_bimodules::lem::witness). Scalar extension preserves the relative dimensions of the two spaces. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::sided"></a>`lem::sided` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra)

**Lemma (Successive one-sided ideals).**
Suppose a possibly nonunital finite dimensional $L$-algebra $D$ has a nilpotent ideal $I$ with $D/I$ a product of full matrix algebras over $L$, allowing the zero product. Every left ideal or right ideal, viewed as an algebra, has the same property. After any sequence of these operations, every nonzero simple unital algebra quotient is a full matrix algebra over $L$.

**Proof.**

Let $P$ be a left ideal. Its image in $D/I$ is a left ideal, separated into blocks by the central projections. In a full matrix algebra multiplication on the left by matrix units transfers any row to any position. Thus each row ranges independently over a common row space. After a change of basis by conjugation the matrices are of the form

$$
                      \begin{pmatrix} X&0\\ Y&0\end{pmatrix}.
$$

Projection to $X$ is onto a full matrix algebra with square-zero kernel. Combining the blocks and taking the preimage in $P$ gives a kernel $B$ with $B^2\subseteq I$, hence nilpotent. For right ideals transpose the matrix description. The result iterates. A nonzero simple unital quotient kills the nilpotent ideal, so it is one of the indicated blocks. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::block_size"></a>`lem::block_size` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra)

**Lemma (Simple quotients of a subalgebra).**
Let a unital algebra $C$ embed in a product $\prod_a M_{b_a}(L)$. If $C$ has a quotient $M_r(E)$ with $E/L$ a field extension, then $r[E:L]\le\max_a b_a$.

**Proof.**

Take a composition series of each natural module restricted to $C$. The ideal annihilating all the composition factors strictly lowers all the series. It is nilpotent since the sum of the natural modules is faithful. It is therefore contained in the radical and conversely the radical kills all simple modules. Thus every block of $C/J(C)$ acts nontrivially on at least one of these factors. A simple factor on which $M_r(E)$ acts nontrivially is its natural module, of $L$-dimension $r[E:L]$. It occurs in a module of dimension at most $\max_a b_a$. $\blacksquare$

---

<a id="3_algebra/2_bimodules::lem::two_sides"></a>`lem::two_sides` << [def::state](#3_algebra/2_bimodules::def::state)

**Lemma (Control of new nonsplit centers).**
In an extension call of [centers](#3_algebra/2_bimodules::lem::centers) with active sizes $n_i,n_j$ and new field $L$, consider any current subalgebra $C$ obtained from the starting algebra by the updates of [update](#3_algebra/2_bimodules::lem::update) within that call. Every simple quotient $M_r(E)$ of $C$ with $[E:L]>1$ satisfies

$$
                        r[E:L]\le\min(n_i,n_j).
$$

**Proof.**

For $i=j$ this is [block_size](#3_algebra/2_bimodules::lem::block_size). Otherwise write the starting algebra as $P\times Q$, products of full $L$-matrix algebras of sizes $n_i$ and $n_j$ respectively. On the whole bimodule $P$ acts only on the left and $Q$ only on the right. Put

$$
       K_P=C\cap(P\times0),\qquad K_Q=C\cap(0\times Q).
$$

Initially these are split products. At an update they become

$$
       K'_P=\{a\in K_P:a z'\in U'\},\qquad
       K'_Q=\{a\in K_Q:z'a\in U'\}.
$$

The first is a left ideal of $K_P$ since $(ba)z'=b(az')\in U'$ for $a\in K'_P,b\in K_P$. The second is a right ideal of $K_Q$ for the same reason on the other side. This uses stability of $U'$ under the previous algebra. Each completed inner call returns a chosen point and then uses precisely this update. Thus [sided](#3_algebra/2_bimodules::lem::sided) applies at every stage.

Both kernels are two-sided ideals of the current $C$. A surjection onto $M_r(E)$ either kills such a kernel or maps it onto the whole block. The latter contradicts [sided](#3_algebra/2_bimodules::lem::sided) when $[E:L]>1$. The map therefore factors through both projected algebras. Apply [block_size](#3_algebra/2_bimodules::lem::block_size) separately to each projection. $\blacksquare$

---

<a id="3_algebra/2_bimodules::thm::units"></a>`thm::units` << [def::bimodule](#3_algebra/2_bimodules::def::bimodule), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Theorem (Canonical conjugation on a finite bimodule).**
For any $x\in V$ there is a deterministic algorithm returning $x_*\in V$, $g\in A^\times$ and a basis of $C_A(x_*)$ such that

$$
        x_*=g^{-1}xg,\qquad (h^{-1}xh)_*=x_*\quad(h\in A^\times).
$$

With structure constants and bimodule action tables on bases, its bit cost is $(p+e+\dim_F A+\dim_F V+2)^{O(1)}$. For an algebra given by a matrix basis in an ambient matrix space, include the bit length of that representation in the polynomial bound. The complete set of witnessing units is $g C_A(x_*)^\times$.

**Proof.**

1. **Algorithm.** If given a matrix basis, first express all basis products and the identity in that basis by elimination. This costs a polynomial in the explicit input length and the field parameters and gives the same algebra in structure constants.

   Begin with the initial [state](#3_algebra/2_bimodules::def::state). With $U\ne0$ use [quotient_step](#3_algebra/2_bimodules::lem::quotient_step), performing any ordinary simple task by [centers](#3_algebra/2_bimodules::lem::centers). Use the algorithm recursively for the one extension call specified there, if needed. Move the point and continue by [update](#3_algebra/2_bimodules::lem::update) until $U=0$. At that stage the point equals the common $z$. Compose the units in order and compute the target centralizer by linear equations. For the zero module return zero and the identity. A zero unital algebra only admits the zero unital module.

2. **Bound on successive extensions.** At an extension step put

   $$
             R=\max\{e_k n_k:k\in\{i,j\},\ e_k>1\}.
   $$

   Some active degree is at least $\sqrt m$ since $m\le e_i e_j$. Thus $\min(n_i,n_j)\le R/\sqrt m$. For the next extension on the same path [two_sides](#3_algebra/2_bimodules::lem::two_sides) bounds $R_{\mathrm{next}}$ by this minimum, even if one of the old centers was already split. At the last step we still have $1\le R/\sqrt m$. All first-step values of $R$ are at most $\dim_F A$, by dimension of a simple quotient. Hence on every finite descending prefix

   $$
                         \prod_{\text{extension steps}} m
                                  \le (\dim_F A)^2 .
   $$

   Each such $m$ is at least two. This bounds depth without assuming termination of a proposed recursive call. Within a node every completed update strictly decreases the dimension of $U$. Finite depth and finite branching now give termination.

3. **Invariance and witnesses.** Induct up the finite computation. The simple tasks computed by [centers](#3_algebra/2_bimodules::lem::centers) are invariant under the ordinary conjugation and attainable over the parent field, by [descent](#3_algebra/2_bimodules::lem::descent). The shift or change of origin in [quotient_step](#3_algebra/2_bimodules::lem::quotient_step) therefore selects an attainable residue. The simultaneous state assertion in [update](#3_algebra/2_bimodules::lem::update) keeps the fixed data equal and the current points related. At termination this gives equal outputs on the original orbit. Every move uses a unit of the original algebra at that node. The transporter identity of [image](../2_groups/1_actions.md#2_groups/1_actions::def::image) gives the asserted coset.

4. **Total work.** In one node the dimensions of the successive simple quotients sum to the module dimension at that node. Each quotient creates at most one child with precisely that relative module dimension. The sum of module dimensions over any level is thus at most $\dim_F V$. Every nontrivial child has positive dimension. The number of nodes is polynomial by the depth bound.

   The relative algebra dimension never increases under taking subalgebras, quotients, active blocks or extension of scalars. The absolute field degree is at most $e(\dim_F A)^2$ along a nontrivial path. Write each new field in prime-field coordinates and the current algebra and modules on new bases. Matrices of size $m$ in [descent](#3_algebra/2_bimodules::lem::descent) are temporary and never passed to a deeper call. By [algebras](1_tools.md#3_algebra/1_tools::prop::algebras) the work per node is polynomial with a fixed exponent in the root data. Summing proves the bound. $\blacksquare$

---

<a id="3_algebra/2_bimodules::cor::subspaces"></a>`cor::subspaces` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Subspace orbits under a full unit group).**
Given a unital matrix algebra $C\le\operatorname{End}_F(T)$, one can canonize a subspace $U\le T$, or an ordered tuple of subspaces, under $C^\times$ in deterministic polynomial time with $p$ charged at value. The algorithm returns a witnessing unit and a basis of the stabilizer algebra.

**Proof.**

For $k=\dim U>0$ and $s=\dim T$, choose a row basis matrix $X$ of $U$. Use

$$
      A=M_k(F)\times C,\qquad V=M_{k\times s}(F),\qquad
      (L,c)\cdot X\cdot (R,b)=L X b.
$$

Conjugation has the form $L^{-1}Xc$. Changing the row basis is absorbed by the first factor. The row space of the image from [units](#3_algebra/2_bimodules::thm::units) is the desired target, and the second component of its witness sends $U$ there. For several subspaces take independent left matrix factors and a common right factor, and use the direct sum of the rectangles. Omit zero subspaces and put them back in their given positions. If all are zero use the identity.

For a single space compute $C_U=\{a\in C:Ua\subseteq U\}$ by linear equations. Its units are exactly the stabilizer since an invertible operator preserves dimension. For a tuple intersect these algebras. The direct sum and all equations have size polynomial in the explicit input. $\blacksquare$

---

<a id="3_algebra/2_bimodules::cor::normalize"></a>`cor::normalize` << [3_algebra/1_tools::def::algebra](1_tools.md#3_algebra/1_tools::def::algebra), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Corollary (Interleaving unit choices and external maps).**
Let $q$ choose canonical representatives of the $C^\times$-orbits of subspaces. If $h$ normalizes $C$, then $q(q(U)h)=q(Uh)$. Thus the update on normalized representatives is an action, also for projective lifts normalizing $C$.

**Proof.**

Write $q(U)=Uc$. Then $q(U)h=Uh(h^{-1}ch)$ and $h^{-1}ch\in C^\times$. A scalar discrepancy between a product of lifts and its chosen lift also belongs to $C^\times$. Apply [subspaces](#3_algebra/2_bimodules::cor::subspaces) to select representatives and retain the units used at each move. $\blacksquare$
