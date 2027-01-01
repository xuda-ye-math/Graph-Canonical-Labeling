---
namespace: 9_structure/4_roots
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/3_cosets.md
  - ../4_tables/1_records.md
  - ../4_tables/6_general.md
  - ../8_restriction/2_search.md
  - 1_factors.md
  - 3_links.md
---

# Choosing a rooted system of isomorphisms

At one vertex we keep the actual action on its letters. Elsewhere the comparison only remembers how edge maps fit together. A layer of binary tests gives the next part of this information and the entire subgroup that preserves it.

<a id="9_structure/4_roots::def::rooted"></a>`def::rooted` << [9_structure/3_links::def::edge](3_links.md#9_structure/3_links::def::edge), [9_structure/3_links::def::links](3_links.md#9_structure/3_links::def::links), [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer)

**Definition (A component with a distinguished vertex).**
Fix a root $D_0$ and take its connected component in the skeleton of [edge](3_links.md#9_structure/3_links::def::edge). Use the letter sets $\mathcal Y_D$ from [factor_action](1_factors.md#9_structure/1_factors::lem::factor_action). Write $\theta_e$ also for the bijection representing an edge isomorphism. Add a distinguished identity loop at each vertex. These added loops move with their vertices and are distinguished from the original edges.

At a vertex other than the root allow a change of letter coordinates by any bijection, used on every incident edge. Keep the root coordinates fixed. A rooted object is the root name and the resulting equivalence class of labeled components, with vertex and edge names retained. A map $g$ sends one rooted object to another precisely when it sends the root and skeleton to their indicated images and there are bijections $\phi_D$ of their respective letter sets satisfying

$$
      \phi_{D_0}=g_{D_0},\qquad
      \theta_e\phi_E=\phi_D\theta'_{e^g}
                               \quad(e:D\to E).
$$

Here the right side uses the target labels, and the root map means its faithful letter action. Write $V_D$ for the rooted object of $X$ at $D$ and $V=(V_D)_{D\in\mathcal D}$.

---

<a id="9_structure/4_roots::lem::forced"></a>`lem::forced` << [def::rooted](#9_structure/4_roots::def::rooted)

**Lemma (Root action and the other vertices).**
The rooted objects are equivariant. For any prescribed map $g$ the displayed bijections, if they exist, are unique. For labels in their original group coordinates the forced bijections are induced by group isomorphisms. The action at a fixed root factors through $J=G_{D_0}/C_{D_0}$.

**Proof.**

By [link_test](3_links.md#9_structure/3_links::lem::link_test) the actual action transports labels by the corresponding conjugations at both ends. Changing the coordinates off the root is an equivalence relation preserved by that action. Starting at the root, a known $\phi_D$ forces

$$
                     \phi_E=\theta_e^{-1}\phi_D\theta'_{e^g}.
$$

Every vertex can be reached, using reversed edges if necessary. This proves uniqueness, and in group coordinates the formula composes actual isomorphisms. In intermediate coordinate systems one must undo the temporary coordinate changes before using that conclusion.

The group $C_{D_0}$ lies in the block kernel $K$, fixes the skeleton and acts trivially at the root. Its other letter actions are allowed changes of coordinates. It therefore fixes the rooted object. The induced action of $J$ may still have a kernel. $\blacksquare$

---

<a id="9_structure/4_roots::def::prefix"></a>`def::prefix` << [def::rooted](#9_structure/4_roots::def::rooted)

**Definition (Old data at a radius).**
Fix the root. Let $B_j$ consist of all vertices of its component at distance at most $j$. The old data at step $j$ consist of the rooted equivalence class of all edges with tail at distance less than $j$ and all their maps. This covers $B_j$ including the given root. At $j=0$ there are no old edges.

Choose deterministic coordinates for an old class by fixing a shortest path tree in its named skeleton using the fixed orders. Identify each letter set with a copy of the root letters by the inverses of the path maps. Equivalently if $p_D$ is the map along the path from the root to $D$, write an old edge $e:D\to E$ as $p_D\theta_e p_E^{-1}$. All nonroot coordinate changes cancel. A tree edge is the identity in these coordinates. This is a coding of a class, with no requirement on a map to preserve the chosen tree.

---

<a id="9_structure/4_roots::lem::prefix_action"></a>`lem::prefix_action` << [def::prefix](#9_structure/4_roots::def::prefix), [def::rooted](#9_structure/4_roots::def::rooted)

**Lemma (The action determined by the old class).**
Suppose the old class has been chosen canonically and its stabilizer in $J$ is $J_j$. For $k\in J_j$ the forced maps $\psi_D(k)$ on the chosen old coordinates $Z_D$ satisfy

$$
              \psi_D(kl)=\psi_D(k)\psi_{D^k}(l)
                     \quad(D\in B_j,\ k,l\in J_j).
$$

They can be computed on generators from the old class, the root action and the skeleton action alone.

**Proof.**

Membership of $k$ in the full old stabilizer gives existence. Every vertex in $B_j$ is reached along old edges, so [forced](#9_structure/4_roots::lem::forced) gives uniqueness for this prefix as well. A composition of the two families satisfies the required equations for $kl$ and has the required root action, proving the formula. Propagate along any spanning tree of old paths from the root to compute it. At $j=0$ use just the root action. $\blacksquare$

---

<a id="9_structure/4_roots::def::agreement"></a>`def::agreement` << [def::prefix](#9_structure/4_roots::def::prefix), [def::rooted](#9_structure/4_roots::def::rooted)

**Definition (The binary test on incoming letters).**
Take the partially moved object in the chosen old coordinates. Keep any coordinates on new endpoints. Form positions $(e,a)$ for every edge $e:D\to E$ with $D\in B_j$ and $a\in Z_D$, using also the distinguished loops. The string domain consists of ordered pairs of positions with the same terminal vertex. Write $\eta_e$ for the edge bijections in these coordinates and put

$$
       A_j\big((e,a),(f,b)\big)=[\,a^{\eta_e}=b^{\eta_f}\,].
$$

Brackets indicate the truth value. The action on a position is $(e,a)^k=(e^k,a^{\psi_D(k)})$ for $k\in J_j$, with the same $k$ on the two positions.

---

<a id="9_structure/4_roots::lem::extend"></a>`lem::extend` << [def::agreement](#9_structure/4_roots::def::agreement), [def::prefix](#9_structure/4_roots::def::prefix), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (One step on the old fiber).**
The binary data are an equivariant, injective encoding of the next rooted class on the fiber of the chosen old class. Choosing the string and retaining its full stabilizer in $J_j$ chooses the next rooted class and gives the full stabilizer of that class in $J$.

**Proof.**

1. **Equivariance.** A new terminal coordinate can be changed arbitrarily since the same bijection is applied to both arguments of a comparison. At an old tail the map between two presentations with the chosen prefix is forced by [prefix_action](#9_structure/4_roots::lem::prefix_action). If the full data are moved by $k$, the map at a terminal vertex, whether old or new, is the same for every arrow into it. Two terminal letters are equal exactly when their images are equal. Hence the permutation of positions in [agreement](#9_structure/4_roots::def::agreement) transports the string. The composition law in [prefix_action](#9_structure/4_roots::lem::prefix_action) proves that this is a genuine action.

2. **Decoding.** At each terminal vertex the positions are partitioned by equality of their terminal letters. On each incoming edge the letter map is a bijection. Every equivalence class therefore meets each incoming edge in exactly one position. For an old terminal vertex the distinguished identity loop identifies each class with the corresponding old letter. For a new vertex order the classes by their least positions and use them as its letter coordinates.

   The reconstructed edge sends $a$ to the class of $(e,a)$, with the above identifications. All old edge labels are recovered. Every vertex of $B_{j+1}\setminus B_j$ has an incoming edge from $B_j$ by the distance definition. Thus we recover the whole next class. Equally, two systems giving the same string agree after permitted changes at the new vertices. Any attainable string target decodes to an attainable class. One may now use the deterministic path coordinates of [prefix](#9_structure/4_roots::def::prefix) again.

3. **Stabilizers.** Any map preserving the next class preserves its old part and hence lies in $J_j$. Inside $J_j$, equivariance and injectivity show that the stabilizer is exactly the stabilizer of the chosen binary string. This is the setwise stabilizer of the one-positions on the pair domain. It includes the kernel on those positions and can move the equality classes among themselves. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) the full answer gives precisely the remaining choices. $\blacksquare$

---

<a id="9_structure/4_roots::prop::roots"></a>`prop::roots` << [def::rooted](#9_structure/4_roots::def::rooted), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Choosing all named rooted records).**
All the rooted objects can be encoded as a table $V$ in $G$ with one record per vertex and row action through $P_0$. For $b=|\mathcal D|$, $m=|I|$ and paired cover on two copies of $[s]$, the number of permitted local requests is $(s+b+m+d+2)^{O(1)}$. The other work and the length of each request are polynomial in $Q_dN$.

**Proof.**

Move each root to its reference vertex within its vertex orbit. By [forced](#9_structure/4_roots::lem::forced) work there in $J=G_{D_0}/C_{D_0}$. Begin with $J_0=J$. At each radius take the binary string of [agreement](#9_structure/4_roots::def::agreement) in the action of the whole remaining $J_j$. Its colors are ordinary constant records, so [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) applies. Lift the requests using [factor_action](1_factors.md#9_structure/1_factors::lem::factor_action) and [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath). Retain the full answer given by [extend](#9_structure/4_roots::lem::extend), lift the witness to the original root stabilizer and update the entire object. The new coordinates can be calculated from that actual image.

Continue through the step at the maximum finite distance from the root. At that step every vertex is an old tail, so the edges within the last layer are included. Lift the complete stabilizer and encode the named result using [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records). This works for an isolated vertex, whose only incident edge here is the added identity loop.

There are at most $b$ choices of root and at most $b+1$ steps per root. The number of edges including loops is at most $mb^2+b$. A vertex consists of at most $\log|K|$ simple factors. More explicitly, if $r_{\max}$ is the maximum of their counts at one vertex, there are at most

$$
                  \big((mb^2+b)\,3r_{\max}d\log d\big)^2
$$

ordered positions in a binary string. Thus the request count is polynomial in $b+m+d+r_{\max}+2$. By [factor_action](1_factors.md#9_structure/1_factors::lem::factor_action) one has $r_{\max}\le2\log(s!)$, giving the claimed count. The group and partial object at each step can be encoded again on the same cover and on the current letter sets. The next step receives only this data and the accumulated transporter. Thus the polynomial size estimate is uniform through all radii. $\blacksquare$
