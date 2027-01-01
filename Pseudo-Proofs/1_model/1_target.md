---
namespace: 1_model/1_target
imports: []
---

# Canonical labeling of a single graph

The input is one graph. A choice must agree across presentations even when no second presentation is available to compare with it.

<a id="1_model/1_target::def::instance"></a>`def::instance`

**Definition (Graph and presentation).**
Write $[n]=\{0,\ldots,n-1\}$. A finite simple undirected graph $G$ has a presentation on $[n]$ with a row $r_i$ for each $i\in[n]$. Row $r_i$ lists the neighbors of $i$ exactly once in any order. Its length is the degree of $i$. Write $\Delta(G)$ for the largest degree, with $\Delta(G)=0$ if $n=0$.

A bijection $\sigma$ between two vertex sets is an isomorphism from $G$ to $H$ when

$$
    \{i,j\}\in E(G)\quad\Longleftrightarrow\quad
    \{i^\sigma,j^\sigma\}\in E(H)
$$

for every pair of distinct vertices. Write $\operatorname{Iso}(G,H)$ for the set of isomorphisms and $\operatorname{Aut}(G)=\operatorname{Iso}(G,G)$. Products act from left to right, so $(i^\sigma)^\tau=i^{\sigma\tau}$. Write $G^\sigma$ for the graph obtained by transporting both endpoints of every edge along $\sigma$.

---

