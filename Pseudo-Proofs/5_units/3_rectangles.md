---
namespace: 5_units/3_rectangles
imports:
  - 1_system.md
  - 2_centers.md
---

# Independent rectangles and the endpoint test

Fix a component<sup>[component](2_centers.md#5_units/2_centers::def::component)</sup>. We first allow independent endpoint changes at each pair of vertices. A successful relaxation fixes the models used to find the constraints on shared endpoints. The dimension charged here is $\mu=\dim_F V$, even when $W$ is much larger.

<a id="5_units/3_rectangles::lem::signs"></a>`lem::signs` << [5_units/2_centers::def::component](2_centers.md#5_units/2_centers::def::component), [5_units/2_centers::def::vertices](2_centers.md#5_units/2_centers::def::vertices), [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized)

**Lemma (Fixing selected blocks up to signs).**

Let a subgroup $K$ with a large alternating series fix specified vertices. On restriction to $K$ one can change the generator lifts within their label fibers so that on the indicated blocks they centralize the corresponding full matrix algebras and multiply up to signs. One can do this on different selected blocks simultaneously. The endpoint implementing maps at these blocks can then be taken to be identities on generator words, and the physical identity scalars at identity words are signs.

**Proof.**

Consider one fixed right block $e=e_i$. The corner units $ep_h=p_he$ normalize $eA$ inside $eWe$. The induced action on the center is genuine and cyclic. It is trivial by perfection of $K$. The matrix-unit argument in [physical](2_centers.md#5_units/2_centers::lem::physical) allows one to multiply each lift on the left by a unit of $eA$ to centralize $eA$. Two adjusted words over the same label differ in this corner by an element of $(eA)^\times$ centralizing $eA$, hence by a unit of its center field.

Use the sign section of [YCL_14](../references.md#references::ref::YCL_14) for the group of pairs of labels and these adjusted corner products, adjoining every field unit above the identity. It is a central extension of $K$ by the multiplicative group of a finite field. The section modulo $\{1,-1\}$ can be computed on generators in polynomial time.

Thus one further field adjustment makes each identity word a sign in this corner. In characteristic two this sign equals one. Each adjustment takes place in a single factor of the unit product. The left corner $fWf$ uses $fr_h$ and $fB$ in exactly the same way. This proves the simultaneous assertion, and the formula for $c_{i,d}$ in [physical](2_centers.md#5_units/2_centers::lem::physical) now gives the last claim. $\blacksquare$

---

<a id="5_units/3_rectangles::def::rectangle"></a>`def::rectangle` << [5_units/2_centers::def::component](2_centers.md#5_units/2_centers::def::component), [5_units/2_centers::def::vertices](2_centers.md#5_units/2_centers::def::vertices)

**Definition (Rectangles and edges).**

Use the pairs $(j,i)$ of left and right vertices and the spaces and entries

$$
                     V_{ji}=f_j V e_i,\qquad x_{ji}=f_j x e_i .
$$

These spaces sum directly to $V$ by the two decompositions of the identity and stability under the coefficient algebras. The operations $x\mapsto r_g^{-1}xp_g$ take the spaces bijectively to their moved spaces. In the rectangle table the class of an entry allows independent units of $f_jB$ and $e_i A$ on its two sides. The group acts genuinely on these classes, since every discrepancy is absorbed by such units. An edge is a nonzero entry, joining its two vertices. Once the table of classes is fixed, its nonzero support gives a fixed bipartite graph.

---

<a id="5_units/3_rectangles::lem::single_blocks"></a>`lem::single_blocks` << [def::rectangle](#5_units/3_rectangles::def::rectangle), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer), [5_units/1_system::def::probes](1_system.md#5_units/1_system::def::probes)

**Lemma (The rectangle table).**

If the rectangle table is nonfixed, one can return a strict label restriction using the first or second allowance of [component_answer](2_centers.md#5_units/2_centers::def::component_answer). If the table is fixed, one can choose a fixed pure model $x^0_{ji}$ per entry and compute model-to-current witnesses and model-to-model generator witnesses with local work and no probes.

**Proof.**

Check the generators at each entry by first moving with the fixed lifts, then testing pure equivalence. The unit operations of [pure](1_system.md#5_units/1_system::lem::pure) apply on $V_{ji}$ with the two simple coefficients, using the opposite multiplication on the left. Fix the first nonfixed row orbit, if one exists. Its common dimension over $F$ is at most $\mu/t$ for orbit length $t$, by directness. A zero space cannot give failure.

Move to a fixed reference rectangle, and consider its stabilizer. If $t=1$ the whole normalized group fixes the rectangle. Otherwise convert on each normalized subgroup translate as in [probes](1_system.md#5_units/1_system::def::probes), moving the original row before conversion. The subgroup at conversion fixes both vertices and has a large alternating series. Apply [signs](#5_units/3_rectangles::lem::signs) to these corners. The operation

$$
                   z\longmapsto (f_j r_g)^{-1}z(e_i p_g)
                   \qquad(z\in V_{ji})
$$

with the adjusted lifts commutes with the two coefficient actions. It multiplies up to a ratio of signs, hence up to a scalar of $F$. The corner inverses are taken in their own corners. The space $V_{ji}$ is stable under the adjusted action by coefficient stability. This is the fixed-rectangle conversion in [YCL_14](../references.md#references::ref::YCL_14) restricted to the given subspace. It preserves each label's unit class because the adjustments are coefficient units.

For $t=1$ ask for a restriction and return it directly. For $t\ge2$ use exact answers at the reference row, at most $t^2$ even if computed for all ordered row pairs, with dimension at most $\mu/t$. Apply [decode](1_system.md#5_units/1_system::lem::decode) and [row_table](1_system.md#5_units/1_system::lem::row_table). If the table is fixed use those same pure operations at each fixed position. Model-to-model transitions under generators exist by fullness, and are computed anew between the fixed models. $\blacksquare$

---

<a id="5_units/3_rectangles::lem::cover"></a>`lem::cover` << [5_units/1_system::def::normalized](1_system.md#5_units/1_system::def::normalized)

**Lemma (Transitive indexed covers).**

For $s\ge1$ and a transitive action of a group $J\le S_s$ on $n$ explicit objects and an integer $1\le R\le n$, there is an equivariant cover with transitive index set of size $k$ satisfying

$$
             R\le k\le s^2R,\qquad
             \text{size of each subset}\le 2^s n/k.
$$

Each index stabilizer is transitive on its subset. The construction has local cost, permits repeated subsets at different indices and extends equivariantly over a transitive family of parent indices.

**Proof.**

This is the indexed cover of [YCL_15](../references.md#references::ref::YCL_15). To recall its construction, let $K=J_z$ at one object. For a prefix $D$ of a fixed order of the letters take

$$
          J(D)=\{g\in J_D:g|_D\in K_D|_D\},
$$

where subscripts on letter sets denote setwise stabilizers. The indices $[J:J(D)]$ start at one and end at $n$. To append one letter, first fix that letter in $J(D)$ and then require the restriction on $D$ to come from a member of $K_D$ fixing the letter. These two operations each cost index at most $s$ and give a subgroup in the new $J(D)$. Hence the first index at least $R$ is at most $s^2R$.

Write $U=J(D)$ there. Associate $(z^U)^g$ to the index $Ug$. The subset has size

$$
              [U:U\cap K]=n[K:K_D]/[J:U]\le 2^s n/k .
$$

The transitivity statements follow from the cosets. If $J$ is a parent stabilizer in a larger group, take the same cosets of $U$ in that group with their projection to the parents. Compute $J_D,K_D$ by traversing the orbits of the letter subset $D$ under $J,K$, each of size at most $2^s$. Use membership in the restriction images and transversal search up to the first crossing. It depends only on the fixed action. $\blacksquare$

---

<a id="5_units/3_rectangles::def::edge_model"></a>`def::edge_model` << [def::rectangle](#5_units/3_rectangles::def::rectangle)

**Definition (The model algebra of an edge).**

After the rectangle table has been fixed, use its pure models. For an edge $z=(j,i)$ let

$$
 E_z=\{(b,a)\in f_jB\times e_i A:b x^0_{ji}=x^0_{ji}a\}.
$$

Write $V_{z,j},V_{z,i}$ for the endpoint projections of a model-to-current witness over the empty word. Thus the actual entry is $V_{z,j}^{-1}x^0_{ji}V_{z,i}$ in block notation. For a zero entry the homogeneous algebra is the full product and the entry imposes no joint constraint.

---

<a id="5_units/3_rectangles::lem::endpoint"></a>`lem::endpoint` << [def::edge_model](#5_units/3_rectangles::def::edge_model), [5_units/2_centers::def::leaves](2_centers.md#5_units/2_centers::def::leaves), [5_units/2_centers::def::component_answer](2_centers.md#5_units/2_centers::def::component_answer)

**Lemma (A proper endpoint with a dimension budget).**

Suppose some edge has a proper projection of $E_z$ to an endpoint algebra. In local work without probes one can produce a strict label restriction or a transitive family of leaf conditions with the budget of [leaves](2_centers.md#5_units/2_centers::def::leaves) for an absolute $D_0$.

**Proof.**

Choose in fixed order an edge orbit with this property and a side with proper projection. The property is constant along the orbit. In fact if $R^{-1}x^0_{ji}P$ is the next model, then $b x^0_{ji}=x^0_{ji}a$ transforms to the same equation with coefficients $R^{-1}bR,P^{-1}aP$.

This holds also for singular coefficients and in endpoint coordinates is conjugation by the two semilinear maps. Use [model](2_centers.md#5_units/2_centers::lem::model) with the chosen endpoint as center and the other endpoint independent at each edge. Restricting an actual transition to each entry preserves both actual endpoint maps. In particular the same map is available at every occurrence of the chosen center. This is the endpoint projection of [YCL_15](../references.md#references::ref::YCL_15) in fixed model coordinates. The physical identity pair works at every identity word. This gives the required leaf equations, with a proper kernel.

Let $u$ be the number of centers and $w$ the number of chosen edges per center. Write $p,\ell$ for the rank and center degree. As a module for that endpoint, the rectangle consists of $r$ copies of the natural simple module, with $r\ge1$. This follows by splitting with the diagonal matrix units, whose images are identified by the other units. The integer $r$ is constant on the orbit. The rectangle and coefficient dimensions give

$$
                    uw\ell pr\le\mu,\qquad u\ell p^2\le\mu.
$$

If $r\ge p$, take $v=uw$ and the budget follows.

Suppose $r<p$. Replace each actual edge by a subspace of the center row space. At a right endpoint, use the span of the $r$ rows of its vector in simple module coordinates. This is the set of all rows killed by every matrix in the right annihilator. At a left endpoint, write the vector as $r$ columns and use the common kernel on rows of those columns.

This kernel is the sum of the row images of the matrices in the left annihilator, since each of their rows is in the kernel and every such row can occur. These descriptions are intrinsic. The annihilator moves by conjugation under the actual endpoint map, since the other endpoint is invertible. Thus the subspace moves by that same map. The right dimension or the left codimension is between one and $r$.

Put

$$
                  R_*=\left\lceil 2^{s+1}\max(1,wr/p)\right\rceil .
$$

If $R_*\le w$, apply [cover](#5_units/3_rectangles::lem::cover) at the center stabilizer with threshold $R_*$. At every index take the sum on the right or intersection on the left. Its dimension or codimension, respectively, is at most $2^s wr/R_*\le p/2$ and is positive. If $R_*>w$, use the $w$ singleton indices, whose corresponding bound is $r<p$. In either case every subspace is nonzero and proper.

Test its dimension table. If nonfixed, [row_table](1_system.md#5_units/1_system::lem::row_table) on the integer marks gives a strict restriction with no probes. Otherwise use the same coordinate subspace of the given dimension at each appropriate index, with the specified field motion between models. The kernel consists of all matrices preserving that subspace.

It is a proper algebra and contains all center scalars. Take a linear witness to the current space. This gives the leaf equation because the original endpoint map moves the actual subspace. In the covering case $k\le s^2 R_*$, and in the singleton case $k=w<R_*$. Consequently

$$
     v=uk,\qquad \ell p^2 v
        \le s^2 2^{s+2}\max(u\ell p^2,uw\ell pr)
        \le s^2 2^{s+2}\mu .
$$

Together with $\ell p^2\le\mu$ this gives the stated budget, for example with $D_0=5$. $\blacksquare$

---

<a id="5_units/3_rectangles::lem::edge_maps"></a>`lem::edge_maps` << [def::edge_model](#5_units/3_rectangles::def::edge_model), [5_units/2_centers::def::vertices](2_centers.md#5_units/2_centers::def::vertices)

**Lemma (Two full projections).**

Compare inputs having the same fixed rectangle table, using the same models and implementers at each name. Suppose every edge has both projections full. On each connected component of the edge graph the ranks $p$ and center degrees $\ell$ agree. Each edge uses at least $\ell p^2$ dimensions of its rectangle. For each oriented edge $e:v\to w$ one can compute an intrinsic invertible semilinear map $M_e:P(v)\to P(w)$ from the current entry, with reverse map $M_e^{-1}$. There are fixed output scalars $\lambda_{e,g}\in K_{w^h}^\times$ on words. For a transition the exact edge condition on endpoint maps is

$$
                         M_e S_w=S_v M'_{e^h}\lambda_{e,g}.
$$

At an identity word $d$ the simultaneous scalars $c_{v,d},c_{w,d}$ satisfy this equation with the same actual entries on both sides.

**Proof.**

Use the edge construction of [YCL_15](../references.md#references::ref::YCL_15) on the common models. For a nonzero entry the kernel of either projection of $E_z$ has image an ideal of the other simple algebra by surjectivity. If nonzero this image contains the identity, forcing the entry to vanish. Thus $E_z$ is the graph of an algebra isomorphism. This gives equality of ranks and center degrees, and $b\mapsto b x^0_{ji}$ is injective. Summing the dimension lower bounds over the unoriented edges costs at most $\mu$.

Implement the model isomorphism by $U_e^0:P(v)\to P(w)$ as in [physical](2_centers.md#5_units/2_centers::lem::physical), so $bU_e^0=U_e^0a$ on the graph in this orientation. Use the inverse for the reverse edge. Define

$$
                          M_e=V_{e,v}^{-1}U_e^0 V_{e,w}.
$$

Changing the two witnesses inserts a model graph unit pair which cancels. For a generator word choose endpoint maps $T_v,T_w$ taking the model edge to the moved model. They transport the whole graph algebra, so $U_e^0 T_w$ and $T_v U_{e^h}^0$ implement the same isomorphism. There is a unique output scalar with

$$
                        U_e^0 T_w=T_v U_{e^h}^0\lambda_{e,g}.
$$

Another witness differs by a model graph unit pair, giving the same scalar. For the reverse edge use the analogous equation with the inverse model maps. Equivalently take the inverse of the entire transported map $U_{e^h}^0\lambda_{e,g}$, moving a scalar through a semilinear map with the appropriate field isomorphism. On concatenation one obtains

$$
            \lambda_{e,gg'}=\lambda_{e^h,g'} 
                       \gamma_{w^h,h'}(\lambda_{e,g}),
$$

where $h'$ is represented by $g'$. This follows by first using the relation for $g$ and then passing its output scalar through $T_{w^h}$ for $g'$.

For an actual transition substitute $V_{e,v}S_v(V'_{e^h,v^h})^{-1}$ and its other endpoint counterpart for the model witnesses. The resulting equation is the stated one. Conversely a pair of the prescribed types satisfying it, transported back to the models and followed by the inverse of a known model witness, is linear and satisfies the graph equation. It is a pair of units of $E_z$ and hence a model stabilizer. This proves sufficiency. The physical identity is one actual transition for every identity word, proving the last assertion. $\blacksquare$
