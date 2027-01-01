---
namespace: 5_units/7_reduction
imports:
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - 1_system.md
  - 2_centers.md
  - 6_roots.md
---

# Returning to independent sides

Return to a nonzero vector in a normalized system<sup>[system](1_system.md#5_units/1_system::def::system), [normalized](1_system.md#5_units/1_system::def::normalized)</sup>. Until a restriction is returned we change this vector only by original unit corrections. At each step equivalent inputs must have identical fixed data. For **each** label relating two original inputs, including two copies of the same input, the current vectors must still admit a transition with that label in the current systems. Particular unit witnesses may change. This invariant lets us return a restriction of a relaxation as soon as its covariance is proved.

<a id="5_units/7_reduction::def::sides"></a>`def::sides` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized)

**Definition (Two projections).**

For a partition of the normalized factors and fixed letters write $H=X\times Y$, acting on disjoint parts. The original tagged sides are

$$
 \begin{aligned}
 \mathcal P&=\{(\sigma,P):P=\rho(\sigma)a,\ \sigma\in X,\ a\in A^\times\},\\
 \mathcal Q&=\{(\tau,Q):Q=\rho(\tau)b,\ \tau\in Y,\ b\in B^\times\}.
 \end{aligned}
$$

Each is a group by absorption of the projective scalars. Lifts on distinct factors commute as matrices. Indeed their commutator is a scalar and is multiplicative in either variable, giving a character on a perfect group. Hence $P,Q$ commute and the two sides together give the original transitions $x'=xPQ$, with label $(\sigma,\tau)$. Put

$$
                  D_0=\langle A,\rho(X)\rangle_F,\qquad
                  E_0=\langle B,\rho(Y)\rangle_F .
$$

These are commuting unital subalgebras on the original $V$. We use generator matrices, since a change of lift by a scalar does not affect the algebra generated.

---

