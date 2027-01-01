---
namespace: 13_refinement/4_parameter
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../12_graph/1_main.md
  - 3_history.md
---

# Two smaller parameters for the same graph problem

A graph can have large degree even though few decisions remain after color refinement. Both parameters below are computable from the uncolored input in polynomial time. The first bound uses only the flag algorithm. The second uses histories.

<a id="13_refinement/4_parameter::def::residual"></a>`def::residual` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Definition (Complementation between stable classes).**
From the uniform coloring of $G$, refine each vertex by its old color and its neighbor counts into all old colors in order. Rank the different records lexicographically and repeat until the partition is stable. Keep the global ranks of the stable classes $\mathcal P$.

For $A,B\in\mathcal P$ put

$$
 \begin{aligned}
     d_{AB}&=|N_G(v)\cap B| \quad(v\in A),\\
     m_{AB}&=|B|-\mathbf 1_{\{A=B\}},\\
       b(G)&=\max_{A,B\in\mathcal P}\min\{d_{AB},m_{AB}-d_{AB}\},\\
     P_{AB}&=\mathbf 1_{\{2d_{AB}>m_{AB}\}} .
 \end{aligned}
$$

Stability makes the count independent of $v$. The maximum is zero for the empty graph. Preserve the global colors. For distinct vertices in $A,B$ toggle adjacency exactly when $P_{AB}=1$. Denote the resulting colored graph by $F$.

---

