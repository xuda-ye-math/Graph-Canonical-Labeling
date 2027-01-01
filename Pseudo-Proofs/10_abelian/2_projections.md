---
namespace: 10_abelian/2_projections
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../3_algebra/3_solvable.md
  - ../7_vectors/6_affine.md
  - ../8_restriction/1_blocks.md
  - ../8_restriction/2_search.md
  - 1_translations.md
---

# Separating a moving affine point by the original blocks

The projected linear actions can be read on much smaller groups. For an affine action we must prove that the same local kernels kill the offsets. We use the separation argument of [YCL_10](../references.md#references::ref::YCL_10) with the original kernels before passing to a quotient.

<a id="10_abelian/2_projections::def::affine_layer"></a>`def::affine_layer` << [10_abelian/1_translations::def::translations](1_translations.md#10_abelian/1_translations::def::translations), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear)

**Definition (The simple affine feature).**
Suppose the point of [common](1_translations.md#10_abelian/1_translations::lem::common) moves. Use [moving_point](1_translations.md#10_abelian/1_translations::lem::moving_point) to obtain a moving point $v$ on a simple $\mathbb F_p\bar G$-module $V$ with action

$$
     z^g=z\rho(g)+c(g),\qquad
     c(gh)=c(g)\rho(h)+c(h),\qquad \bar G=G/S .
$$

Put $\bar K=K/S$, $M=\rho(\bar K)$ and $Z=\bar K\cap\ker\rho$. For each original block $\alpha$, let $M_\alpha$ be the image of $F_\alpha$ in $M$ under the map $K_0\to\bar K\to M$. Each $M_\alpha$ is normal in $M$, and the covariance identity is

$$
                         M_\alpha^{\rho(g)}=M_{\alpha^g}
                                        \qquad(g\in\bar G).
$$

The indices are acted on by $\bar G$. An element of $\ker\rho$ may interchange two blocks with the same associated subgroup. Use $E$ for the preimage of $S$ in $\widetilde G$ as in [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source).

---

<a id="10_abelian/2_projections::lem::translation_test"></a>`lem::translation_test` << [def::affine_layer](#10_abelian/2_projections::def::affine_layer), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (When the kernel already moves the point).**
If $c(Z)\ne0$ the search can return a strict restriction by linear equations and group operations. Otherwise $c|_{\bar K}$ factors as a cocycle $c_M$ on $M$. When $M=1$ in this latter case a selection on $P_0$ by the affine procedure suffices.

**Proof.**

The restriction to $Z$ is an additive homomorphism. Conjugation on translations gives $c(g^{-1}zg)=c(z)\rho(g)$. Thus $c(Z)$ is an invariant subspace because we work over the prime field, and if nonzero it equals $V$. Use a word in the generators of $Z$ to realize the translation $-v$.

To compute the stabilizer of zero take the kernel of $c|_Z$ and for every generator $g$ of $\bar G$ a product $gz_g$ with $c(z_g)=-c(g)$. They generate that full stabilizer since they generate modulo $Z$ and the kernel is its intersection with $Z$. Use [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) for the kernels, including the augmented linear matrices for the affine action. The point moves, so the target stabilizer is proper. Lift by [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart).

If $c(Z)=0$, elements of $\bar K$ with the same linear image have the same translation by the cocycle law. Thus $c_M$ is defined. If $M=1$ the action factors through $\bar G/\bar K=P_0$. By [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source) and [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) one can choose its target and all maps on $P_0$. The requests lift by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) with trivial extra base. Return the restriction using [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart). $\blacksquare$

---

<a id="10_abelian/2_projections::def::projections"></a>`def::projections` << [def::affine_layer](#10_abelian/2_projections::def::affine_layer)

**Definition (Quotients by differences).**
Assume $M\ne1$ and $c(Z)=0$. Put $[V,A]=\sum_{a\in A}V(a-1)$ for a subgroup $A\le M$. At each original block take the quotient map

$$
           U_\alpha=[V,M_\alpha],\qquad V_\alpha=V/U_\alpha,\qquad
           \Pi_\alpha:V\longrightarrow V_\alpha .
$$

The differences for generators span the whole difference space by expanding products and inverses. Compute the spaces and quotient maps by linear equations.

---

<a id="10_abelian/2_projections::lem::separation"></a>`lem::separation` << [def::projections](#10_abelian/2_projections::def::projections), [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks)

**Lemma (The projections separate the module).**
For $g\in\bar G$ we have

$$
           \bigcap_{\alpha\in\mathcal B}U_\alpha=0,\qquad
           U_\alpha\rho(g)=U_{\alpha^g}.
$$

**Proof.**

Transport follows from conjugation of the $M_\alpha$. Thus the intersection is a submodule of the simple $\bar G$-module $V$. It suffices to find one proper $U_\alpha$.

Order the original blocks $\alpha_1,\ldots,\alpha_b$ and define

$$
             E_0=E,\qquad E_j=E_{j-1}\cap F_{\alpha_j}.
$$

These subgroups are normal in $K_0$, and $E_b=1$ by [blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks). The commutator inclusion $[E_{j-1},F_{\alpha_j}]\le E_j$ shows that $F_{\alpha_j}$ acts trivially on the $j$th quotient in the filtration

$$
              (E_0R/R)^I\ \ge\ (E_1R/R)^I\ \ge\cdots\ge\ (E_bR/R)^I
$$

of $S^I$. Here $K_0$ fixes all row names. By [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source) the $K_0$-module $V$ is a subquotient of $S^I$. Intersect the filtration with its numerator and pass to its image modulo the denominator. This filtration need only respect $K_0$. It gives

$$
                V=T_0\ge T_1\ge\cdots\ge T_b=0,\qquad
                [T_{j-1},M_{\alpha_j}]\le T_j.
$$

At the first strict drop $T_{j-1}=V$ and $U_{\alpha_j}\le T_j<V$, as needed. $\blacksquare$

---

<a id="10_abelian/2_projections::lem::offsets"></a>`lem::offsets` << [def::projections](#10_abelian/2_projections::def::projections)

**Lemma (The same kernels kill translations).**
For $z\in M_\alpha$ one has $c_M(z)\Pi_\alpha=0$.

**Proof.**

Let $D$ be a minimal nontrivial normal subgroup of $M$. If $D\le M_\alpha$, the projected vector is fixed by $D$ by definition. Otherwise $D\cap M_\alpha=1$, so the normal subgroups commute. For $h\in D$, comparison of $zh$ with $hz$ by the cocycle law gives

$$
              c_M(z)(h-1)=c_M(h)(z-1).
$$

Since $U_\alpha$ is $M$-invariant by [separation](#10_abelian/2_projections::lem::separation), this identity shows that $D$ fixes $c_M(z)\Pi_\alpha$ in $V_\alpha$ in this case too.

The group generated by all such $D$ is the socle of $M$. It is nontrivial and characteristic in $M$, hence normal in $\rho(\bar G)$. Its fixed subspace is invariant in the simple module $V$. Since it is a nontrivial group of actual matrices, it cannot fix all of $V$. The fixed subspace is therefore zero.

The restriction of $V$ to the socle is semisimple. Indeed the translates of any simple submodule are simple by normality, and they span $V$ by simplicity. Thus the socle has no trivial constituent on $V$ or on the quotient $V_\alpha$. As $c_M(z)\Pi_\alpha$ is fixed by every $D$, it is zero. The argument still applies after a change of origin in [moving_point](1_translations.md#10_abelian/1_translations::lem::moving_point). $\blacksquare$

---

<a id="10_abelian/2_projections::lem::projected_action"></a>`lem::projected_action` << [def::projections](#10_abelian/2_projections::def::projections), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source)

**Lemma (An actual action on the local coordinates).**
The tuple $(v\Pi_\alpha)_\alpha$ is a moving equivariant feature on the original blocks. For $\beta=\alpha^g$, its arrows are

$$
        V_\alpha\longrightarrow V_\beta,\qquad
                          y+U_\alpha\longmapsto y\rho(g)+c(g)+U_\beta .
$$

The action of $\bar G_\alpha$ on $V_\alpha$, pulled back to $\widetilde G_\alpha$, factors through the image of the actual map

$$
       \widetilde G_\alpha\longrightarrow P_0\times L_\alpha^2.
$$

Its linear part has the source bound of [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source).

**Proof.**

Covariance in [separation](#10_abelian/2_projections::lem::separation) gives $(v^g)\Pi_\beta=v\rho(g)+c(g)+U_\beta$. Applying this identity twice or using the cocycle law shows composition on $V_\alpha$. The tuple separates vectors, so it moves.

On the original cover the joint map in the statement has kernel exactly $F_\alpha$. The image in $M$ of such a kernel element lies in $M_\alpha$. It fixes $V_\alpha$ pointwise, and [offsets](#10_abelian/2_projections::lem::offsets) kills its translation there. Thus the entire affine action factors through the joint image. It was already trivial on $E$ in the original presentation since it descends from $\bar G$. Neither conclusion needs inclusion of $E$ in $F_\alpha$.

For the linear source, keep $V$ as a subquotient of $S^I$ under the original simultaneous $\widetilde G$-action from [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source). Restrict this action to $\widetilde G_\alpha$, take the quotient by $U_\alpha$ and only then descend through $F_\alpha$ to the joint image. This preserves the source of degree $2s|I|$ by [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source). The joint image is a subgroup of $P\times L_\alpha^2$ and belongs to $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). $\blacksquare$

---

<a id="10_abelian/2_projections::prop::abelian"></a>`prop::abelian` << [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [10_abelian/1_translations::def::translations](1_translations.md#10_abelian/1_translations::def::translations), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (One step for a kernel with nontrivial radical).**
For $m=|I|$ a search with nontrivial solvable radical of $K$ needs at most one descent to a strictly larger denominator. Its next row set is $I$ or the original block set, acted on through $P_0$. The number of permitted local requests apart from the descent is $(s+m+d+2)^{O(1)}$. All other work and each request length are polynomial in $Q_dN$.

**Proof.**

Return immediately if $X$ is fixed. Use [translations](1_translations.md#10_abelian/1_translations::def::translations) and descend if $X/S$ moves. Otherwise use [common](1_translations.md#10_abelian/1_translations::lem::common). In the moving affine case use [moving_point](1_translations.md#10_abelian/1_translations::lem::moving_point) and [translation_test](#10_abelian/2_projections::lem::translation_test). Each terminal selection yields a proper restriction on a feature, and [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart) lifts it to $G$.

In the case left by those steps use [projected_action](#10_abelian/2_projections::lem::projected_action). Move each named block to its reference block under $\bar G$ and canonize the coordinate in the actual joint image by [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine). Lift the full answer to the original block stabilizer and project back to its image in $\bar G$. This is exact because the kernel of the latter projection already acts trivially on the coordinate. Encoding named records by [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records) gives a table in $\bar G$ with one row per original block. The tuple moves and the encoding is lossless. Descend once on this table and return the lifted restriction, with no second child.

For the bounds, $p\le d$ and the original source has degree $2sm$ by [moving_source](1_translations.md#10_abelian/1_translations::lem::moving_source). The prime dimension is at most $m\log|S|\le2m\log(s!)$. Each smaller module inherits these bounds. By [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source) the parameter for the affine cost satisfies $L\le 2sm+2$, both for the block image and for the joint images. This gives a polynomial in $Q_dN$ for the local work.

There is at most one call in the block image or at most one call per original block on its joint image. All requests from [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) lift to [local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request) by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath). The point movement tests and lifts use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation), [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) on the fixed covers. Re-encode before the descent by [alphabet](../8_restriction/2_search.md#8_restriction/2_search::lem::alphabet). This proves all the estimates. $\blacksquare$