<a id="1_model/1_target::def::labeling"></a>`def::labeling` << [def::instance](#1_model/1_target::def::instance)

**Definition (Canonical graph, labeling and group).**
The output consists of a graph $C(G)$ on $[n]$, a bijection $\lambda_G$ satisfying $G^{\lambda_G}=C(G)$ and a list of at most $(n+1)^2$ permutations generating $\operatorname{Aut}(G)$. An empty list generates the trivial group. For every pair of presentations, including arbitrary changes of vertex names and row orders, the graph must satisfy

$$
               C(G)=C(H)\quad\Longleftrightarrow\quad G\simeq H .
$$

The map and the generating list may depend on the presentation. The canonical graph is an actual labeled copy. Any rule selecting one such copy per isomorphism class is admissible. At order zero the graph and the map are empty and we return the empty list.

---

<a id="1_model/1_target::lem::all_maps"></a>`lem::all_maps` << [def::instance](#1_model/1_target::def::instance), [def::labeling](#1_model/1_target::def::labeling)

**Lemma (All labelings onto the chosen copy).**
The output describes every labeling onto the chosen copy. If $C(G)=C(H)$ it also describes all isomorphisms between $G$ and $H$.

**Proof.**

Two maps $\mu,\lambda_G$ onto that copy differ by the automorphism $\mu\lambda_G^{-1}$ of $G$. Precomposing $\lambda_G$ with any automorphism of $G$ preserves the image. Hence

$$
 \operatorname{Iso}(G,C(G))=\operatorname{Aut}(G)\lambda_G .
$$

If the copies agree, composition on the right with $\lambda_H^{-1}$ gives

$$
 \operatorname{Iso}(G,H)
   =\operatorname{Aut}(G)\lambda_G\lambda_H^{-1}
   =\lambda_G\lambda_H^{-1}\operatorname{Aut}(H).
$$

In particular the equality of the chosen copies already implies isomorphism by reachability. $\blacksquare$

---

<a id="1_model/1_target::def::words"></a>`def::words` << [def::instance](#1_model/1_target::def::instance), [def::labeling](#1_model/1_target::def::labeling)

**Definition (Input and output words).**
Use the same list convention throughout the graph interface. Code a natural number $j$ by $u(j)=1^j0$, a label $i$ by $u(i+1)$ and a list by its length followed by its entries. A vector of specified length includes that length. The input is $u(n)$ followed by the vector of rows in vertex order.

Write $u(n)$ and the vector of rows of $C(G)$ with each row sorted increasingly, then the image vector of $\lambda_G$ in vertex order, then the list of image vectors of the returned generators. Require exact parsing with no trailing bits. At order zero the input is $00$ and the output is $0000$.

---

<a id="1_model/1_target::def::uniform"></a>`def::uniform` << [def::instance](#1_model/1_target::def::instance), [def::labeling](#1_model/1_target::def::labeling), [def::words](#1_model/1_target::def::words)

**Definition (One program and a uniform bit bound).**
Use a deterministic machine with a fixed finite number of bit stacks and initially zero memory indexed by bit strings. The first stack initially holds the input and the second holds the output at termination. A push, pop, test or elementary control step costs one. Reading or writing a bit at address $w$ costs $|w|+2$. Add the input and output lengths to the step count. All logarithms are to base two.

There must be one program and absolute positive integers $C_0,a,C$ such that, for all $n,d\ge0$, every presentation of a graph of order $n$ and maximum degree at most $d$ receives a correct answer in at most

$$
                   C_0\,2^{a\lceil\log(d+2)\rceil^2}(n+2)^C
$$

charged steps. The input includes neither a degree bound nor a certificate. In particular the same program must make the same choice of graph under all valid degree bounds on a given input.

---

<a id="1_model/1_target::lem::padding"></a>`lem::padding` << [def::words](#1_model/1_target::def::words), [def::uniform](#1_model/1_target::def::uniform)

**Lemma (Measured degree and coding).**
The internal calculation can use $D=\max\{5,\Delta(G)\}$, binary coordinates and ordinary arrays. A bound $2^{O(\lceil\log(D+2)\rceil^2)}(n+2)^{O(1)}$ in charged bit operations on that calculation suffices for the uniform bound. The same conclusion holds with binary row lengths and binary labels at the graph interface.

**Proof.**

A unary field ends at its first zero. Each row length is at most $n$ and a label code has length at most $n+1$. A graph word has length at most $2(n+1)+n(n+1)^2$. A permutation vector has length at most $(n+1)^2$. With $b=(n+1)^2$, the remainder of the output after the graph word has length at most $b+(b+1)+b^2$.

Repeated scans suffice to check the lengths, label ranges, distinctness, absence of loops and reciprocity of adjacency, to read the maximum row length and to sort the output rows. All these operations cost a polynomial in $n+2$ on valid inputs. A binary version can keep $u(n)$ and use $\lceil\log(n+2)\rceil$ bits per label and row length and $\lceil\log(b+1)\rceil$ bits for the generator count. Conversion in both directions has polynomial cost and preserves all decoded objects.

Finally,

$$
 \lceil\log(D+2)\rceil^2
 \le \max\{9,\lceil\log(d+2)\rceil^2\}
 \le 9+\lceil\log(d+2)\rceil^2.
$$

Increase the absolute constants to absorb the factor from the first term and the coding costs. This includes edgeless and empty graphs. $\blacksquare$

---

<a id="1_model/1_target::lem::public_bound"></a>`lem::public_bound` << [def::instance](#1_model/1_target::def::instance), [def::uniform](#1_model/1_target::def::uniform)

**Lemma (The degree bound for graphs with an edge).**
For $n\ge2$ and $d\ge1$ the strict bound of [uniform](#1_model/1_target::def::uniform) implies, for absolute positive integers $a',b'$,

$$
             T(n,d)\le d^{a'\lceil\log d\rceil}n^{b'}
                       =d^{O(\log d)}n^{O(1)}.
$$

In particular this notation applies to every graph containing an edge, with $d=\Delta(G)$.

**Proof.**

For $d\ge2$, one has $\lceil\log(d+2)\rceil\le\log d+2\le3\log d$. Thus

$$
          2^{a\lceil\log(d+2)\rceil^2}
               \le d^{9a\log d}
               \le d^{9a\lceil\log d\rceil}.
$$

For $d=1$ the degree factor in the strict estimate is $2^{4a}$ and the displayed power of $d$ is $1$. A graph of maximum degree exactly one contains an edge, hence has $n\ge2$. In both cases $n+2\le2n$ and $C_0 2^{4a+C}\le n^{\lceil\log C_0\rceil+4a+C}$. Taking $a'=9a$ and $b'=2C+4a+\lceil\log C_0\rceil$ suffices.

For maximum degree zero the unique graph of the specified order is edgeless. The identity is a labeling, and adjacent transpositions generate its full symmetric group by sorting. For order zero or one the list is empty. This case takes polynomial time including the output and requires no expression involving $\log 0$. $\blacksquare$