<a id="13_refinement/4_parameter::lem::restore"></a>`lem::restore` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [def::residual](#13_refinement/4_parameter::def::residual), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling)

**Lemma (Recovery from the colored graph).**
The mask $P$ is symmetric. The number of neighbors of any vertex in any one global color in $F$ is at most $b(G)$, and

$$
       b(G)\le\min\{\Delta(G),\Delta(\overline G)\},\qquad
       \operatorname{Aut}(G)=\operatorname{Aut}_{\mathrm{col}}(F).
$$

Together with the saved matrix $P$, a canonical colored copy of $F$, a witnessing map and its full color-preserving group give the required answer for $G$ with polynomial additional cost.

**Proof.**

For $A\ne B$, the equality $|A|d_{AB}=|B|d_{BA}$ makes the two edge densities equal. The diagonal rule concerns only distinct vertices and the strict inequality leaves ties unchanged. This proves symmetry. The new count is the smaller of the original count and the complement count. Both degree bounds follow.

An isomorphism of original graphs preserves every rank computed by refinement and the mask, so it transports the colored graph $F$. Conversely the original adjacency is recovered using the same mask on the entire colored vertex set. In particular a color-preserving automorphism of $F$ preserves $G$. This proves the group equality.

After labeling $F$, toggle the indicated pairs on its canonical copy, including pairs with endpoints in different components, and forget the colors. This is an actual copy of $G$ reached by the same labeling. Isomorphic inputs give identical resulting copies. The reverse implication follows by reachability as in [all_maps](../1_model/1_target.md#1_model/1_target::lem::all_maps). The global ranks, mask and reconstruction all take polynomial time. $\blacksquare$

---

<a id="13_refinement/4_parameter::cor::color_degree"></a>`cor::color_degree` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [def::residual](#13_refinement/4_parameter::def::residual), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform)

**Corollary (The maximum number of neighbors of a given color).**
The output of [main](../12_graph/1_main.md#12_graph/1_main::thm::main) is attainable with a uniform bound

$$
               C_0\,2^{a\lceil\log(b(G)+2)\rceil^2}(n+2)^C
$$

for absolute positive integers $C_0,a,C$.

**Proof.**

Run [extension](../12_graph/1_main.md#12_graph/1_main::lem::extension) on components of $F$ with the following changes. Fix $D=\max\{5,b(G)\}$ and the global color dictionary for all trials. At every old vertex use separate flag sets for each global color of the new endpoint. The size of such a set is the total number of neighbors of that color minus the number already in the ball. The total is determined by the two global colors and is independent of the component, since all neighbors in $F$ lie in that component. Store these totals as fixed data common to the trials.

The old group preserves these sizes and lifts by matching local numbers within each color. Each independent symmetric group has degree at most $b(G)$ by [restore](#13_refinement/4_parameter::lem::restore). A rooted colored isomorphism of the larger balls induces exactly the allowed type of flag bijection. The equality, edge and vertex-color string in [flag_string](../12_graph/1_main.md#12_graph/1_main::def::flag_string) therefore gives the required next ball and full group as in [extension](../12_graph/1_main.md#12_graph/1_main::lem::extension). If $b(G)=0$ every component is a singleton.

Apply [connected](../12_graph/1_main.md#12_graph/1_main::lem::connected) and [components](../12_graph/1_main.md#12_graph/1_main::lem::components) with the same global data, then [restore](#13_refinement/4_parameter::lem::restore). With at most $n^2$ flags per step and at most $n$ colors, the number and sizes of the string calls are polynomial in $n+2$. The calculation in [graph_cost](../12_graph/1_main.md#12_graph/1_main::prop::graph_cost) with the displayed $D$ gives the asserted bound. $\blacksquare$

---

<a id="13_refinement/4_parameter::def::parameter"></a>`def::parameter` << [def::residual](#13_refinement/4_parameter::def::residual), [13_refinement/3_history::def::threshold](3_history.md#13_refinement/3_history::def::threshold)

**Definition (Best rooted thresholds in the components).**
Use the global colors on the components $B$ of $F$. Define

$$
                 t_B=\min_{r\in V(B)} t(B,r),\qquad
                 t(G)=\max_{B\in\operatorname{Comp}(F)} t_B .
$$

Take $t(G)=0$ for the empty graph. In a component keep all roots attaining $t_B$.

---

<a id="13_refinement/4_parameter::lem::comparison"></a>`lem::comparison` << [def::parameter](#13_refinement/4_parameter::def::parameter), [def::residual](#13_refinement/4_parameter::def::residual), [13_refinement/3_history::def::threshold](3_history.md#13_refinement/3_history::def::threshold)

**Lemma (A computable bound by both maximum degrees).**
The value $t(G)$ and the sets of minimizing roots are isomorphism invariant, in the sense that isomorphisms preserve the value and carry each set to its counterpart. They can be found in polynomial time, and

$$
                    t(G)\le b(G)\le\min\{\Delta(G),\Delta(\overline G)\}.
$$

**Proof.**

The class partition in each round, including simultaneous splitting, commutes with isomorphisms. Refinement preserves the relation of one partition refining another, since counts into a coarse class are sums of counts into the finer ones. Iteration to stability preserves it as well. If the finer partition uses a threshold at least as large, simultaneous splitting preserves this relation too.

Iterate stabilization followed by splitting at the two thresholds, repeating a terminal partition unchanged. Success therefore persists when the threshold increases. For each component try each root and find its least successful threshold by binary search from zero through the component order. There are at most that many proper changes per trial, and all operations on partitions have polynomial cost.

In a stable partition of a component containing a singleton $\{v\}$, each remaining class lies either entirely inside or entirely outside $N_F(v)$. Every such neighbor class lies in one original global color. It has size at most $b(G)$ by [restore](#13_refinement/4_parameter::lem::restore). If the threshold is $\min\{b(G),|V(B)|\}$, every neighbor of $v$ is therefore a singleton after the next split, unless this already holds. Refinement never joins classes. Starting at the marked root, induction on graph distance proves success. The remaining inequalities are in [restore](#13_refinement/4_parameter::lem::restore). $\blacksquare$

---

<a id="13_refinement/4_parameter::thm::refined"></a>`thm::refined` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/1_target::def::words](../1_model/1_target.md#1_model/1_target::def::words), [1_model/1_target::def::uniform](../1_model/1_target.md#1_model/1_target::def::uniform), [def::parameter](#13_refinement/4_parameter::def::parameter)

**Theorem (Canonical labeling with the rooted refinement threshold).**
For every finite simple undirected graph $G$ on $n$ vertices, a deterministic algorithm given its adjacency lists returns a canonical copy, a witnessing labeling and at most $(n+1)^2$ generators of its full automorphism group in at most

$$
                 C_0\,2^{a\lceil\log(t(G)+2)\rceil^2}(n+2)^C
$$

charged steps for absolute positive integers $C_0,a,C$. The algorithm is given neither the parameter nor roots.

**Proof.**

Compute the data of [comparison](#13_refinement/4_parameter::lem::comparison). For each component $B$ apply [rooted_history](3_history.md#13_refinement/3_history::prop::rooted_history) to each minimizing root, with threshold $t_B$ and the fixed global colors. Before each local calculation, compress the colors occurring in $B$ into $[|V(B)|]$ in the order of their global ranks. Keep the dictionary and restore the global ranks on every candidate before comparing or merging colored copies. This preprocessing and restoration are charged to the polynomial in $n+2$.

Isomorphic colored components have the same threshold and isomorphic rooted trials give the same rooted copy. Compare the unmarked candidates, with the root still at position zero, by the rule of [connected](../12_graph/1_main.md#12_graph/1_main::lem::connected).

Every automorphism of $B$ preserving the global colors sends a winning root to a minimizing root, which must also win. Thus the root stabilizer together with the maps between tied trials gives $\operatorname{Aut}_{\mathrm{col}}(B)$ by the proof of [connected](../12_graph/1_main.md#12_graph/1_main::lem::connected). The set of minimizing roots is nonempty, so the winning graph is reached by a real labeling. Use [components](../12_graph/1_main.md#12_graph/1_main::lem::components) and [restore](#13_refinement/4_parameter::lem::restore) to assemble the answer for $G$. The empty graph has the specified empty answer.

There are at most $n$ root trials, each using $d=\max\{5,t_B\}\le\max\{5,t(G)\}$. All rank dictionaries and all additional operations on graphs and permutation groups have polynomial bit cost. Use [execution](../1_model/2_machine.md#1_model/2_machine::lem::execution) for the machine cost. The encoding estimates in the proof of [padding](../1_model/1_target.md#1_model/1_target::lem::padding) bound the input and output lengths by a polynomial in $n+2$ independently of the parameter. Put $D_*=\max\{5,t(G)\}$. Since

$$
            \lceil\log(D_*+2)\rceil^2\le 9+\lceil\log(t(G)+2)\rceil^2,
$$

the replacement of $D_*$ by $t(G)$ costs only an absolute factor. This estimate requires no bound on $\Delta(G)$ in terms of $t(G)$. $\blacksquare$

---

<a id="13_refinement/4_parameter::prop::powers"></a>`prop::powers` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [def::residual](#13_refinement/4_parameter::def::residual), [def::parameter](#13_refinement/4_parameter::def::parameter), [13_refinement/3_history::def::threshold](3_history.md#13_refinement/3_history::def::threshold)

**Proposition (Unbounded maximum degree at threshold two).**
For each $m\ge1$ join two distinct vertices on a cycle of length $4m+1$ if their cyclic distance is at most $m$. The resulting graph has

$$
                          \Delta(G)=\Delta(\overline G)=b(G)=2m,\qquad t(G)=2 .
$$

**Proof.**

The graph is regular of degree $2m$ and the uniform partition is stable. Each vertex has $2m$ distinct nonneighbors other than itself, so the mask is zero. Mark a root. The first refinement distinguishes neighbors from nonneighbors of the root. For cyclic distance $j$ from that root on the underlying cycle, the number of common neighbors with it is

$$
          \begin{cases}
                  2m-j-1,&1\le j\le m,\\
                  2m+1-j,&m<j\le2m.
          \end{cases}
$$

Lift the centers to $0$ and $j$. The intervals $[-m,m]$ and $[j-m,j+m]$ intersect in $[j-m,m]$, with $2m+1-j$ integer points. No other translate contributes since $4m+1-j\ge2m+1$. Remove both endpoints exactly when $j\le m$. These counts distinguish all distances within each of the two first classes. Reflection about the root interchanges the two vertices at each positive distance and preserves the graph, so refinement alone cannot separate them. Splitting at threshold two succeeds, and thresholds zero and one do not. This holds at every root. $\blacksquare$
