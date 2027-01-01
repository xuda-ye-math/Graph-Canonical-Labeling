# Graph Canonical Labeling with an Excluded Topological Minor is FPT

**Xuda Ye** · Purdue University, Mathematics

[Project homepage](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/) · [Related paper](https://xuda-ye-math.github.io/Graph-Isomorphism/)

## English

Graph canonical labeling is **fixed-parameter tractable in the number of vertices of an excluded topological minor**. This includes graphs of bounded maximum degree.

Given a single simple undirected graph $G$ on $n$ vertices, each of the two deterministic algorithms returns a canonical labeled copy $C(G)$ on $\{0,\ldots,n-1\}$, an isomorphism $\lambda_G:G\to C(G)$ and at most $(n+1)^2$ generators of the **full automorphism group** of $G$. For each algorithm, two graphs receive the same labeled copy if and only if they are isomorphic.

[**Theorem 1 · Maximum degree**](Paper/main.pdf#page=12). If $G$ has maximum degree at most $d$, where $d\ge 1$ and $n\ge 2$, the algorithm uses

$$
d^{O(\log d)}n^{O(1)}
$$

bit operations. [Proof of Theorem 1](Paper/main.pdf#page=147)

[**Theorem 2 · Excluded topological minor**](Paper/main.pdf#page=12). If $G$ contains no subdivision of $K_h$, where $h\ge 3$ and $n\ge 2$, the algorithm uses

$$
h^{O(\log h)}n^{O(1)}
$$

bit operations. [Proof of Theorem 2](Paper/main.pdf#page=175)

Both algorithms take only the graph as input. Neither a parameter bound nor a decomposition is required. The exponents of $n$ are absolute. The second bound holds for [any excluded topological minor on $h$ vertices](Paper/main.pdf#page=176), since a subdivision of $K_h$ contains a subdivision of every such graph.

### How does Theorem 2 extend Theorem 1?

Every branch vertex in a subdivision of $K_{d+2}$ has degree at least $d+1$. Taking $h=d+2$ therefore recovers the maximum-degree bound. Theorem 2 also covers stars of arbitrarily large degree, since no star contains a subdivision of $K_3$.

The distinction between **minors** and **topological minors** already matters at maximum degree three. [Replace each vertex of a clique by a binary tree](Paper/main.pdf#page=13), using a different leaf for each incident edge. Contracting the trees recovers the clique, yet the graph contains no subdivision of $K_5$.

### Why keep all the symmetries?

[<img src="assets/branches.svg" alt="Attach vertex 6 to vertices 2 and 4 of T to form A, or to 2 and 5 to form B." width="540">](Paper/main.pdf#page=2)

In the [Preface](Paper/main.pdf#page=2), the tree $T$ has two long branches. A symmetry can exchange $4$ and $5$ only by exchanging $2$ and $3$ as well. It cannot take the pair $\{2,4\}$ to $\{2,5\}$. Adding vertex $6$ at the first pair creates a triangle in $A$. The second choice gives the triangle-free graph $B$.

Two labelings can give the same graph. With maps composed from left to right, all labelings giving the chosen copy form the coset $\mathrm{Aut}(G)\lambda_G$. When the algorithm adds a layer of vertices, it uses this whole set of choices to determine which attachments can occur together.

### Reading routes

| Question | Paper | Proof outline |
| --- | --- | --- |
| How does the algorithm add one layer? | [Lemma 3.1](Paper/main.pdf#page=24) | [Extending a labeling](Pseudo-Proofs/12_graph/1_main.md#12_graph/1_main::lem::extension) |
| Why is the exponent independent of the degree? | [Chapter 22](Paper/main.pdf#page=144) | [The recurrence](Pseudo-Proofs/11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) |
| When can color refinement give a smaller parameter? | [Theorem 24.11](Paper/main.pdf#page=155) | [Refinement threshold](Pseudo-Proofs/13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined) |
| How are overlapping attachments chosen together? | [Theorem 26.2](Paper/main.pdf#page=162) | [Simultaneous choice](Pseudo-Proofs/14_attachments/2_records.md#14_attachments/2_records::thm::bounded) |
| When does a map on the core extend to the whole piece? | [Lemma 28.3](Paper/main.pdf#page=172) | [Extension criterion](Pseudo-Proofs/15_topological/3_assembly.md#15_topological/3_assembly::lem::extension) |
| Why is each piece processed only once? | [Proposition 28.7](Paper/main.pdf#page=175) | [Cost of the decomposition](Pseudo-Proofs/15_topological/4_main.md#15_topological/4_main::prop::forest_cost) |

The [proof outline](Pseudo-Proofs/README.md#reading-order) is organized into 15 chapters. The [proof reader](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/Pseudo-Proofs/dependencies.html) links individual statements to the corresponding pages of the paper and shows which results they use.

### Lean verification

Formal verification of both main theorems in Lean 4 is planned for future work.

## 中文

以所排除的拓扑子式的顶点数为参数，图规范标号问题是**固定参数可解的（FPT）**。最大度有界的情形是这一结果的特例。

给定一张有 $n$ 个顶点的简单无向图 $G$，本文的两个确定性算法各自输出顶点集为 $\{0,\ldots,n-1\}$ 的规范标号图 $C(G)$、一个同构映射 $\lambda_G:G\to C(G)$，以及 $G$ 的**完整自同构群**的一组生成元，个数至多为 $(n+1)^2$。对同一个算法，两张图得到相同的规范标号图，当且仅当它们同构。

[**定理 1 · 最大度**](Paper/main.pdf#page=12)　设 $n\ge 2$，$d\ge 1$。若 $G$ 的最大度不超过 $d$，则算法所需的比特操作次数为

$$
d^{O(\log d)}n^{O(1)}.
$$

[定理 1 的证明](Paper/main.pdf#page=147)

[**定理 2 · 排除拓扑子式**](Paper/main.pdf#page=12)　设 $n\ge 2$，$h\ge 3$。若 $G$ 不含 $K_h$ 的任何细分作为子图，则算法所需的比特操作次数为

$$
h^{O(\log h)}n^{O(1)}.
$$

[定理 2 的证明](Paper/main.pdf#page=175)

两个算法都只需输入图，无需给出参数或图的分解。$n$ 的指数均为绝对常数。由于 $K_h$ 的任意细分都包含每个 $h$ 阶简单图的某个细分，定理 2 的时间界也适用于[排除任意给定的 $h$ 阶图作为拓扑子式的情形](Paper/main.pdf#page=176)。

### 定理 2 如何推广定理 1？

在 $K_{d+2}$ 的任意细分中，每个分支顶点的度至少为 $d+1$。因此，取 $h=d+2$ 就得到定理 1 的时间界。反过来，星图的最大度可以任意大，却不含 $K_3$ 的任何细分。

即使最大度只有三，**普通子式**和**拓扑子式**的区别也很重要。把任意大的完全图的[每个顶点替换为一棵二叉树](Paper/main.pdf#page=13)，让原来与该顶点关联的边分别接在不同的叶子上。收缩每棵树就能恢复原来的完全图，但所得图的最大度只有三，因此不含 $K_5$ 的任何细分。

### 为什么要保留全部自同构？

看上图中的树 $T$。要交换 $4$ 和 $5$，就必须同时交换 $2$ 和 $3$。因此，没有自同构能把 $\{2,4\}$ 变成 $\{2,5\}$。把新顶点 $6$ 连到第一对顶点上，图 $A$ 就多了一个三角形。连到第二对顶点上，得到的图 $B$ 没有三角形。

不同的标号可能产生同一张标号图。约定映射从左到右复合，则所有得到规范标号图的标号恰好组成陪集 $\mathrm{Aut}(G)\lambda_G$。逐层加入新顶点时，算法利用这个陪集判断哪些连接方式能在同一个标号下同时实现。

### 阅读路线

| 问题 | 论文 | 证明提纲 |
| --- | --- | --- |
| 如何逐层扩展标号？ | [引理 3.1](Paper/main.pdf#page=24) | [标号的延拓](Pseudo-Proofs/12_graph/1_main.md#12_graph/1_main::lem::extension) |
| 为什么顶点数的指数与最大度无关？ | [第 22 章](Paper/main.pdf#page=144) | [递推式](Pseudo-Proofs/11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) |
| 什么时候可以用颜色细化得到更小的参数？ | [定理 24.11](Paper/main.pdf#page=155) | [细化阈值](Pseudo-Proofs/13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined) |
| 多个子图的边界有重叠时，如何同时确定它们的接法？ | [定理 26.2](Paper/main.pdf#page=162) | [同时选择](Pseudo-Proofs/14_attachments/2_records.md#14_attachments/2_records::thm::bounded) |
| 核心上的映射何时能延拓到当前分解块？ | [引理 28.3](Paper/main.pdf#page=172) | [延拓判据](Pseudo-Proofs/15_topological/3_assembly.md#15_topological/3_assembly::lem::extension) |
| 为什么每个分解块只需处理一次？ | [命题 28.7](Paper/main.pdf#page=175) | [分解的总代价](Pseudo-Proofs/15_topological/4_main.md#15_topological/4_main::prop::forest_cost) |

[证明提纲](Pseudo-Proofs/README.md#reading-order)共 15 章。[证明阅读器](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/Pseudo-Proofs/dependencies.html?lang=zh)可以从每个条目跳转到论文的相应页面，也可以查看证明所用的结果。

### Lean 形式化验证

计划在后续工作中使用 Lean 4 对两条主定理进行形式化验证。

Questions and corrections · 问题与建议请联系 [Xuda Ye](mailto:ye481@purdue.edu)。
