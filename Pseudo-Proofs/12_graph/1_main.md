---
namespace: 12_graph/1_main
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/4_strings.md
  - ../11_bounds/5_selection.md
---

# Graph canonical labeling at bounded maximum degree

We construct the canonical copy on one input. At each layer, the choices still allowed are exactly the automorphisms of the chosen old ball and the independent numberings of the new incidences. The flag construction adapts the layer method of [YCL_3](../references.md#references::ref::YCL_3).

<a id="12_graph/1_main::def::frontier"></a>`def::frontier` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Definition (Rooted balls and flags).**
For the layer and component constructions fix the same parameter $D=\max\{5,\Delta(G)\}$ throughout the input graph. All local canonical choices are for this fixed parameter and the same ordered dictionary of color names. Isomorphic whole graphs have the same $D$ and dictionary.

For a nonempty connected component choose a root $r$. Mark the root and give each vertex its degree in the original graph as a color. Additional fixed vertex colors may be included as a first coordinate. Write $B_i$ for the colored graph induced on vertices at graph distance at most $i$ from $r$. A rooted answer at step $i$ is a canonical colored copy of $B_i$ on $[|B_i|]$ with root $0$, a map from the actual ball to it and generators of the full root- and color-preserving automorphism group $K$ of the copy.

The root alone has the required answer with trivial group. For the next step use the current copy as the old vertex set. For an old vertex $v$ write

$$
               k_v=\deg_G(v)-\deg_{B_i}(v),\qquad
               F=\{(v,j):v\in B_i,\ 0\le j<k_v\}.
$$

In the formula the degree in $G$ is the stored color of the old vertex. Order $F$ by its two coordinates. Its elements are called flags. Every edge leaving the old ball at $v$ goes to distance $i+1$, so there are exactly $k_v$ such edges. Number them arbitrarily by the flags at $v$. Let $w_f$ be the actual new endpoint of flag $f$.

---

<a id="12_graph/1_main::def::flag_string"></a>`def::flag_string` << [def::frontier](#12_graph/1_main::def::frontier), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Definition (The remaining group and one string).**
For the chosen old copy let $L$ be the group on the disjoint union of its vertices and $F$ obtained by lifting $K$ with the local numbers unchanged and adjoining all permutations of flags at each old vertex. The group and the string on ordered pairs of flags are

$$
 \begin{aligned}
        L&=\left(\prod_{v\in B_i} S_{k_v}\right)\rtimes K,\\
        X(f,g)&=\big([w_f=w_g],\
           [\{w_f,w_g\}\in E(G)],\ \chi(w_f)\big),
 \end{aligned}
$$

where $\chi$ contains the new vertex's degree and any given vertex color. Include pairs with $f=g$. The first endpoint of a flag is specified by the flag itself and is respected by $L$.

---

<a id="12_graph/1_main::lem::extension"></a>`lem::extension` << [def::frontier](#12_graph/1_main::def::frontier), [def::flag_string](#12_graph/1_main::def::flag_string), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Choosing the next ball).**
Put $D=\max\{5,\Delta(G)\}$. If the old answer has $K\in\widehat\Gamma_D$, one explicit string selection in a group in this class gives the next rooted answer with its group still in the class. When there are no flags the whole component is already present.

**Proof.**

1. **The common action.** The degree colors and old edges make $k_v$ invariant under $K$. Each $k_v\le D$, so $L\in\widehat\Gamma_D$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Both the ordered flag set and $L$ depend only on the canonical old copy. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to give the latter a fixed generating list. Since the component is connected, every nonempty next layer gives flags, and no flags means that no further vertex exists.

2. **The same orbit.** For two isomorphic colored rooted balls of radius $i+1$, choose an isomorphism of these larger balls. Restrict it to the old balls and transport that restriction by the two old maps to the common copy. This gives a member of $K$. The induced bijection of leaving edges is one of its allowable extensions to $F$, because every local numbering is permitted. New endpoints and their incidences, adjacency and colors agree under that bijection. The strings are therefore in one $L$-orbit. This also covers changing the old map or the numbering for a single input.

3. **Decoding.** Apply [strings](../11_bounds/5_selection.md#11_bounds/5_selection::thm::strings) to $X$ in the given action of $L$ on $F^2$, obtaining $X_*=X^t$ and the full target stabilizer $L_{X_*}$. The equality coordinate of $X_*$ partitions flags according to their new endpoint. Append one vertex per class after the old vertices in order of the least flag in each class. Join an old vertex to the classes of its flags. Read the new edges and colors from the remaining coordinates. The selected string is an actual image, so the recovered data are consistent and have no extra incidences.

   Compose the old map with the action of $t$ on the old vertices. Send a new vertex to the class of $f^t$ for any flag $f$ at that endpoint. Every new vertex has an incoming edge by a shortest path, and the equality coordinate makes this assignment well defined and bijective. The reconstruction gives an isomorphism preserving all colors and the root.

4. **All automorphisms.** Each member of $L_{X_*}$ induces a rooted automorphism on the reconstructed graph. Conversely a rooted automorphism preserves distance from the root, since shortest paths to the vertices of the ball stay inside it. It restricts to $K$ on the old copy and permutes the incidences by their endpoints. This is a member of $L_{X_*}$ inducing that automorphism, since a simple graph has only one flag for each crossing edge. Thus the induced group is exactly the required group. It belongs to $\widehat\Gamma_D$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure).

   The stabilizer must be taken on the old vertices and flags together. An element fixing all flags can move old vertices. Taking the full preimage in [strings](../11_bounds/5_selection.md#11_bounds/5_selection::thm::strings) retains these elements. Compress the new generators on the actual vertices by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). $\blacksquare$

---

<a id="12_graph/1_main::lem::connected"></a>`lem::connected` << [def::frontier](#12_graph/1_main::def::frontier), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Lemma (Forgetting a root and recovering every automorphism).**
For a connected component at a fixed $D$, one rooted calculation at each vertex gives an unrooted canonical colored copy, a labeling onto it and generators for the full color-preserving automorphism group of the component.

**Proof.**

Run [extension](#12_graph/1_main::lem::extension) through all layers for each root. Forget the root mark and compare the resulting labeled graphs by the ordered vector of any given colors followed by the upper triangular adjacency entries in row order. Degrees can now be read from adjacency. Use the minimum among these candidates. Any isomorphism pairs the rooted trials with identical outputs. The common minimum therefore gives a canonical unrooted copy.

Choose one winning root $r$ and write $\lambda_r$ for its map to the labeled copy. If the final rooted group on the copy is $K_r$, the group $\lambda_r K_r\lambda_r^{-1}$ on the original component is the full stabilizer of $r$. For each tied root $s$ include

$$
                              \lambda_r\lambda_s^{-1}.
$$

It is a color-preserving automorphism carrying $r$ to $s$, since both roots were sent to zero. Every automorphism sends $r$ to a tied root by the rooted invariance. Composing with the inverse of the corresponding displayed map fixes $r$. Hence the listed elements and the root stabilizer generate the whole group. The labeling from any one winning trial suffices. $\blacksquare$

---

<a id="12_graph/1_main::lem::components"></a>`lem::components` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Lemma (Repeated and isolated components).**
Canonical copies, labelings and full groups for the connected components give the same data for the whole graph, with polynomial additional work in the order and the given color lengths.

**Proof.**

Sort the components by order and then by their labeled color and adjacency words from [connected](#12_graph/1_main::lem::connected). Give each a consecutive interval of labels, shifting its chosen map accordingly. Swapping the assignment of two identical copies does not change the labeled graph because there are no edges between components. The multiset of component words depends only on the isomorphism class, and equal words give isomorphic components by the maps onto their common copy.

Extend all within-component generators by the identity elsewhere. For every adjacent pair of components in a run of equal words, exchange their vertices having equal local canonical labels and fix all other vertices. These exchanges are automorphisms and generate the full permutation action on the run. Any automorphism permutes components of equal word. Composing with such exchanges to undo that permutation leaves independent internal automorphisms, proving generation. This includes singletons. Compress all generators to at most $(n+1)^2$ by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). For the empty graph use the empty map and list. $\blacksquare$

---

<a id="12_graph/1_main::prop::graph_cost"></a>`prop::graph_cost` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform), [def::frontier](#12_graph/1_main::def::frontier), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (A uniform bound before removing the shifts).**
There is one deterministic program and there are absolute positive integers $C_0,a,C$ such that, for every $n,d\ge0$, on every graph of order $n$ and maximum degree at most $d$, the program returns a canonical copy, a labeling and the prescribed generators within

$$
              T(n,d)\le C_0\,2^{a\lceil\log(d+2)\rceil^2}(n+2)^C
$$

charged steps. The program reads only the graph.

**Proof.**

Measure $\Delta(G)$ from the row lengths. If it is zero use the unique edgeless copy, the identity and adjacent transpositions as in [public_bound](../1_model/1_target.md#1_model/1_target::lem::public_bound). Otherwise use the measured parameter $D=\max\{5,\Delta(G)\}$ in every string call. Run [connected](#12_graph/1_main::lem::connected) and [components](#12_graph/1_main::lem::components). Only the rooted groups at individual layers need the composition bound. The unrooted group and permutations of repeated components are assembled directly.

There are at most $n$ root trials and at most $n$ layer steps per trial. At any step $|F|\le n\Delta(G)$, the faithful action has at most $n+n\Delta(G)$ points and the explicit string has at most $n^2\Delta(G)^2$ positions. All colors have polynomial length. Build the flag group from a compressed old group and the generators of the local symmetric groups. Its action on ordered pairs can be written down in polynomial time.

Each layer uses a fresh generating table on the reconstructed ball. It carries no earlier string or group computation into its next request. Consequently every invocation of [strings](../11_bounds/5_selection.md#11_bounds/5_selection::thm::strings) has input size polynomial in $n+2$, and their summed cost is at most $Q_D^{O(1)}(n+2)^{O(1)}$. All remaining group operations on the graph are polynomial in $n+2$ by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Apply [execution](../1_model/2_machine.md#1_model/2_machine::lem::execution) and [padding](../1_model/1_target.md#1_model/1_target::lem::padding) to obtain absolute constants in the stated machine bound. $\blacksquare$

---

<a id="12_graph/1_main::thm::main"></a>`thm::main` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform)

**Theorem (Graph canonical labeling at bounded maximum degree).**
There is a deterministic algorithm for canonical labeling of finite simple undirected graphs of order $n$ and maximum degree at most $d$ running in

$$
                        d^{O(\log d)} n^{O(1)}
$$

bit operations for $n\ge2$ and $d\ge1$. Given one graph $G$ by adjacency lists, it returns a graph $C(G)$ on $[n]$, an isomorphism $\lambda_G:G\to C(G)$ and at most $(n+1)^2$ generators for $\operatorname{Aut}(G)$. For any two input graphs $G,H$,

$$
                         C(G)=C(H)\quad\Longleftrightarrow\quad G\simeq H .
$$

The algorithm requires no degree bound as part of the input. It applies to disconnected graphs and to every ordering of the lists. Edgeless graphs, including the empty graph, are handled directly in polynomial time.

**Proof.**

The single program of [graph_cost](#12_graph/1_main::prop::graph_cost) produces an isomorphic copy independent of the presentation, with a witnessing map and generators of the full group. Conversely equality of the copies gives the isomorphism $\lambda_G\lambda_H^{-1}$ by [all_maps](../1_model/1_target.md#1_model/1_target::lem::all_maps). Apply [public_bound](../1_model/1_target.md#1_model/1_target::lem::public_bound) to its uniform estimate. For absolute integers $a',b'>0$ this gives

$$
              T(n,d)\le d^{a'\lceil\log d\rceil}n^{b'}
                           \quad(n\ge2,\ d\ge1).
$$

When $d=1$ the degree factor is one and the fixed constant is included in $n^{b'}$. The strict bound in [graph_cost](#12_graph/1_main::prop::graph_cost) covers all smaller orders and degree zero. $\blacksquare$

---

<a id="12_graph/1_main::cor::colors"></a>`cor::colors` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Additional fixed vertex colors).**
For a given vertex coloring by fixed names of total bit length $B$, the same construction canonizes the colored graph and returns its labeling and full color-preserving group in time $Q_D^{O(1)}(n+B+2)^{O(1)}$, where $D=\max\{5,\Delta(G)\}$.

**Proof.**

Sort the names occurring in this graph and replace them by ranks, retaining the inverse dictionary and restoring the names on output. Each layer of [extension](#12_graph/1_main::lem::extension) already includes these colors. The comparisons and the exchanges of [components](#12_graph/1_main::lem::components) use the colored words. In the edgeless case sort the color classes and generate the symmetric group within each one by adjacent exchanges. These changes have the stated cost by the calculation in [graph_cost](#12_graph/1_main::prop::graph_cost). $\blacksquare$

---

<a id="12_graph/1_main::cor::window"></a>`cor::window` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform)

**Corollary (Polynomial time for a growing degree bound).**
Fix any real constant $c>0$. On all graphs satisfying

$$
                 \log(\Delta(G)+2)\le c\sqrt{\log(n+2)}
$$

the algorithm of [main](#12_graph/1_main::thm::main) takes polynomial time in $n+2$, with the exponent depending only on $c$ and the absolute program constants. The algorithm does not use $c$.

**Proof.**

Set $d=\Delta(G)$. Since $\log(n+2)\ge1$ we have

$$
             \lceil\log(d+2)\rceil^2\le (c+1)^2\log(n+2).
$$

By [graph_cost](#12_graph/1_main::prop::graph_cost) the charged cost is at most $C_0(n+2)^{C+a(c+1)^2}$. This includes disconnected graphs and all the outputs of [labeling](../1_model/1_target.md#1_model/1_target::def::labeling). $\blacksquare$
