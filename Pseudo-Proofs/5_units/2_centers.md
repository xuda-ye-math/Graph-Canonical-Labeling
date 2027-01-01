---
namespace: 5_units/2_centers
imports:
  - ../2_groups/1_actions.md
  - ../3_algebra/1_tools.md
  - 1_system.md
---

# A common label and moving matrix blocks

We describe an intermediate task inside a restriction calculation. The two sides have independent choices of units over a given permutation. The same endpoint can occur in many conditions. We will relax some of those conditions while keeping the actual map at every occurrence.

<a id="5_units/2_centers::def::component"></a>`def::component` << [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra)

**Definition (Semisimple coefficient systems).**

Fix a nontrivial normalized $H\le S_s$ with a partition into three independent parts as in [forest](1_system.md#5_units/1_system::lem::forest). Fix a unital finite-dimensional $F$-algebra $W$ with semisimple unital subalgebras $A,B$. Use two subgroups of $H\times W^\times$ projecting onto $H$,

$$
 \Pi_A=\{(h,a p_h):a\in A^\times,\ h\in H\},
 \qquad
 \Pi_B=\{(h,b r_h):b\in B^\times,\ h\in H\}.
$$

The $p_h,r_h$ normalize the respective **algebras**. Lifts are given on generators and the identity lifts may be taken to be $1$. These conditions give the normalizing systems of [YCL_14](../references.md#references::ref::YCL_14). Let $V\le W$ be a fixed $F$-subspace satisfying

$$
 BVA\subseteq V,\qquad r_h^{-1}Vp_h=V,\qquad
 \mu=\dim_F V\ge\max(\dim_F A,\dim_F B).
$$

The variable is $x\in V$. A transition uses the same label on both sides,

$$
        x'=R^{-1}xP,\qquad (h,P)\in\Pi_A,\quad (h,R)\in\Pi_B.
$$

For each label the lifts can be chosen independently. They give a genuine action on $B^\times x A^\times$. We call it full at $x$ if the entire group fixes that class. The vector $x$ need not be a unit.

---

<a id="5_units/2_centers::def::component_answer"></a>`def::component_answer` << [def::component](#5_units/2_centers::def::component), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Definition (Answers for a component).**

One may certify fullness, return a strict restriction on labels or return a restriction on one side projecting onto **all** labels. For the right side the last answer gives a fixed subgroup $\Pi_A^0\le\Pi_A$ over $H$, a fixed proper unital subalgebra $A_1<A$ and an element $y_x$ of $\Pi_A$ over the identity. Require

$$
 \ker(\Pi_A^0\to H)=\{1\}\times A_1^\times,\qquad
 Y(x)=y_x\Pi_A^0,\qquad Y(x')=(h,P)^{-1}Y(x).
$$

All lifts of $\Pi_A^0$ normalize $A_1$. Return lifts on the permutation generators and a basis of $A_1$. For the left side replace $A,P$ by $B,R$. Fixed data and the choice of answer type and side agree on equivalent inputs.

Only a strict label restriction may call a family of probes. In this task the allowances are measured by $\mu$.

1. A single restriction on $H$, known nonfull, of charged dimension at most $\mu$, returned directly.
2. For a row orbit of length $t\ge2$, at most $t^2$ exact requests on subgroups on the same letters of charged dimension at most $\mu/\sqrt t$. Conversion after normalization is allowed as in [probes](1_system.md#5_units/1_system::def::probes).
3. For an integer $b\ge 2^{Cs}$, at most $b^3$ exact requests on subgroups on the same letters of charged dimension at most $\mu/b^{1/16}$. Here $C\ge8$ is a sufficiently large absolute integer.
4. At most $2^{O(s)}$ exact requests on at most $3s/4$ letters of charged dimension at most $2^{O(s)}\mu$.

All other work must be local. In the first allowance the caller must supply the strict inequality between $\mu$ and its own dimension.

---

<a id="5_units/2_centers::lem::change_side"></a>`lem::change_side` << [def::component](#5_units/2_centers::def::component), [def::component_answer](#5_units/2_centers::def::component_answer)

**Lemma (Changing one side).**

When the choices over each label are independent, a side answer allows a unit change to the input and replacement of just that side by the returned subgroup. For every old transition there remains a transition with its original label. Conversely each new transition comes from an old one after undoing the changes.

**Proof.**

Suppress the identity label on $y_x$. On the right, replace $x$ by $xy_x$ and $x'$ by $x'y_{x'}$. The new right matrix is $y_x^{-1}P y_{x'}$ and the left matrix is unchanged. The coset identity puts the new tagged right matrix in $\Pi_A^0$. On the left, replace $x$ by $y_x^{-1}x$ and use $y_x^{-1}R y_{x'}$ on that side. Undoing the two unit changes gives the converse since the returned system is a subgroup. The new lifts can depend on the whole label. $\blacksquare$

---

<a id="5_units/2_centers::def::vertices"></a>`def::vertices` << [def::component](#5_units/2_centers::def::component)

**Definition (Vertices and words).**

Write $e_i$ for the primitive central idempotents of $A$, and $f_j$ for those of $B$. They give separate sets of right and left vertices. Use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) to fix matrix coordinates for each factor. At a vertex $i$ write $P(i)=K_i^{p_i}$ for its natural row space, with $K_i$ a finite extension of $F$. The corresponding factor is $\operatorname{End}_{K_i}P(i)$. A label moves $e_i$ to $p_h^{-1}e_i p_h$, and $f_j$ to $r_h^{-1}f_j r_h$. These movements and the induced isomorphisms

$$
                       \gamma_{i,h}:K_i\to K_{i^h}
$$

are genuine, since lift discrepancies are inner on the blocks. Each field isomorphism fixes $F$.

Use words $g$ in the generators and their inverses, writing $h$ for the permutation of $g$ and $p_g,r_g$ for the actual products. Use inverse lifts for inverse letters. With word subscripts one has literal multiplication, for example $p_{gg'}=p_g p_{g'}$.

---

<a id="5_units/2_centers::lem::physical"></a>`lem::physical` << [def::vertices](#5_units/2_centers::def::vertices), [def::component](#5_units/2_centers::def::component)

**Lemma (Endpoint maps on a word).**

For each word $g$ choose maps $s_{i,g}:P(i)\to P(i^h)$ implementing the block conjugations, semilinear of type $\gamma_{i,h}$ and multiplying exactly on words. A right lift $P=a p_g$ has endpoint maps $S_i=a_i s_{i,g}$, where $a_i$ denotes the block of $a$. At a fixed word one can prescribe these maps independently with the indicated field types. The same statements hold on the left for $R=b r_g$. At a word $d$ representing the identity permutation the physical identity on the right induces the scalar

$$
                         c_{i,d}=(p_d^{-1})_i s_{i,d}\in K_i^\times
$$

and on the left the formula uses $r_d$.

**Proof.**

Strip off the prescribed field map on entries. A center-fixing isomorphism of the matrix algebras in fixed coordinates is inner, with implementing matrix determined up to a scalar by the matrix units, as in [YCL_14](../references.md#references::ref::YCL_14). Use this on generators, use inverse maps at the moved vertices on inverse letters, and multiply along words. In particular

$$
       s_{i,g}^{-1}a_i s_{i,g}=(p_g^{-1}a p_g)_{i^h}.
$$

This proves the multiplication law for endpoint maps, since

$$
 (a_i s_{i,g})(a'_{i^h}s_{i^h,g'})
       =a_i(s_{i,g}a'_{i^h}s_{i,g}^{-1})s_{i,gg'} .
$$

Every map of the required type followed by $s_{i,g}^{-1}$ is linear. The invertible linear choices can be assembled in the product of the factors. For $d$, the product $p_d$ lies in $A^\times$. The physical identity has $a=p_d^{-1}$ and therefore acts on the endpoint by a linear map commuting with the full matrix algebra. This proves the scalar assertion. The left calculation uses $r_g$ with the same order of multiplication. $\blacksquare$

---

<a id="5_units/2_centers::def::leaves"></a>`def::leaves` << [def::vertices](#5_units/2_centers::def::vertices), [def::component](#5_units/2_centers::def::component)

**Definition (Leaf conditions).**

Choose a transitive orbit of $u$ vertices on one side as centers. Their ranks $p$ and field degrees $\ell=[K_i:F]$ are constant. There is a transitive set of leaves over the centers, $w$ per center, with equivariant projection. A leaf $z$ over $i$ has a fixed proper unital $F$-subalgebra $C_z<\operatorname{End}_{K_i}P(i)$ and fixed reference maps $U_{z,g}$ of type $\gamma_{i,h}$. We require

$$
 U_{z,g}^{-1}C_z U_{z,g}=C_{z^h},\qquad
 U_{z,g}U_{z^h,g'}\in C_z^\times U_{z,gg'},\qquad
 U_{z,\emptyset}=1 .
$$

The common scalar $c_{i,d}$ of [physical](#5_units/2_centers::lem::physical) must lie in $C_z^\times U_{z,d}$ for **every** leaf at $i$ and every identity word $d$. The maps need be given only for generators. Use their inverses at the moved leaves and multiply along words.

The current value is the coset $C_z^\times V_z$ with $V_z$ a $K_i$-linear unit. For every actual transition, with its particular endpoint maps $S_i$, require

$$
         C_z^\times V_z S_i=C_z^\times U_{z,g}V'_{z^h}.
$$

The prime denotes the value on the moved input. This equation is required with one and the same $S_i$ at all leaves over $i$. The condition is necessary. It may allow more maps than actual transitions.

A budget for such conditions has $v=uw$ and a fixed absolute $D_0$ with

$$
             \ell p^2\le\mu,\qquad
             \ell p^2\sqrt v\le 2^{D_0s}\mu .
$$

Here $v$ counts the leaves before forming any pairs of leaves over one center.

---

<a id="5_units/2_centers::lem::model"></a>`lem::model` << [def::component](#5_units/2_centers::def::component), [def::leaves](#5_units/2_centers::def::leaves)

**Lemma (Models of batches).**

Suppose a transitive family of batches has a fixed table of unit classes. A batch at $z$ over $i$ allows one endpoint map and independent auxiliary maps. For every actual transition over a word $g$ with label $h$, require a witness from the batch at $z$ to the moved batch at $z^h$ with endpoint exactly the given $S_i$. The same $S_i$ must work at all occurrences of $i$. Only the auxiliary maps can be chosen independently.

Assume pure canonization, prescribed-word testing and recovery of witnesses are available in local work, and that the allowed maps between objects compose on words and admit inverses.

Assume the stabilizer at the empty word is the unit group of a computable tuple $F$-algebra whose endpoint coordinate lies in $\operatorname{End}_{K_i}P(i)$. Require that maps between objects conjugate the entire stabilizer algebras. Assume the physical identity scalars can be used on the corresponding words. Then the batch can be replaced by its projected model data, preserving the leaf equation with the same actual endpoint map. The new kernel algebra is the endpoint projection of the model algebra. If proper, it gives a new leaf condition.

**Proof.**

The witness hypothesis makes the table equivariant. For every batch index choose a model by pure canonization, using [row_table](1_system.md#5_units/1_system::lem::row_table) and [pure](1_system.md#5_units/1_system::lem::pure). Since the entire table is fixed, these are identical models at each fixed index across equivalent inputs. Use only these models to select decompositions, coordinates and witnesses between models on generators. Let $U_{z,g}$ be the endpoint projection of a model-to-model witness and let $V_z$ be the endpoint projection of a witness from model to current value.

For a fixed word the maps from one model to another form the empty-word stabilizer at the source times any one witness, by composition with its inverse. The same holds from model to current value at the empty word. By the joint lifting assertion of [pure](1_system.md#5_units/1_system::lem::pure) their projections are precisely the cosets of units of the projected algebra $C_z$. Conjugacy of the whole algebras gives the first reference-map equation. Composition gives the second, including compatibility with inverse letters.

For the given actual transition use the witness with endpoint $S_i$ in the batch at $z$. Precede it by the model-to-current witness and append the inverse of the new model-to-current witness. The composite has endpoint $V_z S_i (V'_{z^h})^{-1}$. It is a model-to-model witness, proving the leaf equation. For an identity word the simultaneous scalar remains usable. In particular, conjugating the scalar by the linear model-to-current map leaves it unchanged. If a center occurs in several batches, allow independent maps in the table calculation and insert the original $S_i$ in all those batches for this argument. $\blacksquare$

---

<a id="5_units/2_centers::lem::return_side"></a>`lem::return_side` << [def::leaves](#5_units/2_centers::def::leaves), [def::component_answer](#5_units/2_centers::def::component_answer)

**Lemma (Returning to the original tagged group).**

One leaf with a proper kernel algebra at each center suffices for the corresponding side answer. The construction uses local work and no probes.

**Proof.**

Treat the right side. Write $D_i,U_{i,g},V_i$ for the resulting model data at $i$. Retain all the original freedom outside the selected orbit. On it let $\Pi_A^0$ consist of the pairs $(h,a p_g)$ satisfying

$$
                        a_i s_{i,g}\in D_i^\times U_{i,g}
                        \qquad\text{at every selected }i .
$$

For another word $dg$ over the same label one writes the same physical matrix as $a p_d^{-1} p_{dg}$. Its endpoint map becomes $c_{i,d}a_i s_{i,g}$. The model coset at $dg$ is exactly $c_{i,d}D_i^\times U_{i,g}$ by the common scalar condition and the reference composition law. Every change of word is of this form up to free cancellation. Hence the definition is independent of the word.

The multiplication rule of [physical](#5_units/2_centers::lem::physical) and the conjugacy and product laws of [leaves](#5_units/2_centers::def::leaves) give closure under products and inverses. For each generator impose $U_{i,g}$ by inserting $U_{i,g}s_{i,g}^{-1}$ in its block. This gives a lift over every generator and hence a full projection.

At the empty word the kernel is the unit group of the product of the $D_i$ and the unchanged factors. The product algebra is proper since at least one factor strictly decreases in dimension. Every tagged lift normalizes it by conjugacy of the full algebras at the endpoints.

Take $y_x$ over the identity with blocks $V_i^{-1}$ on the selected orbit and identity elsewhere. A physical pair is in $y_x\Pi_A^0$ exactly when $V_i S_i\in D_i^\times U_{i,g}$ at all selected centers. Given an actual transition over $g$ and any subsequent maps $T_{i^h}$ over $g'$, the leaf equation yields

$$
 V_i S_i T_{i^h}\in D_i^\times U_{i,gg'}
 \quad\Longleftrightarrow\quad
 V'_{i^h}T_{i^h}\in D_{i^h}^\times U_{i^h,g'} .
$$

Taking all centers proves the required covariance. On the left one uses the physical $R$ in the same calculation, since the inverse has already been included in the action on $x$. $\blacksquare$
