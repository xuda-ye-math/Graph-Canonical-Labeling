---
namespace: 5_units/4_paths
imports:
  - 1_system.md
  - 2_centers.md
  - 3_rectangles.md
---

# Paths with prescribed field maps

Assume that the rectangle table is fixed and every nonzero edge has two full projections. Use [edge_maps](3_rectangles.md#5_units/3_rectangles::lem::edge_maps) throughout. The path calculation below uses the last-edge construction of [YCL_15](../references.md#references::ref::YCL_15). Here the comparison is between a variable input and any of its translates, so the coefficients used for each new action must already be fixed.

<a id="5_units/4_paths::def::paths"></a>`def::paths` << [5_units/3_rectangles::def::edge_model](3_rectangles.md#5_units/3_rectangles::def::edge_model), [5_units/2_centers::def::vertices](2_centers.md#5_units/2_centers::def::vertices)

**Definition (Path products and length stages).**

Paths may repeat edges and vertices. For a path $Q$ from $v$ to $w$ write $M_Q$ for the ordered product of the actual edge maps. Two such invertible maps are proportional if their field types agree and they differ by a scalar at the output. For a word $g$ of label $h$ write

$$
              L_g(Q)=\prod_{e\in Q}(M_{e^h}\lambda_{e,g}).
$$

Use $L'_g$ for this expression on a second input. The endpoint equation on a path is $M_Q S_w=S_v L'_g(Q)$ by cancellation at the internal vertices. Fix a shortest path $C_{vw}$ for each reachable ordered pair, empty on the diagonal, by the fixed graph coordinates.

At the beginning of stage $k\ge1$ the following conditions hold for paths of length at most $k-1$ with the same endpoints.

- The path products are proportional and all their ratios are individually fixed across equivalent inputs.
- For every word $g$, the equality $M_Q=M_R a$ implies $L_g(Q)=L_g(R)\gamma_{w,h}(a)$.

At length zero both conditions hold. The second condition refers to the current input on both sides.

---

<a id="5_units/4_paths::lem::options"></a>`lem::options` << [def::paths](#5_units/4_paths::def::paths)

**Lemma (Shortening a moved prefix).**

At stage $k$ use these options from $v$ to $w$.

- Keep the old path $C_{vw}$, marked as old, when its length is at most $k-1$.
- For each last edge $e:z\to w$ with $\operatorname{dist}(v,z)\le k-1$ include $C_{vz}e$, marked by $e$.

The indices $l$ of the options move by endpoints and marks. Put $M_l$ equal to their actual products. One can compute fixed scalars $\mu_{l,g}$ satisfying

$$
 \begin{aligned}
             L_g(l)&=M_{l^h}\mu_{l,g},\\
          \mu_{l,gg'}&=\mu_{l^h,g'}\gamma_{w^h,h'}(\mu_{l,g}),\\
               M_l S_w&=S_v M'_{l^h}\mu_{l,g}.
 \end{aligned}
$$

For an identity word $d$ one has $M_l c_{w,d}=c_{v,d}M_l\mu_{l,d}$. Storing only option products, ratios and shorter prefix rules suffices.

**Proof.**

For the old path, move its edges, pass every output scalar to the end and replace the resulting path by the chosen shortest path with those endpoints. The replacement ratio is fixed by the stage assumption. For a marked last edge do the same just on the prefix. If the prefix gives $M_{C_{v^h z^h}} b$, the new scalar is

$$
                    \theta_{e^h}(b)\lambda_{e,g},
$$

where $\theta_{e^h}$ is the field type of the moved last edge. This proves the first equation with fixed coefficients even though the chosen shortest paths need not be invariant as paths.

For two successive movements, the old replacement $M_Q=M_R a$ remains valid after the second movement with $a$ changed by the endpoint field isomorphism. This is exactly the second stage assumption. In a last-edge replacement the two ways of moving the scalar agree because

$$
          \gamma_{w^h,h'}\big(\theta_{e^h}(b)\big)
             =\theta_{e^{hh'}}\big(\gamma_{z^h,h'}(b)\big).
$$

The identity of field maps follows from the model edge equation. Together with the word product rule for $\lambda$, this proves the second equation. The third follows from the path equation since the coefficients computed on the second input are the same. Use the physical identity for the last assertion.

Any path of length at most $k$ is old or can be reduced by replacing the prefix before its last edge. The required prefix ratios can be computed for a given path from left to right, keeping a shortest prefix and one output scalar, applying the next edge field map at every step. In particular the calculation on generator images of the chosen paths has polynomial size. The product rule allows evaluation on straight-line words. $\blacksquare$

---

<a id="5_units/4_paths::lem::ratios"></a>`lem::ratios` << [def::paths](#5_units/4_paths::def::paths), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Lemma (The proportional stages).**

In local work and without probes one can return a strict label restriction, advance the stage when all options at each pair are proportional, or identify a fixed orbit of pairs with nonproportional options. If the stage advances through the number of vertices, the component is full.

**Proof.**

Mark every ordered pair carrying options by whether all its options are proportional. The mark moves by the endpoint permutation by [options](#5_units/4_paths::lem::options). If the marks are nonfixed, use [row_table](1_system.md#5_units/1_system::lem::row_table) on the marks. If they are fixed and any pair fails, its whole orbit is fixed as a set across equivalent inputs. Otherwise, for ordered options $l,n$ with common endpoints write $M_l=M_n a$. The last transition equation of [options](#5_units/4_paths::lem::options) gives the movement of the ratio as

$$
         (l,n,a)\longmapsto
         (l^h,n^h,\mu_{n,g}\gamma_{w,h}(a)\mu_{l,g}^{-1}).
$$

On an identity word the two $\mu$ values coincide, since the two field types agree and the physical identity uses the same endpoint scalars. The product rule thus makes the ratio action genuine on labels. The stabilizer of the option pair has a cyclic field image. The kernel of that image acts by multipliers in a field and so has abelian image. By the abelian image bound of [YCL_14](../references.md#references::ref::YCL_14) the orbit of the ratio under the stabilizer of the reference pair of options has size at most $2^{2s}$. Use the orbit calculation in [row_table](1_system.md#5_units/1_system::lem::row_table), with no enumeration of the field. A nonfixed table gives the required restriction.

In a fixed table all these ratios are individually fixed across equivalent inputs. The ratio transformation says exactly that

$$
           M_{l^h}\mu_{l,g}
               =M_{n^h}\mu_{n,g}\gamma_{w,h}(a).
$$

For general paths of length at most $k$, replace the prefixes as in [options](#5_units/4_paths::lem::options). A replacement by a shorter prefix times $b$ remains valid after movement with output scalar transported by the field map, by the old assumption. Passing through the last edge preserves this rule by the identity of field maps in that proof. Thus the two stage conditions extend to length $k$.

Let $k$ reach the number of vertices. Fix any label and word. On each connected component choose a root $v$ and any invertible root map $S_v$ of the required field type to the moved root. Set

$$
                       S_w=M_{C_{vw}}^{-1} S_v L_g(C_{vw}).
$$

The field identities on the edges give the prescribed type at $w$. If a path $Q$ of length at most $k$ from $v$ to $w$ has product $M_{C_{vw}}a$, it gives the same value because the output scalar moves through $S_w$ as $\gamma_{w,h}(a)$. In particular a shortest path to a neighbor followed by one edge gives the same value.

Hence all the edge equations hold simultaneously. Isolated vertices can be mapped freely. By [physical](2_centers.md#5_units/2_centers::lem::physical) we can realize these maps in the two unit systems, and the converse in [edge_maps](3_rectangles.md#5_units/3_rectangles::lem::edge_maps) then gives an actual stabilizing transition for the label. This proves fullness. $\blacksquare$

---

<a id="5_units/4_paths::def::failure"></a>`def::failure` << [def::paths](#5_units/4_paths::def::paths)

**Definition (A first failure of proportionality).**

Suppose the marks are fixed and some pair has nonproportional options at stage $k$. Choose such a pair orbit in fixed order. We may reverse direction to make $|w^H|\ge|v^H|$, where $v,w$ are the first and last vertices. Indeed reverse paths have inverse products and remain nonproportional. Replacing their proper prefixes by shortest paths only changes output scalars. Let $t$ be the size of the resulting ordered pair orbit. At a pair let $\theta_l:K_v\to K_w$ be the type of $M_l$, fixed by the model types. Define the row

$$
     z_{vw}=(M_l)_l\ \in\
     Z_{vw}=\bigoplus_l\operatorname{Hom}_{\theta_l}(P(v),P(w)).
$$

Use all endpoint linear units acting simultaneously by $M_l\mapsto A^{-1}M_l B$ for this pair, independently between different pairs.

---

<a id="5_units/4_paths::lem::pair_action"></a>`lem::pair_action` << [def::failure](#5_units/4_paths::def::failure), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::system](1_system.md#5_units/1_system::def::system)

**Lemma (Dimension and movement of a pair row).**

The dimension of $Z_{vw}$ over $F$ is at most $\mu/\sqrt t$. The pair rows form a genuine table of unit classes. A nonfixed table gives a strict restriction using the first or second allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer). The conversion at a normalized stabilizer gives a vector system with its original labels.

**Proof.**

The distance of a failing pair is $k$. Otherwise some product of a length $k$ path would fail to be proportional to the shortest product, since all shorter paths already agree up to scalars. Bipartiteness gives a shortest path of length at most $k-2$. Adjoin the inverse last edge of the length $k$ path to this shortest path.

The result and the length $k-1$ prefix have proportional products, giving a contradiction upon adjoining the last edge. In particular $v\ne w$, there are no old options and at most $\deg(w)$ last edges. The vertices in $w^H$ are on the same side, so their incidences are disjoint as sets of unoriented edges. Each costs at least $\ell p^2$ dimensions by [edge_maps](3_rectangles.md#5_units/3_rectangles::lem::edge_maps). Since $t\le |v^H||w^H|$,

$$
           \dim_F Z_{vw}=(\#\text{options})\ell p^2
              \le \mu/|w^H|\le\mu/\sqrt t .
$$

For a word over $h$ take any endpoint maps $S_v^0,S_w^0$ of the indicated field types and move an arbitrary tuple $N$ by

$$
              (N^h)_{l^h}=(S_v^0)^{-1}N_l S_w^0\mu_{l,g}^{-1}.
$$

Changing the endpoint choices changes only the common pure corrections. The types agree by the edge field identities. The product rule in [options](#5_units/4_paths::lem::options) gives composition on classes. At an identity word choose the common physical identity scalars. Their equation for $M_l$ holds also for every map of the same type, since a scalar at the source crosses any such map by $\theta_l$. Therefore identity words act trivially. The resulting table is equivariant for current values. Specified-label tests are pure unit calculations after the prescribed movement.

For a nonfixed table move to a reference pair and use its stabilizer. On a normalized subgroup of this stabilizer use [signs](3_rectangles.md#5_units/3_rectangles::lem::signs) on the two fixed endpoints. Adjacent vertices need not be fixed. Endpoints on one side are distinct blocks and admit independent adjustments. We explain why the changes of lifts still describe exactly the same row action modulo units.

Multiplying a physical lift at the source by a block unit and making the same change to its implementing map leaves the endpoint map for a given physical transition unchanged, by the inverse change to its free coefficient. Choosing a different implementation of the same block isomorphism then replaces $S_i$ by $S_i\eta_{i,g}$ for a fixed output scalar. These rules extend on words by composition. Rewriting the path equation changes the scalar to

$$
               \mu_{l,g}\eta_{w,g}
                           \theta_{l^h}(\eta_{v,g})^{-1}.
$$

The internal endpoint scalars cancel. One can equivalently recompute from the fixed model edges and the fixed shorter path ratios. The same replacement rule holds for every path with that field type, so all previous proportional replacements are preserved. The resulting action on row classes is unchanged, since the changes at the two ends can be absorbed in common endpoint units.

Use the adjusted implementation with identities at the fixed endpoints. The new $c_{v,d},c_{w,d}$ are signs, so for every identity word $d$ the new scalar $\mu_{l,d}=c_{w,d}/c_{v,d}$ is common to all options and belongs to $F^\times$, even for different $\theta_l$. The movement on tuples now just moves the summands and multiplies at the output by $\mu_{l,g}^{-1}$. It is projective over $F$ and commutes with the endpoint coefficient algebras. Thus it is a vector problem<sup>[system](1_system.md#5_units/1_system::def::system)</sup> within the proved dimension bound.

If $t=1$, the group is already normalized, and we return its one nonfull restriction. If $t\ge2$, the conversion is made after moving the original row on each normalized translate. Use [decode](1_system.md#5_units/1_system::lem::decode) and [row_table](1_system.md#5_units/1_system::lem::row_table), with at most $t^2$ exact submissions on the stabilizer. $\blacksquare$

---

<a id="5_units/4_paths::lem::pair_leaf"></a>`lem::pair_leaf` << [def::failure](#5_units/4_paths::def::failure), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves)

**Lemma (A proper endpoint from a fixed pair table).**

If the pair table is fixed, it yields leaf conditions with the required budget, with the first endpoints as centers and the ordered pairs as leaves.

**Proof.**

Canonize each tuple under its two common endpoint units by [pure](1_system.md#5_units/1_system::lem::pure). In any such model, say $(N_l)$, take the whole linear algebra of pairs with $aN_l=N_l b$ for all $l$. Its first projection is proper. Otherwise every matrix $a$ commutes with each $N_l N_n^{-1}$. Commuting with the center first forces these semilinear endomorphisms to be linear. Commuting with the matrix units then forces them to be scalars. This contradicts failure of proportionality.

The model witnesses with endpoint maps $T_v,T_w$ obey $N_l T_w=T_v N'_{l^h}\mu_{l,g}$. Conjugating both endpoint coefficients by these maps takes every solution, including singular ones, to a solution in the moved model, since the output scalars commute with the linear coefficient. The inverse gives equality.

The path equations for an actual transition hold simultaneously with its two given endpoint maps, so every selected pair uses the original map at its first endpoint. The identity-word scalars work for all the models by the field-type argument of [pair_action](#5_units/4_paths::lem::pair_action). Apply [model](2_centers.md#5_units/2_centers::lem::model) to obtain the leaf equation with the original first-endpoint map. There are $v_{\mathrm{tot}}=t$ leaves, and $\ell p^2\sqrt t\le\mu$ by the dimension estimate there. All these operations have local cost without probes. $\blacksquare$