<a id="5_units/7_reduction::def::stage"></a>`def::stage` << [def::sides](#5_units/7_reduction::def::sides)

**Definition (A stage of the calculation).**

Use fixed unital subalgebras $D_i\le D_0,E_i\le E_0$ and fixed spaces

$$
                         U_i=xE_i,\qquad V_i=xD_i .
$$

Here $x$ is the current vector. Let $\mathcal P_i$ be the stabilizer of $U_i$ in $\mathcal P$, and $\mathcal Q_i$ the stabilizer of $V_i$ in $\mathcal Q$. Require that they project onto $X,Y$, respectively, and their matrices belong to $D_i^\times,E_i^\times$. Write

$$
       A_i=\{a\in A:U_i a\subseteq U_i\},\qquad
       B_i=\{b\in B:V_i b\subseteq V_i\}.
$$

Require $A_i\le D_i$ and $B_i\le E_i$. All original transitions between equivalent inputs must retain their labels in transitions between the current vectors with these two stabilizers. This includes the transitions over the identity.

The kernel matrices on each side are exactly the units of the indicated preserving algebra. For example, an invertible element preserving $U_i$ into itself also preserves it onto itself, with inverse in the same finite-dimensional algebra. Conjugation by $P\in\mathcal P_i$ preserves $A$ and $U_i$, hence $A_i$ including its singular elements. The other side is the same. Generator lifts can be solved for afresh on the fixed spaces by [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) and selected in fixed coordinates by [pure](1_system.md#5_units/1_system::lem::pure). We suppress labels when writing only the matrices.

---

<a id="5_units/7_reduction::lem::project"></a>`lem::project` << [def::sides](#5_units/7_reduction::def::sides), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (Testing a cyclic space).**

Suppose $D'\le D_0$ is fixed and unital, and every original label $(\sigma,\tau)$ relating two inputs still has a transition $x'=xP Q$ with $P\in (D')^\times$ and $(\tau,Q)\in\mathcal Q$. One can test if every $\tau\in Y$ has a lift $Q$ preserving $xD'$.

If the test fails, a single request on the letters of $Y$ in dimension $m$ gives a strict restriction of the original problem. If it succeeds, the $B^\times$-class of $xD'$ is fixed across equivalent inputs. The other side uses $E'\le E_0$, $X$ and $A$.

**Proof.**

The algebra $D'$ commutes with $B$ and the lifts of $Y$. The space moves to $(xD')Q$ under the retained transition. Test the $Y$ generators for preservation modulo $B^\times$ by specified subspace operations. For any $\tau$ the condition is equivalent to

$$
                 x\rho(\tau)bd=x
             \quad\text{for some } b\in B^\times,\ d\in (D')^\times,
$$

since two generators of the same cyclic space differ by a unit by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). Hence failure means the vector with coefficients $B,D'$ on $Y$ is nonfull. An exact answer for it gives a proper coset, namely all labels to its canonical unit class. Its full inverse image in $X\times Y$ has the required covariance because $P$ is absorbed in $(D')^\times$. Only the aggregate failure matters. On success the class of $xD'$ modulo $B^\times$ is fixed by all of $Y$, so is unchanged between equivalent inputs. Exchange the sides for the other assertion. $\blacksquare$

---

<a id="5_units/7_reduction::lem::initial"></a>`lem::initial` << [def::stage](#5_units/7_reduction::def::stage), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (A strictly smaller intersection).**

One can certify fullness, return a strict restriction using one request on at most $2s/3$ letters in dimension $m$, or establish a stage with

$$
             s/3\le |\Omega_X|,|\Omega_Y|\le 2s/3,\qquad
                         \dim_F(U_0\cap V_0)<m ,
$$

where $\Omega_X,\Omega_Y$ are the two parts of the permutation domain. Success and initialization take only local work.

**Proof.**

If all generator lifts are scalar the input is full. Otherwise find a factor $G_*$ with a nonscalar lift, evaluating words for factor generators. Use the two partitions of the strict split in [YCL_14](../references.md#references::ref::YCL_14). Outside $G_*$ accumulate whole factors and fixed singletons until a part $X'$ has at least $s/3$ letters. Each contribution has size at most $s/12$, so $X'$ uses at most $5s/12$ letters. The two candidates for the $X$ side are $X'\times G_*$ and $X'$, each with the complementary $Y$ side. Both partitions have the indicated sizes.

Under a transition $x'=xPQ$, the two spaces $xE_0,xD_0$ move by the common invertible $PQ$, since each side normalizes both algebras. In particular the intersection dimension is invariant. If the larger first side gives intersection $V$, both spaces are $V$. Then $d\mapsto xd$ on $D_0$ is injective because $xd=0$ implies $(xE_0)d=0$.

If the smaller first side still spans $V$, its algebra equals $D_0$ by injectivity. The lifts of $G_*$ centralize this smaller algebra and belong to the larger one. Thus they commute with each other, contradicting nontriviality of the projective image of a perfect group with abelian image. Take the first partition with proper intersection.

Apply [project](#5_units/7_reduction::lem::project) to $D_0$ on $Y$ and to $E_0$ on $X$. Stop on first failure. Otherwise canonize $U_0=xE_0$ by $A^\times$ and $V_0=xD_0$ by $B^\times$, applying the witnesses to $x$. The first correction leaves $V_0$ unchanged and the second leaves $U_0$ unchanged. They therefore give fixed spaces. The stabilizers project fully by the tests, since pure changes conjugate the stabilizers over the same labels. For a retained transition between the corrected vectors one has

$$
                         x'E_0=U_0P,\qquad x'D_0=V_0Q.
$$

Thus the matrices lie in the required stabilizers. The algebra inclusions are immediate at this stage. $\blacksquare$

---

<a id="5_units/7_reduction::lem::regular"></a>`lem::regular` << [def::stage](#5_units/7_reduction::def::stage)

**Lemma (A common algebra with a fixed identity).**

At a stage let $M_{\mathrm{vec}}=U_i\cap V_i$ and put

$$
 D_*=\{d\in D_i:U_i d\subseteq U_i\},\qquad
 E_*=\{e\in E_i:V_i e\subseteq V_i\}.
$$

One can give $M_{\mathrm{vec}}$ a fixed algebra structure $M$ in which the current $x$ is a unit. The right and left multiplications arise from surjective homomorphisms

$$
                      \pi_D:D_*\to M,\qquad
                      \pi_E:E_*\to M^{\mathrm{op}} .
$$

The current independent sides act by $x\mapsto qxp$ with $p=\pi_D(P),q=\pi_E(Q)$ in the underlying space of $M$. Over any label their choices are independent. Their kernel images are the full unit groups of $A'=\pi_D(A_i)$ and $B'=\pi_E(B_i)$, viewed as subalgebras of $M$. Each side normalizes its kernel algebra, and unit corrections can be lifted to the original sides.

**Proof.**

Set $R=D_*|_{U_i}$. For $d\in D_i$ the condition $xd\in U_i$ is equivalent to $U_i d\subseteq U_i$, since $U_i=xE_i$ and the algebras commute. Also $xd=0$ implies $U_i d=0$. Hence $r\mapsto xr$ is a right module isomorphism $R\to M_{\mathrm{vec}}$. Use only $R,U_i,V_i$ in fixed coordinates to compute another such isomorphism $\phi$ by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Relative to the first it has the form $\phi(r)=xtr$ with $t\in R^\times$.

Transport the algebra of $R$ along $\phi$. Its identity $z=\phi(1)$ is fixed and $x$ corresponds to $t^{-1}$. Lift $t$ to a unit of $D_*$ by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). This gives $zD_i=V_i$ and $zE_i=U_i$, since the lift and its inverse preserve $U_i$ and commute with $E_i$. The first homomorphism is restriction to $U_i$ followed by $\phi$.

The action of each $e\in E_*$ on $M_{\mathrm{vec}}$ commutes with the regular right action, so is left multiplication by the value at $z$. The map $e\mapsto ze$ is onto $M_{\mathrm{vec}}$, since $zE_i=U_i$ and $ze\in V_i$ is equivalent to $V_i e\subseteq V_i$ by $zD_i=V_i$. Composition gives the opposite multiplication here.

The stage conditions put the two stabilizers inside the respective unit groups of $D_*,E_*$. The assertions about the kernel algebras follow by conjugation before projection and by lifting units through the surjections on their images. The original stabilizers can be chosen independently at each pair $(\sigma,\tau)$. With the labels retained the matrix product convention is

$$
                        (p,q)(p',q')=(pp',q'q).
$$

This construction uses no hypothesis that the tagged matrices span $M$. $\blacksquare$

---

<a id="5_units/7_reduction::lem::cut"></a>`lem::cut` << [def::stage](#5_units/7_reduction::def::stage), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (Recovering independent sides after a cut).**

Use the common algebra of [regular](#5_units/7_reduction::lem::regular). Keep the original stage systems even if temporary restrictions have linked the two sides. Suppose current vectors are obtained by pure changes in the stage stabilizers and every label relating the original inputs still admits a stage transition $x'=qxp$ with

$$
                          p\in L^\times,\qquad F1\subseteq L<M
$$

for a fixed proper unital subalgebra $L$. Then local work suffices either to return a strict restriction using one request on at most $2s/3$ letters in dimension $m$, or to establish a new stage with common dimension $\dim_F L$. Here both parts of the partition satisfy the size conditions in [initial](#5_units/7_reduction::lem::initial). A condition on $q$ instead of $p$ gives the same assertion.

**Proof.**

Take $D'=\pi_D^{-1}(L)$ inside $D_*$. In the original space we have $V'=xD'=xL$. A retained right matrix belongs to $(D')^\times$, since $\pi_D(P)=p\in L^\times$ and $\pi_D(P^{-1})=p^{-1}\in L^\times$. Thus [project](#5_units/7_reduction::lem::project) applies on $Y$ with $B,D'$. On failure return its restriction. On success choose $b\in B^\times$ taking $V'$ to a fixed representative $\widetilde V$. The equality $V'D_i=V_i$ gives

$$
                         \widetilde V D_i=V_i b.
$$

From these fixed spaces alone solve for $b_0\in B^\times$ with $(\widetilde V D_i)b_0=V_i$. Existence follows from $b^{-1}$, and [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) gives a witness using only the fixed data.

For explicit independence of the witness, replace the computed $b_0$ by the choice from [fixed_unit](../3_algebra/1_tools.md#3_algebra/1_tools::lem::fixed_unit) in $B_{\mathrm{fix}}^\times b_0$, where $B_{\mathrm{fix}}=\{a\in B:(\widetilde V D_i)a\subseteq\widetilde V D_i\}$. The coset is the entire solution set in $B^\times$ for these two fixed spaces, so this changes neither the equation nor its dependence on the fixed data.

Apply the **combined** correction $bb_0$ to $x$. It lies over the identity in $\mathcal Q_i$, hence also preserves $U_i$. The right matrix $p$ in every retained transition is unaffected. Now $V'=\widetilde V b_0$ is fixed. When $V'$ is already known to be fixed, omit this correction.

View $V'=xL$ as a right $L$-module in $M$. Compute a fixed regular module isomorphism $L\to V'$. Its value $z'$ at $1$ equals $x\ell$ for some $\ell\in L^\times$. Consequently

$$
        K=z'L(z')^{-1}=xLx^{-1},\qquad
        E'=\pi_E^{-1}(K^{\mathrm{op}})
$$

are fixed, and $xE'=Kx=xL=V'$. For any retained transition, $x'L=xL$ and $p\in L^\times$ imply $q\in K^\times$, so the original left matrix belongs to $(E')^\times$. This justifies applying [project](#5_units/7_reduction::lem::project) on $X$ with $A,E'$ and returning a restriction on failure.

On success put $D_{i+1}=D'$, $E_{i+1}=E'$ and $U_{i+1}=V_{i+1}=V'$. The new stabilizers project fully by the two tests. The first test remains full after the correction since a pure $B$-unit conjugates its stabilizer over the same labels. We have

$$
                        V'E_i=U_i,\qquad V'D_i=V_i .
$$

Thus a right matrix preserving the new space already preserves $U_i$ by commutation with $E_i$, and a left matrix already preserves $V_i$. This implication also holds for singular preserving elements of $A,B$. For $d\in D_*$ the condition $V'd\subseteq V'$ says $L\pi_D(d)\subseteq L$, or $\pi_D(d)\in L$ since $1\in L$. For $e\in E_*$ it says $\pi_E(e)K\subseteq K$ in ordinary multiplication on $M$, equivalently $\pi_E(e)\in K$. Thus both the new stabilizing matrices and their full kernel algebras lie in the required smaller algebras.

All retained transitions remain, by their $p,q$ conditions. The two new stabilizers may now be allowed independently. Their common space has dimension $\dim_F L<\dim_F M$. If the condition starts on $q$, work in the opposite algebra interchanging the two original sides, including their tests. $\blacksquare$

---

<a id="5_units/7_reduction::lem::ideal"></a>`lem::ideal` << [def::stage](#5_units/7_reduction::def::stage)

**Lemma (Cut from a nonsemisimple coefficient).**

In the common algebra $M$ let $J_M=\operatorname{rad} M$ and $W=M/J_M$, writing bars for residues. If a unital $D\le W$ has $N_0=\operatorname{rad}D\ne0$, the algebra

$$
                 L=\{z\in M:(W N_0)\bar z\subseteq W N_0\}
$$

is proper, unital and contains $J_M$. Every unit of $M$ whose residue normalizes $D$ belongs to $L^\times$.

**Proof.**

Put $I=W N_0$. If this left ideal were two-sided, semisimplicity of $W$ would give a central identity $e$ of $I$. Then $eN_0=N_0$, so the left ideal $I N_0$ contains $N_0$ and hence $I$. The reverse inclusion follows from $N_0\subseteq I$ and the left ideal property.

Iterating $I N_0=I$ contradicts nilpotence and $I\ne0$. Thus some right multiplication fails to preserve $I$. The resulting $L$ is a proper unital algebra. A normalizing residue $t$ gives $I t=W t(t^{-1}N_0 t)=I$ and the same holds for its inverse. This is the ideal calculation of [YCL_16](../references.md#references::ref::YCL_16). $\blacksquare$

---

<a id="5_units/7_reduction::prop::residue"></a>`prop::residue` << [def::stage](#5_units/7_reduction::def::stage), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (First residue of the current vector).**

At a stage from [initial](#5_units/7_reduction::lem::initial) or [cut](#5_units/7_reduction::lem::cut), set $J_M=\operatorname{rad} M$, $W=M/J_M$. We can return a strict label restriction, pass to a strictly smaller stage, or choose a common value of $x\bmod J_M$ by original pure stage units such that every label admits a lift preserving that value. In the last case all original labels between equivalent inputs are retained. Only a strict restriction can use probes, within [probes](1_system.md#5_units/1_system::def::probes). If $J_M=0$ the last outcome certifies fullness of the original input.

**Proof.**

Use [regular](#5_units/7_reduction::lem::regular). Take the component space to be all of the algebra $W$, with input $\bar x$. The right tagged system on $H=X\times Y$ consists of the possible $\bar p$ at each pair and the left system of $\bar q^{-1}$. The order of multiplication here makes both ordinary tagged groups.

The coefficient algebras start at $\overline{A'},\overline{B'}$. Their full unit groups are the kernels by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators), and the choices over a label are independent. The lifts normalize their respective algebras. Use the three parts supplied by [forest](1_system.md#5_units/1_system::lem::forest) for the component task. They need not refine the partition into $X,Y$.

At each iteration test both current coefficient algebras for semisimplicity. If one fails, [ideal](#5_units/7_reduction::lem::ideal) applies to that fixed algebra. Every retained transition has the corresponding $p$ or $q$ in $L^\times$, since membership holds also for inverses. Apply [cut](#5_units/7_reduction::lem::cut) in the original stage. Otherwise [components](6_roots.md#5_units/6_roots::thm::components) applies with $\mu=\dim_F W\le\dim_F M<m$.

A strict restriction returns immediately by the invariant on all labels. The strict inequality justifies even the single same-group restriction. The other allowances of [component_answer](2_centers.md#5_units/2_centers::def::component_answer) satisfy the second and third families of [probes](1_system.md#5_units/1_system::def::probes), using $b=t$ for a row orbit of length $t\ge2$.

On a side answer use [change_side](2_centers.md#5_units/2_centers::lem::change_side). Lift the identity-label correction through the **original** residue kernel and then the stage kernel, with inversion on the left as required by $R=\bar q^{-1}$. Thus it acts on the current vector by original pure stage units. Restrict the indicated residue system to the returned subgroup. For a returned generator matrix $T$ with new kernel algebra $A_1$, choose the representative of $A_1^\times T$ determined by $A_1,A_1 T$ using [fixed_unit](../3_algebra/1_tools.md#3_algebra/1_tools::lem::fixed_unit). Use the same rule on the left. This prevents a particular witness from entering the fixed data of the next iteration.

It may now depend on both label coordinates, but the two systems are still independent over any fixed label and are subgroups of the initial ones. Every original transition label is retained by the coset equation. Each iteration of this kind lowers the sum of the two coefficient dimensions.

If the component is full, for each label some pair of the current lifts preserves $\bar x$ after the permitted current kernel choices. These lifts are in the initial systems. The initial pure class of $\bar x$ is therefore fixed by all labels. It agrees between equivalent inputs because the input changes retained all original labels.

Canonize this class under the original $A',B'$ images, lift the witnesses back and apply them to the original vector. The common residue so obtained still has stabilizing lifts at every label by conjugation with the witnesses. The temporary subgroup restrictions can now be discarded.

When $J_M=0$ this is preservation of the actual vector by some original lift at each label. Since all changes made to the original vector were pure unit changes, the initial unit class is full. All successful operations have local cost by the strict dimension decrease and the component bound. $\blacksquare$
