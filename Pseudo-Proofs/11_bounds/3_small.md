---
namespace: 11_bounds/3_small
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../2_groups/4_strings.md
  - ../3_algebra/3_solvable.md
  - ../7_vectors/6_affine.md
  - 1_local.md
  - 2_cyclic.md
---

# The number of simple factors in a chief factor

The size of a chief factor bounds the number of simple groups in that factor. Only the latter number will govern the length of the binary strings. The number of chief factors enters the total count.

<a id="11_bounds/3_small::def::chief"></a>`def::chief` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Definition (A fixed prefix of a descending chief series).**
Let $J=L/R\in\widehat\Gamma_d$ on a cover of degree $a$ and let $\ell=\lceil\log|J|\rceil$. Fix a chief series

$$
                         J=D_0>D_1>\cdots>D_h=1 .
$$

Take $k$ to be the largest number of simple factors in any one $D_i/D_{i+1}$, with $k=0$ if $J=1$. Allow any fixed subgroup of pairs in $J^2$. For double coset selection start with pairs in $A\times B$ for $A,B\le J$. At a link $D>D'$ suppose that $xD$ has been chosen canonically, $x$ is the current member and $P$ is the full subgroup of the original pairs preserving that coset. At the first link the coset is $J$ itself. Each subsequent task is to choose $xD'$ and keep the full subgroup preserving it.

---

