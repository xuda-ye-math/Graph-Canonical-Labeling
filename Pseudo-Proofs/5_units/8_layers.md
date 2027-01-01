---
namespace: 5_units/8_layers
imports:
  - ../3_algebra/1_tools.md
  - 1_system.md
  - 2_centers.md
  - 6_roots.md
  - 7_reduction.md
---

# Lifting a canonical residue

At a stage<sup>[stage](7_reduction.md#5_units/7_reduction::def::stage)</sup> we have the independent tagged lifts of [regular](7_reduction.md#5_units/7_reduction::lem::regular) and the common algebra $M$. We use the layer construction of [YCL_16](../references.md#references::ref::YCL_16), with both endpoints of a transition allowed to change. We give the argument in these coordinates because the identity of $M$ was chosen from fixed spaces, and because a temporary restriction of either coefficient system must now change both sides at once.

<a id="5_units/8_layers::def::layer"></a>`def::layer` << [5_units/7_reduction::def::stage](7_reduction.md#5_units/7_reduction::def::stage)

**Definition (Alignment at a radical power).**

Put $J_M=\operatorname{rad}M$ and $W=M/J_M$, with bars denoting the first residue. Continue at a stage of common dimension strictly less than $m$, with each side using between $s/3$ and $2s/3$ letters as obtained by [initial](7_reduction.md#5_units/7_reduction::lem::initial). At an integer $r\ge1$ suppose $x\bmod J_M^r$ is common across equivalent inputs, obtained by original pure stage units, and has a stabilizing stage lift over every label. The original transition labels are all retained. Use a fixed linear section to lift the common value to $c\in M^\times$. It is a unit because the residue is invertible and $J_M$ is nilpotent. Set

$$
                u=c^{-1}x,\qquad q_c=c^{-1}qc,\qquad B_c=c^{-1}B'c .
$$

Then $u\equiv1\bmod J_M^r$. Let $\Gamma$ consist of the tagged stage lifts with $q_c p\equiv1\bmod J_M^r$, acting by $u\mapsto q_c u p$. Its product on the displayed matrices is $(p,q_c)(p',q'_c)=(pp',q'_c q_c)$. Use

$$
     \mathcal R=\{(a,b)\in A'\times B_c:a-b\in J_M^r\},
     \qquad C=\{\bar a:(a,b)\in\mathcal R\}\le W .
$$

The tuple algebra uses ordinary multiplication in both coordinates.

---

<a id="5_units/8_layers::lem::alignment"></a>`lem::alignment` << [def::layer](#5_units/8_layers::def::layer)

**Lemma (Tagged generator lifts).**

The group $\Gamma$ projects onto $H$ and contains every current transition between the aligned values. Its kernel matrices are $(a,b^{-1})$ for $(a,b)\in\mathcal R^\times$. Every first kernel residue in $C^\times$ can be realized. One can find lifts over the permutation generators and all these unit witnesses in polynomial time. Every $\bar p$ normalizes $C$.

**Proof.**

The congruence defines the stabilizer of $1$ in the quotient, and the projection hypothesis gives full projection. Both aligned endpoints are one there, so a label between the original inputs still has a lift in this stabilizer. The kernel description follows from the independent stage kernels and the matching congruence. Unit lifting in the joint algebra by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) gives every unit of its image $C$.

For a prescribed label choose any independent stage lifts $p_*,q_{c,*}$ there. Preceding them by $(a,b^{-1})$ with $a\in(A')^\times,b\in B_c^\times$ amounts to solving

$$
                     b^{-1}a\equiv q_{c,*}^{-1}p_*^{-1}\pmod{J_M^r}.
$$

At this point the two units need not agree modulo $J_M^r$. Use [pure](1_system.md#5_units/1_system::lem::pure) on the regular space of the quotient at the vector $1$, with independent left and right multiplication by the coefficient images. Lift the two units independently to the original stage. All lifts in a given label fiber differ by a kernel member. For a member of $\Gamma$ the action by conjugation on the joint kernel algebra is

$$
                       (a,b)\longmapsto(p^{-1}ap,q_c b q_c^{-1}).
$$

The individual algebras are preserved and the congruence is preserved because $q_c\equiv p^{-1}\bmod J_M^r$. Reducing to $W$ proves the last assertion. $\blacksquare$

---

<a id="5_units/8_layers::def::quotient_layer"></a>`def::quotient_layer` << [def::layer](#5_units/8_layers::def::layer)

**Definition (Two copies of the common residue).**

The layer $J_M^r/J_M^{r+1}$ alone loses the identity. Retain it together with both coefficient actions and factor out differences attainable by corrections of first residue one. All spaces in this construction are fixed for this layer. In

$$
             R_0=M/J_M^{r+1},\qquad
             I=J_M^r/J_M^{r+1},\qquad J_*=J_M/J_M^{r+1},
$$

let $N_r$ be the preimage of the intersection of the two coefficient images of $A',B_c$ in $R_0/I$. Let $A_N,B_N$ be their respective images in $R_0$ intersected with $N_r$. Set

$$
               K_r=(A_N\cap J_*)+(B_N\cap J_*),\qquad
               Z_r=N_r/K_r .
$$

Write $[z]_r$ for the image of $z$ in this quotient, also allowing a lift in $M$ as the argument.

---

<a id="5_units/8_layers::lem::two_embeddings"></a>`lem::two_embeddings` << [def::quotient_layer](#5_units/8_layers::def::quotient_layer)

**Lemma (The action on the quotient).**

The algebra $Z_r$ has two unital embeddings $j_L,j_R$ of $C$ from $B_N,A_N$, respectively, and a common left inverse $\pi:Z_r\to C$. The charged dimension satisfies

$$
           \dim_F C\le\dim_F Z_r\le\dim_F C+\dim_F I\le\dim_F M.
$$

There is a genuine linear right action $T_g$ of $\Gamma$ with

$$
 \begin{aligned}
      [z]_r T_g&=[q_c z p]_r,\qquad \alpha_g(a)=\bar p^{-1}a\bar p,\\
      \pi(v T_g)&=\alpha_g(\pi(v)),\\
      \big(j_L(b)vj_R(a)\big)T_g
           &=j_L(\alpha_g(b))(vT_g)j_R(\alpha_g(a)).
 \end{aligned}
$$

Here $v\in Z_r$ and $a,b\in C$. A kernel element with first residue $a$ acts by $v\mapsto j_L(a^{-1})v j_R(a)$.

**Proof.**

We have $N_r=A_N+I=B_N+I$. Since $I J_*=J_* I=0$, both summands defining $K_r$ are two-sided ideals of $N_r$. For example, multiplying an element of $A_N\cap J_*$ on either side by $n=a+z$ with $a\in A_N,z\in I$ only uses the $a$ term.

The first residue of $N_r$ is exactly $C$, since a pair agreeing modulo $J_M^r$ is exactly what is required to lift its class in $R_0/I$ to both coefficients. Both $A_N$ and $B_N$ map onto $C$, and their zero-residue elements disappear in the quotient. Their images give the stated embeddings, and the remaining kernel of reduction $\pi$ is the image of $I$. This proves the dimension bounds.

Modulo $I$ the map $z\mapsto q_c z p$ is conjugation by $p$. It preserves the intersection of the coefficient images by [alignment](#5_units/8_layers::lem::alignment). On $A_N\cap J_*$ one can replace $q_c$ by $p^{-1}$ because their difference is in $I$. On $B_N\cap J_*$ one can similarly replace $p$ by $q_c^{-1}$. Thus both ideals are preserved, with equality by inverse lifts. The product rule gives a genuine action on the quotient.

For lifts of the two coefficients, in $R_0$ the relevant identity is

$$
                 q_c b z a p=(q_c b q_c^{-1})(q_c z p)(p^{-1}a p).
$$

The outer factors reduce through their own embeddings with the same $\alpha_g$. This proves the bimodule identity. The kernel formula follows directly from the pair $(a_*,b_*^{-1})$ in [alignment](#5_units/8_layers::lem::alignment), since those coefficients belong to the two defining algebras with common residue. The proof uses only the displayed compatibility with multiplication on the two sides. It allows distinct embeddings and retains the value of $[1]_r T_g$ as a moving vector. $\blacksquare$

---

<a id="5_units/8_layers::lem::correction"></a>`lem::correction` << [def::quotient_layer](#5_units/8_layers::def::quotient_layer)

**Lemma (Both ends may vary).**

For $u,u'\equiv1\bmod J_M^r$ and a tagged $g\in\Gamma$, the equality $[u]_r T_g=[u']_r$ holds if and only if one can append to $g$ a kernel lift of first residue one to get $q_c u p\equiv u'\bmod J_M^{r+1}$ with the corrected matrices. Such a correction is computable in polynomial time.

**Proof.**

In $R_0$ put $\delta=q_cup-1\in I$. Under the equality in $Z_r$, solve linear equations for

$$
            \eta=u'-q_cup=a_0-b_0\in I\cap K_r,\qquad
            a_0\in A_N\cap J_*,\quad b_0\in B_N\cap J_* .
$$

Neither $a_0$ nor $b_0$ need belong to $I$. Using $I J_*=J_* I=0$ gives

$$
         (1+\delta)(1+a_0)=1+\delta+a_0
                           =(1+b_0)(1+\delta+\eta).
$$

Lift $a_0,b_0$ to $A',B_c$. They have zero first residue and agree modulo $J_M^r$, so the two units $1+a_0,1+b_0$ lift as a pair in $\mathcal R^\times$ with first residue one. Appending the corresponding kernel element multiplies the transformed value on the left by $(1+b_0)^{-1}$ and on the right by $1+a_0$. This gives $u'$ in $R_0$. Conversely the kernel formula of [two_embeddings](#5_units/8_layers::lem::two_embeddings) makes every such correction trivial on $Z_r$. $\blacksquare$

---

<a id="5_units/8_layers::def::current_group"></a>`def::current_group` << [def::quotient_layer](#5_units/8_layers::def::quotient_layer)

**Definition (Retained lifts in a layer).**

Maintain $\Gamma_0\le\Gamma$ projecting onto $H$ with specified generator lifts, retaining all original labels between equivalent current inputs. Its kernel consists of exactly the kernel lifts of $\Gamma$ with first residue in $C_0^\times$ for a fixed unital subalgebra $C_0\le C$. All first residues $\bar p$ of $\Gamma_0$ normalize $C_0$. Start with $\Gamma,C$. In particular every such subgroup contains all corrections of [correction](#5_units/8_layers::lem::correction).

---

<a id="5_units/8_layers::lem::matrices"></a>`lem::matrices` << [def::current_group](#5_units/8_layers::def::current_group), [5_units/2_centers::def::component](2_centers.md#5_units/2_centers::def::component)

**Lemma (A faithful matrix realization).**

If $C,C_0$ are semisimple, there are a faithful algebra representation $a\mapsto R_a$ of $C$, a linear injection $\lambda$ of $Z_r$ and a genuine representation $S_g$ of $\Gamma$ in one explicit matrix algebra. They satisfy

$$
 \begin{aligned}
     R_b\lambda(v)R_a&=\lambda(j_L(b)vj_R(a)),\\
     S_g^{-1}\lambda(v)S_g&=\lambda(vT_g),\\
     S_g^{-1}R_aS_g&=R_{\alpha_g(a)} .
 \end{aligned}
$$

A kernel member with first residue $a$ has image $R_a$. Using $\lambda(Z_r)$ as the component space, take both tagged systems to be the image of $\Gamma_0$ by $g\mapsto(h,S_g)$ with the original label $h$. With independent choices at one label, transitions from $\lambda([u]_r)$ to $\lambda([u']_r)$ for aligned endpoints are equivalent to actual transitions in $\Gamma_0$ modulo $J_M^{r+1}$ at that label.

**Proof.**

Set $P_0=W$ as a right $C$-module and $Q_0=W\otimes_C Z_r$ using $j_L$ for balancing. Let $R_a$ be right multiplication on both summands of $P_0\oplus Q_0$, using $j_R$ on $Z_r$. It is faithful on $P_0$.

Let $\lambda(v)$ take $l\in P_0$ to $l\otimes v$ and vanish on $Q_0$. The inclusion $C\hookrightarrow W$ splits as right $C$-modules by semisimplicity. Tensoring a retraction takes $1\otimes v$ back to $v$, giving injectivity. Balancing gives

$$
                         lb\otimes v j_R(a)=l\otimes j_L(b)vj_R(a).
$$

Define $S_g$ on the two summands by

$$
                 l\longmapsto l\bar p,\qquad
                 l\otimes v\longmapsto l\bar p\otimes(vT_g).
$$

Since $(lb)\bar p=(l\bar p)\alpha_g(b)$, the bimodule identity of [two_embeddings](#5_units/8_layers::lem::two_embeddings) makes this well-defined on the balanced tensor product. The pair law and the action $T$ give a representation. Applying the inverse on $P_0$, then $\lambda(v)$ and then the forward action on $Q_0$ proves the second equation. The right coefficient identity in [two_embeddings](#5_units/8_layers::lem::two_embeddings) gives the third one. For a kernel element,

$$
                  la\otimes j_L(a^{-1})v j_R(a)=l\otimes v j_R(a).
$$

Thus the entire fiber of the image of $\Gamma_0$ at a fixed lift $g$ over $h$ consists of the matrices $R_a S_g$ for $a\in C_0^\times$, with that label. The summand $P_0$ distinguishes first residues even when their action on $Z_r$ alone has a kernel.

Use the ambient endomorphism algebra with both coefficients $R(C_0)$. The equations imply coefficient stability and stability under the paired lifts. The component dimension is exactly $\dim_F Z_r$, at least $\dim_F C_0$. The tensor product, its quotient coordinates and the ambient matrices have polynomial dimension and can be computed by linear algebra.

For $a,b\in C_0^\times$ the independent choice equation is

$$
              (R_b S_g)^{-1}\lambda([u]_r)R_a S_g
                           =\lambda([u']_r).
$$

Use injectivity and the first two equations, then apply $\pi$. Both endpoints reduce to one. The resulting equality is

$$
                          \bar p^{-1}b^{-1}a\bar p=1.
$$

Hence $a=b$. Realize it by one joint kernel lift through $\mathcal R^\times$ using [alignment](#5_units/8_layers::lem::alignment). This lift belongs to $\Gamma_0$. Precede $g$ by it, then use [correction](#5_units/8_layers::lem::correction) inside $\Gamma_0$ to realize the next congruence. Conversely any actual transition there has a common matrix on both sides and gives the independent equation. This proves equivalence on each label without requiring any equality of the two original coefficient lifts. $\blacksquare$

---

<a id="5_units/8_layers::prop::advance"></a>`prop::advance` << [def::current_group](#5_units/8_layers::def::current_group), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (Advancing one layer).**

In local work, with an allowed family of probes only on return of a strict label restriction, one can return such a restriction, make a strict stage cut, or obtain the hypothesis of [layer](#5_units/8_layers::def::layer) at $r+1$. The choice is invariant under equivalent inputs and all original transition labels survive the pure changes.

**Proof.**

Start with the fixed data of [alignment](#5_units/8_layers::lem::alignment) and [two_embeddings](#5_units/8_layers::lem::two_embeddings). If the current $C_0$ has nonzero radical, use [ideal](7_reduction.md#5_units/7_reduction::lem::ideal) with this algebra inside $W$. Every retained right matrix $p$ belongs to $L^\times$. Moreover $xL=cL$ since $u\equiv1\bmod J_M^r$ and $J_M\subseteq L$. Apply [cut](7_reduction.md#5_units/7_reduction::lem::cut). This also handles the case when $C$ itself fails the semisimplicity test on entry.

Otherwise $C,C_0$ are semisimple. Apply [components](6_roots.md#5_units/6_roots::thm::components) with the two identical systems of [matrices](#5_units/8_layers::lem::matrices) and input $t=\lambda([u]_r)$. Every actual transition is in the relaxed component, with the same label, so a strict label restriction applies directly. The charged dimension satisfies

$$
                  \mu=\dim_F Z_r\le\dim_F M<m.
$$

Consequently the component allowances give the permitted probes, including the single strict dimension drop. This call can require probes only when it ends the layer calculation with a strict label restriction.

Suppose the component returns a side coset $Y(t)=y_t\Pi'$ on either side. Write $y_t=R_a$ with identity label. Use [alignment](#5_units/8_layers::lem::alignment) to take a joint kernel lift $g_t$ of first residue $a$. It belongs to $\Gamma_0$. Apply it on **both** sides, changing $u$ to $q_{c,t}u p_t$ and applying the corresponding pure stage changes to the original vector. Its new component vector is $\lambda([u]_r T_{g_t})$. This update need not agree with multiplying just one side of $t$ by $R_a$.

For a retained actual transition $g$ between the two current vectors the new transition is $g_t^{-1}g g_{t'}$. In both component systems its matrix is the same, with the original label. The side covariance puts that pair in $\Pi'$, since

$$
                     y_t^{-1}(h,S_g)y_{t'}\in\Pi'.
$$

Keep the subgroup and algebra

$$
       \Gamma_1=\{g\in\Gamma_0:(h,S_g)\in\Pi'\},
       \qquad C_1=\{a\in C_0:R_a\text{ belongs to the returned kernel algebra}\}.
$$

The full preimage projects onto $H$, since $\Pi'$ is inside the tagged image and projects onto $H$. Its kernel is precisely the original kernel of $\Gamma$ restricted by first residue in $C_1^\times$. It still includes every first-residue-one correction. The last conjugation equation of [matrices](#5_units/8_layers::lem::matrices) and faithfulness give normalization of $C_1$ and strict decrease of its dimension.

For each generator first select the representative of its returned matrix fiber by [fixed_unit](../3_algebra/1_tools.md#3_algebra/1_tools::lem::fixed_unit). Divide this representative on the right by the stored $S_g$ over that label. Read the resulting $R_b$ on $1\in W$, and precede $g$ by a joint kernel lift of $b$ computed in fixed coordinates. This computes the required lifts from fixed target data. The same procedure supplies $g_t$ for the input-dependent correction. The updated $u$ is still one modulo $J_M^r$. Repeat in the smaller subgroup, with all hypotheses of [current_group](#5_units/8_layers::def::current_group).

If the component is full, [matrices](#5_units/8_layers::lem::matrices) gives a stabilizing lift over every label modulo $J_M^{r+1}$ for the current $u$. Undo the alignment to obtain this assertion for $x$. The original pure stage class in $M/J_M^{r+1}$ is then fixed by all labels. It is common across equivalent inputs by the retained transitions.

Canonize in that quotient under the original $A',B'$ units, lift the witnesses by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) and apply them on the original space. This gives a common value and preserves every label by conjugating transitions with the two changes. Discard all temporary restrictions. The new value need not reduce to the formerly chosen representative. The next alignment starts again with the original independent systems and the new common value.

Each temporary restriction lowers $\dim_F C_0$ strictly. All fixed constructions use polynomial-size local algebras and the successful iterations use no probes. This proves the cost and the invariant. $\blacksquare$

---

<a id="5_units/8_layers::prop::normalized_answer"></a>`prop::normalized_answer` << [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system), [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Proposition (Restriction on a normalized group).**

For a nontrivial normalized group, the vector restriction task admits a uniform deterministic reduction within the local bound and probe allowances of [probes](1_system.md#5_units/1_system::def::probes).

**Proof.**

Handle $x=0$ immediately. Use [initial](7_reduction.md#5_units/7_reduction::lem::initial) for a strict intersection or an answer. At each stage apply [residue](7_reduction.md#5_units/7_reduction::prop::residue) and then [advance](#5_units/8_layers::prop::advance) for the successive nonzero radical powers, restarting at a new stage whenever [cut](7_reduction.md#5_units/7_reduction::lem::cut) is used. If a radical power vanishes, the current congruence is equality in $M$. Thus every label admits an actual stabilizing lift on the current vector.

This implies fullness at the input, since all vector changes have used original pure units. Every strict label restriction is covariant at the input because each original label between two inputs has survived between the current vectors. Fullness and the selected procedures are determined on the whole orbit.

There are at most $m$ strict stage cuts by [regular](7_reduction.md#5_units/7_reduction::lem::regular) and [cut](7_reduction.md#5_units/7_reduction::lem::cut). At a fixed stage the first residue has at most $2m$ strict coefficient decreases. There are at most $m+1$ radical powers before zero by nilpotence and strict decrease of the nonzero powers. At each layer there are at most $m$ temporary decreases. All success steps are local. Only a terminating strict restriction can require probes. The projection tests use at most one exact request on at most $2s/3$ letters in dimension $m$.

For a component, its single same-group restriction decreases dimension strictly and returns immediately. Its requests on an orbit of size $t\ge2$ obey the second family with $b=t$, since $\mu/\sqrt t\le m/t^{1/16}$. Its large-level and small-root requests obey the other bounds directly. These assertions use the original field as base at this call. This proves the reduction without assuming a solution on the initial group. $\blacksquare$
