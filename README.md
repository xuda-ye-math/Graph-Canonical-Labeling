# Graph Canonical Labeling at Bounded Maximum Degree is FPT

**Xuda Ye** · Purdue University, Mathematics

[Project homepage](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/) · [Related paper](https://xuda-ye-math.github.io/Graph-Isomorphism/)

## English

Graph canonical labeling is **fixed-parameter tractable in the maximum degree**.

[**Theorem 1**](Paper/main.pdf#page=11). Given a single simple undirected graph $G$ on $n$ vertices, a deterministic algorithm returns a canonical labeled copy $C(G)$ on $\{0,\ldots,n-1\}$, an isomorphism $\lambda_G$ from $G$ to $C(G)$ and at most $(n+1)^2$ generators of the **full automorphism group** of $G$. Two graphs receive the same labeled copy if and only if they are isomorphic.

For $n\ge 2$ and maximum degree at most $d$, where $d\ge 1$, the worst-case bit complexity satisfies

$$
T(n,d)\le d^{O(\log d)}n^{O(1)}.
$$

The graph is the only input. The exponent of $n$ is independent of $d$. In particular, the algorithm runs in [polynomial time](Paper/main.pdf#page=146) whenever $d\le 2^{O(\sqrt{\log n})}$.

### Why keep all the symmetries?

[<img src="assets/branches.svg" alt="Attach vertex 6 to vertices 2 and 4 of T to form A, or to 2 and 5 to form B." width="540">](Paper/main.pdf#page=2)

In the [Preface](Paper/main.pdf#page=2), the tree $T$ has two long branches. A symmetry can exchange $4$ and $5$ only by exchanging $2$ and $3$ as well. It cannot take the pair $\{2,4\}$ to $\{2,5\}$. Adding vertex $6$ at the first pair creates a triangle in $A$. The second choice gives the triangle-free graph $B$.

Two labelings can give the same graph. With maps composed from left to right, all labelings giving the chosen copy form the coset $\mathrm{Aut}(G)\lambda_G$. When the algorithm adds a layer of vertices, it uses this whole set of choices to determine which attachments can occur together.

### Reading routes

| Question | Paper | Proof outline |
| --- | --- | --- |
| How does the algorithm add one layer? | [Lemma 3.1](Paper/main.pdf#page=23) | [Extending a labeling](Pseudo-Proofs/12_graph/1_main.md#12_graph/1_main::lem::extension) |
| Why is the exponent independent of the degree? | [Chapter 22](Paper/main.pdf#page=143) | [The recurrence](Pseudo-Proofs/11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) |
| When can color refinement give a smaller parameter? | [Theorem 24.11](Paper/main.pdf#page=154) | [Refinement threshold](Pseudo-Proofs/13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined) |

The [proof outline](Pseudo-Proofs/README.md#reading-order) is organized into 13 chapters. The [proof reader](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/Pseudo-Proofs/dependencies.html) links individual statements to the corresponding pages of the paper and shows which results they use.

### Lean verification

Formal verification of the main theorem in Lean 4 is planned for future work.

## 中文

以最大度为参数，图规范标号问题是**固定参数可解的（FPT）**。

[**定理 1**](Paper/main.pdf#page=11)　给定一张有 $n$ 个顶点的简单无向图 $G$，存在确定性算法，输出顶点集为 $\{0,\ldots,n-1\}$ 的规范标号图 $C(G)$、从 $G$ 到 $C(G)$ 的一个同构映射 $\lambda_G$，以及 $G$ 的**完整自同构群**的一组生成元，生成元个数至多为 $(n+1)^2$。两张图得到相同的规范标号图，当且仅当它们同构。

当 $n\ge 2$、$d\ge 1$ 且图的最大度不超过 $d$ 时，最坏情形下的比特操作次数满足

$$
T(n,d)\le d^{O(\log d)}n^{O(1)}.
$$

算法只需输入图，无需给出 $d$。$n$ 的指数与 $d$ 无关。因此，只要 $d\le 2^{O(\sqrt{\log n})}$，算法就能在[多项式时间](Paper/main.pdf#page=146)内完成。

### 为什么要保留全部自同构？

看上图中的树 $T$。要交换 $4$ 和 $5$，就必须同时交换 $2$ 和 $3$。因此，没有自同构能把 $\{2,4\}$ 变成 $\{2,5\}$。把新顶点 $6$ 连到第一对顶点上，图 $A$ 就多了一个三角形。连到第二对顶点上，得到的图 $B$ 没有三角形。

不同的标号可能产生同一张标号图。约定映射从左到右复合，则所有得到规范标号图的标号恰好组成陪集 $\mathrm{Aut}(G)\lambda_G$。逐层加入新顶点时，算法利用这个陪集判断哪些连接方式能在同一个标号下同时实现。

### 阅读路线

| 问题 | 论文 | 证明提纲 |
| --- | --- | --- |
| 如何逐层扩展标号？ | [引理 3.1](Paper/main.pdf#page=23) | [标号的延拓](Pseudo-Proofs/12_graph/1_main.md#12_graph/1_main::lem::extension) |
| 为什么顶点数的指数与最大度无关？ | [第 22 章](Paper/main.pdf#page=143) | [递推式](Pseudo-Proofs/11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) |
| 什么时候可以用颜色细化得到更小的参数？ | [定理 24.11](Paper/main.pdf#page=154) | [细化阈值](Pseudo-Proofs/13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined) |

[证明提纲](Pseudo-Proofs/README.md#reading-order)共 13 章。[证明阅读器](https://xuda-ye-math.github.io/Graph-Canonical-Labeling/Pseudo-Proofs/dependencies.html?lang=zh)可以从每个条目跳转到论文的相应页面，也可以查看证明所用的结果。

### Lean 形式化验证

计划在后续工作中使用 Lean 4 对主定理进行形式化验证。

Questions and corrections · 问题与建议请联系 [Xuda Ye](mailto:ye481@purdue.edu)。