<a id="11_bounds/3_small::lem::chief_action"></a>`lem::chief_action` << [def::chief](#11_bounds/3_small::def::chief), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [3_algebra/3_solvable::def::linear](../3_algebra/3_solvable.md#3_algebra/3_solvable::def::linear)

**Lemma (Coordinates and a source at one link).**
Fix a lift $r$ in the selected coset. In coordinates $z=xr^{-1}\in D$, the action of $(a_1,b_1)\in P$ on the next residue is

$$
          zD'\ \longmapsto\
           (z^{a_1}D')\,(a_1^{-1}r b_1 r^{-1}D').
$$

For an elementary abelian factor this is an affine action on a prime-field space of dimension at most $k$ and characteristic at most $d$. Its linear part has a permutation source on at most $2a$ points when $J$ is nontrivial.

**Proof.**

The offset is in $D$ because the pair preserves $rD=Dr$. Multiplying the moved $x$ by $r^{-1}$ gives the displayed formula. The projection to $D/D'$ is well defined by normality. On an abelian factor the first term is linear in the coordinates of [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and the second is a translation. The dimension and characteristic bounds follow from the definition of $k$ and [factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors).

For the source take the two copies of $L$ on disjoint point sets and the preimage of $P$ in $L^2$. The linear action is conjugation on the section $\widetilde D/\widetilde D'$ in the first coordinate, where tildes denote full preimages in $L$. More explicitly, both $\widetilde D\times1$ and $\widetilde D'\times1$ are normal in $L^2$. Restrict their conjugation module to the lifted pairs and then pass to $P$. This is a source as in [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), in agreement with the paired construction of [YCL_12](../references.md#references::ref::YCL_12). $\blacksquare$

---

<a id="11_bounds/3_small::lem::chief_nonabelian"></a>`lem::chief_nonabelian` << [def::chief](#11_bounds/3_small::def::chief), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A nonabelian chief factor).**
When $D/D'$ is nonabelian, the next coset and its full transporter in $P$ reduce to one binary string request under a group in $\widehat\Gamma_d$ on at most $(3kd\log d)^2$ points. Other work and request length are polynomial in $Q_dN$.

**Proof.**

The factor is a product of at most $k$ nonabelian simple groups by the chief structure in [YCL_4](../references.md#references::ref::YCL_4). Apply [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) to $D/D'$ itself. Its radical is trivial and its minimal normal subgroups are its simple direct factors.

Use [compact_product](../2_groups/4_strings.md#2_groups/4_strings::cor::compact_product) for the action of $J$ by conjugation on it. This gives a homomorphism $\kappa$ to a permutation group on at most $3kd\log d$ letters. Elements of $D'$ act trivially. For two elements in the same fixed coset modulo $D$, equality of their $\kappa$-images is equivalent to equality modulo $D'$. Indeed their ratio is in $D$ and its class in $D/D'$ must be central, hence trivial.

Thus on this fiber the permutation $\kappa(x)$ encodes $xD'$ injectively. Its action is left and right multiplication by the projected pairs. Use [graphs](../2_groups/4_strings.md#2_groups/4_strings::lem::graphs) on this letter set with all preimage kernels retained. Apply the resulting transporter in $P$ to the original member. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) the resulting coset and the stabilizer of its chosen permutation give the required full answer. The image belongs to the class by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). $\blacksquare$

---

<a id="11_bounds/3_small::lem::chief_abelian"></a>`lem::chief_abelian` << [def::chief](#11_bounds/3_small::def::chief), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Lemma (An elementary abelian chief factor).**
When $D/D'$ is elementary abelian, the next coset and its full transporter in $P$ reduce to $(d+k+2)^{O(1)}$ binary requests on sets of size $(d+k+2)^{O(1)}$ under groups in $\widehat\Gamma_d$. The local work and individual request lengths are polynomial in $Q_dN$.

**Proof.**

Use the action of [chief_action](#11_bounds/3_small::lem::chief_action) with the origin determined by the least lift in the fixed coset. The pair group $P$ is a subgroup of $J^2$ in $\widehat\Gamma_d$. We have the source bound of [source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source) and dimension at most $k$. Apply [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) to the point $zD'$.

Every external request produced there is $D(\Lambda\wr W)$ with the faithful irreducible image on a current simple module of dimension at most $k$. Its matrices are supplied over the prime field. The degree of $W$ is polynomial in $d+2$. Keep the requests in this form. Each meets [small_linear](2_cyclic.md#11_bounds/2_cyclic::def::small_linear). Use [direct](2_cyclic.md#11_bounds/2_cyclic::prop::direct) to convert it to $(d+k+2)^{O(1)}$ binary requests on sets of size $(d+k+2)^{O(1)}$.

The affine algorithm makes $(d+k+2)^{O(1)}$ double coset requests. Its source on $2a$ points bounds the local work by a polynomial in $Q_dN$. Apply [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). Move the original member by a lifted witness and keep the full stabilizer in $P$. The fixed lift identifies the chosen residue with the next coset, proving the assertion. $\blacksquare$

---

<a id="11_bounds/3_small::thm::small_order"></a>`thm::small_order` << [def::chief](#11_bounds/3_small::def::chief), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [11_bounds/1_local::def::scale](1_local.md#11_bounds/1_local::def::scale), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Theorem (A reduction to binary strings along a chief series).**
For an explicit permutation quotient $J\in\widehat\Gamma_d$ and any fixed subgroup of pairs in $J^2$, a canonical image on $J$ and the full transporter reduce to at most $h(d+k+2)^{O(1)}$ binary string requests under groups in $\widehat\Gamma_d$ on sets of size $(d+k+2)^{O(1)}$. Local work and individual request lengths are polynomial in $Q_dN$. If $k$ is short, in particular if $\ell$ is short, the entire choice including $D(J)$ takes deterministic time $(Q_dN)^{O(1)}$.

**Proof.**

When $J=1$ return the identity and the full pair group. Otherwise fix a chief series by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and choose lifts by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Starting at $D_0$, apply [chief_nonabelian](#11_bounds/3_small::lem::chief_nonabelian) or [chief_abelian](#11_bounds/3_small::lem::chief_abelian) at each link. Use [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) after each choice and retain the subgroup on the original pair cover. At the final link the chosen coset is a singleton, so its sole member is the required image. The procedure used only that the initial pair group was fixed.

There are at most $\ell$ links. Every new step starts with the original series and the current pair subgroup and member on the original cover. The temporary linear systems and coordinates of earlier steps are discarded. Summing the per-link bounds and using $\ell\le\log(a!)+1$ for the nontrivial quotient gives the local cost. The counts add over the $h$ links. When $k$ is short use [short_cost](1_local.md#11_bounds/1_local::lem::short_cost) on each domain, with the maximum of the original size and individual request size as the bound. There are polynomially many requests in $N$ since $h,k\le\ell$. $\blacksquare$
