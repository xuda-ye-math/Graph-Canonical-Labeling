---
namespace: 15_topological/1_cores
imports:
  - ../1_model/1_target.md
  - ../13_refinement/3_history.md
---

# One invariant core per piece

The cuts will be determined by a single graph, before choosing a labeling. We use the one-expansion rule of [YCZ_cores](../references.md#references::ref::YCZ_cores) with a list of all successful roots of a chosen set. All structural tests ignore any extra input colors.

<a id="15_topological/1_cores::def::exclusion"></a>`def::exclusion` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Definition (Excluded subdivision).**
A graph $F$ is a topological minor of $G$ if a subdivision of $F$ is a subgraph of $G$. The branch vertices are distinct and the paths replacing edges have pairwise disjoint interiors avoiding the branch vertices. Write $K_h$ for the complete graph of order $h$. We use $h\ge3$. Excluding $K_h$ as a topological minor is inherited by every subgraph.

---

<a id="15_topological/1_cores::def::closure"></a>`def::closure` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance), [13_refinement/3_history::def::threshold](../13_refinement/3_history.md#13_refinement/3_history::def::threshold)

**Definition (Two closures).**
Fix an integer $t\ge5$. In a graph with vertex colors and colors on both orientations of each edge, start with the vertex colors and separate each seed of a set $A$ into a distinct singleton. At a refinement round keep the old class and count neighbors in each old class by the ordered pair of outgoing and incoming arc colors. Refine simultaneously to stability. Split each class of size from two through $t$ simultaneously into singletons and repeat. Stop when neither operation changes the partition. The closure is the union of its singleton classes.

Write $\operatorname{cl}_t(P,A)$ for ordinary closure, using the uncolored graph $P$. For a pair coloring $\chi$ on $W$ write $\operatorname{cl}_t(W,\chi,A)$ for closure on the complete graph with vertex colors $\chi(v,v)$ and arc colors

$$
             (\mathbf 1_{\{v,w\}\in E(W)},\chi(v,w))\qquad(v\ne w).
$$

Thus a nonneighbor also contributes in the second calculation. As in [threshold](../13_refinement/3_history.md#13_refinement/3_history::def::threshold), only the partition matters. The process can finish with classes of size greater than $t$. It has at most as many proper changes as vertices.

---

<a id="15_topological/1_cores::def::diagonal"></a>`def::diagonal` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Definition (Pair colors on an interior).**
On a nonempty connected graph $W$ run three-dimensional Weisfeiler–Leman refinement. The color of a triple initially records all equalities and adjacencies. Retain the old color of $(u,v,w)$ and append the multiset

$$
          \{\!\{(\xi(a,v,w),\xi(u,a,w),\xi(u,v,a)):a\in V(W)\}\!\}.
$$

Here $\xi$ denotes the previous coloring and the same $a$ supplies all three replacements. Sort the signatures lexicographically and assign ranks. At the first stable partition use the resulting colors $\xi_\infty$ to define

$$
                         \chi_W(v,w)=\xi_\infty(v,w,w).
$$

Order the nonempty diagonal classes by the value of $\chi_W(v,v)$. Isomorphisms preserve the order. There are at most $|V(W)|^3$ proper refinements, each of polynomial cost.

---

<a id="15_topological/1_cores::lem::structure"></a>`lem::structure` << [def::exclusion](#15_topological/1_cores::def::exclusion), [def::closure](#15_topological/1_cores::def::closure), [def::diagonal](#15_topological/1_cores::def::diagonal)

**Lemma (Two structural bounds).**
Suppose the graphs below contain no subdivision of $K_h$.

1. For $t\ge3h^3$, any seed set $A$ in $P$ and $D=\operatorname{cl}_t(P,A)$, every component $Z$ of $P-D$ has fewer than $h$ neighbors in $D$.
2. For an absolute constant $c_*$, whenever $t\ge c_*h^5$ and $W$ is nonempty and connected, some diagonal class $X$ satisfies

   $$
                 X\subseteq\operatorname{cl}_t(W,\chi_W,\{v\})
                 \qquad\text{for every }v\in X .
   $$

**Proof.**

1. **The boundary.** Use the structural lemma for an equitable coloring in [GNW](../references.md#references::ref::GNW). For a component $Z$ of $P-D$ take $V_2$ to be the union of the final classes meeting $Z$ and $V_1=N_P(V_2)$. A nonsingleton class outside $V_2$ adjacent to one of its classes would meet $Z$ by stability of the counts. Hence $N_P(Z)\subseteq V_1\subseteq D$. On the induced graph on $V_1\cup V_2$ the partition is equitable since we kept whole classes. The class graph on $V_2$ is connected by connectedness of $Z$, and each class there has size greater than $t$. If $|V_1|\ge h$, the cited lemma gives a subdivision of $K_h$, a contradiction.

2. **Joint stability.** In the diagonal class argument of [Neuen_topological](../references.md#references::ref::Neuen_topological) use stability under both operations. A refinement round alone may preserve a partition that still has small classes to split. Put $D(u)=\operatorname{cl}_t(W,\chi_W,\{u\})$ with the pair colors of [diagonal](#15_topological/1_cores::def::diagonal) and the convention in [closure](#15_topological/1_cores::def::closure). Both operations preserve the refinement order, by summing counts and because a part of a small cell is small. Thus alternating a single refinement round and a split $|V(W)|$ times gives the same coarsest common stable refinement for each seed.

   The stable triple color $\xi_\infty(u,v,w)$ determines the colors of triples obtained by permuting positions or copying an entry. For permutation use induction on the rounds. For copying select the replacement recognized by equality with the retained entry. We claim that the same color determines whether $v,w$ are in the same class for seed $u$ at each stage. Initially this uses the diagonal colors and equality. For a split count the class of $v$ via the replacements of $w$.

   For refinement the color of $(u,v,z)$ gives the counts from $v$ into the class of $z$. The joint replacements give the colors of $(u,a,z)$ for class membership and $(u,v,a)$ for both arc colors, omitting $a=v$. At $(u,v,w)$ the replacement multiset gives the colors of $(u,v,z)$ and $(u,z,w)$ together for each $z$. Thus all counts from $v$ and $w$ into the same old classes can be compared.

3. **The starting set.** In particular $\chi_W(u,v)$ determines membership of $v$ in $D(u)$. The directed graph with arcs $uv$ for $v\in D(u)\setminus\{u\}$ therefore has $\chi_W$ as a stable pair coloring, since the replacements at $(u,v,v)$ also determine the multiset of pairs $(\chi_W(u,a),\chi_W(a,v))$.

   The final partition for $u$ refines the initial one for each $v\in D(u)$, giving $D(v)\subseteq D(u)$. It is also stable under ordinary counts by the adjacency bit. Restarting ordinary closure at $D(u)$ gives exactly $D(u)$, so part 1 applies. For $x\in D(u)$ each set $\{y:\chi_W(x,y)=c\}$ is a union of final classes. If its size is at most $t$, it lies in $D(u)$.

   Use the maximal color and disjointness argument of [Neuen_topological](../references.md#references::ref::Neuen_topological) with these properties. Take a diagonal class $X$ meeting a sink strongly connected component. Every vertex of $X$ belongs to such a component by stability, and $D(v)$ is its component for $v\in X$. Two such sets are equal or disjoint. The disjoint case forces a subdivision of $K_h$ at the threshold of equation (1) there, an absolute constant times $h^5$. Thus the sets agree and contain all of $X$. $\blacksquare$

---

<a id="15_topological/1_cores::def::piece"></a>`def::piece` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Definition (A piece with marked boundary).**
A piece $(P,S)$ is a connected induced subgraph $P$ with a marked set $S$ of vertices such that the interior $W=P-S$ is nonempty and connected. Its isomorphisms carry $S$ onto the other boundary, allowing permutations within $S$. If vertex and arc colors with fixed names are supplied they are retained as well. The boundary is an extra bit, independent of those names. The roots of the forest are the connected components with empty boundary.

---

<a id="15_topological/1_cores::def::rule"></a>`def::rule` << [def::piece](#15_topological/1_cores::def::piece), [def::diagonal](#15_topological/1_cores::def::diagonal), [def::closure](#15_topological/1_cores::def::closure)

**Definition (The test at threshold $t$).**
At a piece $(P,S)$ reject the threshold if $|S|>t$. In the interior $W$ try $V(W)$ first and then the diagonal classes in order. Choose the first candidate $X$ with nonempty set

$$
           B_X=\{v\in X:X\subseteq\operatorname{cl}_t(W,\chi_W,\{v\})\}.
$$

Reject if none exists. Use the entire set $X$ in one ordinary closure on the piece,

$$
                         D=\operatorname{cl}_t(P,S\cup X).
$$

Call $D$ the core. For every component $Z$ of $P-D$, identified with its vertex set, put

$$
     U_Z=N_P(Z)=\{u\notin Z:\text{some }z\in Z\text{ is adjacent to }u\},
     \qquad P_Z=P[Z\cup U_Z].
$$

Use $(P_Z,U_Z)$ as a child and test it by the same rule. Its only boundary bit marks $U_Z$. In particular an old mark from $S$ is never inherited as a second mark. Success requires every piece to pass. The forest is unordered. Write $\tau_{\mathrm{size}}(G)$ for the least successful $t\ge5$.

---

<a id="15_topological/1_cores::lem::forest"></a>`lem::forest` << [def::rule](#15_topological/1_cores::def::rule), [def::piece](#15_topological/1_cores::def::piece)

**Lemma (A forest independent of root choices).**
For fixed $t$ the outcome of the test is invariant under isomorphism. On success all chosen sets, cores, children and trial sets $B_X$ correspond under isomorphisms of pieces. The number of pieces tested is at most $n$ even on a failed run. On a successful run

$$
                    \sum_{(P,S)}|B_X|\le n .
$$

**Proof.**

All candidates, their order and the seed tests are intrinsic by [diagonal](#15_topological/1_cores::def::diagonal) and [closure](#15_topological/1_cores::def::closure). The core is computed before selecting any particular $v\in B_X$. Thus isomorphisms carry cores to cores and components to components, preserving their boundaries. Each $U_Z$ lies in $D$. The child is connected since every boundary vertex meets $Z$, and its interior is $Z$.

The old interior is the disjoint union of $D\setminus S$ and the child interiors. The first part contains $B_X\subseteq X$ and is nonempty. Hence the interior strictly decreases even when $P_Z=P$. The sets $D\setminus S$ consumed at distinct pieces are disjoint across the whole forest. Unexpanded pieces at failure still have nonempty, disjoint interiors disjoint from the consumed vertices. Counting one vertex per piece gives both assertions, using all of $B_X$ in the successful count. $\blacksquare$

---

<a id="15_topological/1_cores::prop::threshold"></a>`prop::threshold` << [def::rule](#15_topological/1_cores::def::rule), [def::exclusion](#15_topological/1_cores::def::exclusion), [def::piece](#15_topological/1_cores::def::piece), [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Proposition (A parameter obtained from the graph).**
The integer $\tau_{\mathrm{size}}(G)$ is a polynomial-time computable isomorphism invariant of every graph. It satisfies

$$
     \tau_{\mathrm{size}}(G)\le\max\{5,\Delta(G)\},\qquad
     \tau_{\mathrm{size}}(G)=O(h^5)
          \quad\text{if }G\text{ contains no subdivision of }K_h.
$$

**Proof.**

At $t\ge\Delta(G)$ one seed in a connected component reaches the whole component. In a jointly stable partition every class containing a neighbor of a singleton lies inside its neighborhood, by refinement. Thus its size is at most $t$ and it is a singleton. Propagate along paths. The same argument applies to pair closure because of the adjacency bit. Hence the first candidate at every root works and the ordinary core is the whole component. For the empty graph the test succeeds vacuously.

For the second estimate take an integer $t$ at least $\max\{5,3h^3,c_*h^5,h\}$. At any piece, $W$ and $P$ inherit the exclusion. By [structure](#15_topological/1_cores::lem::structure) at least one candidate succeeds in $W$, and the ordinary closure in $P$ gives $|U_Z|<h$ for every child. This proves success by decreasing interior size.

Test the integers from $5$ through $\max\{5,n\}$ in order, stopping at the first success. By [forest](#15_topological/1_cores::lem::forest) each test uses polynomially many computations of [diagonal](#15_topological/1_cores::def::diagonal) and [closure](#15_topological/1_cores::def::closure), all in polynomial time. No monotonicity of the test is used. No group algorithm runs at a rejected threshold. $\blacksquare$
