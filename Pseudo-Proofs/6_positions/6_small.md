---
namespace: 6_positions/6_small
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/3_solvable.md
  - 1_problem.md
  - 2_layers.md
  - 3_kernels.md
  - 4_rows.md
  - 5_frames.md
---

# Small simple sections

The only passive factor in this calculation is a solvable permutation group. We give a bound for the cyclic problem that tolerates a constant factor change of the total width, because only eight changes of the list will be used.

<a id="6_positions/6_small::def::small"></a>`def::small` << [6_positions/1_problem::def::named](1_problem.md#6_positions/1_problem::def::named), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Definition (Small sections and the input order bound).**
Fix an integer $\mathfrak r\ge3$ and a threshold

$$
                      B_*=\lceil\mathfrak r^{7/4}\rceil .
$$

A group is small for this threshold if every nonabelian simple section has log order at most $B_*$. A small-section input has the named matrix positions of [named](1_problem.md#6_positions/1_problem::def::named), each small, with

$$
 \sum_i w_i\le W,\qquad w_i\le\mathfrak r,\qquad
 \lceil\log(s+2)\rceil\le\mathfrak r,\qquad
                   \log|G_i|\le C_2\mathfrak r^{7/8}w_i
$$

for a fixed constant $C_2$. The last condition is a separate assumption on the sizes of the explicit groups in this special case. For instance the upper unitriangular group of degree $\mathfrak r$ over $\mathbf F_2$ is solvable but has log order $\mathfrak r(\mathfrak r-1)/2$. All positions remain subject to the original joint subgroup constraints.

---

<a id="6_positions/6_small::lem::closure"></a>`lem::closure` << [def::small](#6_positions/6_small::def::small)

**Lemma (Closure of the small groups).**
Smallness is equivalent to the indicated log order bound on nonabelian composition factors. It passes to subgroups, quotients, finite products and extensions.

**Proof.**

Let $N\trianglelefteq G$ and let a subgroup $D\le G$ map onto a nonabelian simple group $T$. The image of $D\cap N$ is normal in $T$. If it is all of $T$, then $T$ is a section of $N$. Otherwise the epimorphism factors through $DN/N$, making $T$ a section of $G/N$. Apply this repeatedly down a composition series. Each such $T$ is a section of a nonabelian composition factor and has order at most its order. Conversely a composition factor is itself a section. This gives the equivalence and the extension property. The other closure statements follow from the definition and from taking extensions. $\blacksquare$

---

<a id="6_positions/6_small::lem::change"></a>`lem::change` << [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/5_frames::def::frame](5_frames.md#6_positions/5_frames::def::frame), [6_positions/5_frames::def::gap](5_frames.md#6_positions/5_frames::def::gap), [def::small](#6_positions/6_small::def::small), [6_positions/4_rows::def::batch](4_rows.md#6_positions/4_rows::def::batch), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge)

**Lemma (One change when the passive factor is solvable).**
Suppose a residual group $J$ has the movement gap on the active positions of [frame](5_frames.md#6_positions/5_frames::def::frame), with all listed positions active and small. Allow the active representations to have central kernel. At this step use

$$
 \begin{aligned}
      w_i&=n_i\lceil\log Q_i\rceil,\qquad
      W_a=\sum_i w_i,\qquad U=\sum_i n_i^2\log Q_i,\qquad
      \lambda=\log(r_0+2) .
 \end{aligned}
$$

There is a subgroup $B\le J$ of log index $O(W_a(1+\lambda^3/t))$. For each left coset $aB$, the cyclic problem in prime dimension $m$ reduces to cyclic problems in a new product with sum of prime dimensions at most $m$. The product has a solvable passive factor and small active listed groups $G'_j$ with central-kernel matrix actions of dimension $h_j$ over fields of sizes $Q'_j$ in characteristic $p$. For $w'_j=h_j\lceil\log Q'_j\rceil$ the bounds are

$$
 \begin{aligned}
  W'_a=\sum_jw'_j&=O(W_a),&
  U'=\sum_j h_j^2\log Q'_j&\le C_3 U/t,\qquad r'_0=O(r_0),\\
  \log|G'_j|&=O\bigl(\mathfrak r^{7/8}w'_j\bigr),&
  b'_j=\log\max_{g\in G'_j}|g|&=O(w'_j).
 \end{aligned}
$$

The new list satisfies the active width and order conditions with $r'_0$ and absolute constants. Construction before enumeration and direct work per coset each cost $2^{O(r_0^2)}N^{O(1)}$ bit operations.

**Proof.**

A perfect group maps trivially into a solvable group. Thus the gap here holds for every nontrivial perfect subgroup of $J$. All active widths are at most $r_0$, each matrix action has central kernel in the specified characteristic, and there is only the solvable passive factor. These are the hypotheses for the product construction in [YCL_21](../references.md#references::ref::YCL_21). Use its group data with $R=\operatorname{rad}(J)$ the solvable radical. They consist of the stated $B$, a normal $p$-subgroup $D$ of $B$ and an epimorphism

$$
            \alpha:R\times\prod_j G'_j\twoheadrightarrow B/D .
$$

Here $R$ retains the current faithful permutation domain. The active groups cover retained nonalternating simple sections $T_j$ of $J$ with central kernels. The construction supplies the stated index, total width, quadratic sum, common width and log position bound, element order bound and construction cost. It also gives

$$
   \log |G'_j|=O(\log|T_j|),\qquad
   \log|T_j|\le h_j^2\log Q'_j\le64\log|T_j| .
$$

In particular it supplies the active order bound. To recall the form of the epimorphism, the construction retains simple coordinates of the socle modulo $R$ and takes perfect lifts $F_j$ of their pure preimages. The normal $p$-group removed is the product of the commutators $[F_j,R]$ on the retained coordinates. In $B/D$ the images of these lifts commute with one another and with the radical image.

Pair each such image with the given classical matrix model over their common simple quotient. The resulting fiber product is $G'_j$, with the second projection giving its matrix representation. Multiplication of the first projections and the radical image gives $\alpha$. Its factors may have overlapping central images.

All simple sections $T_j$ are small by [closure](#6_positions/6_small::lem::closure), and so are their central covers. The stronger local order bound follows from

$$
       \log|T_j|
        \le\sqrt{B_*}\sqrt{\log|T_j|}
        \le\sqrt{B_*}\,h_j\sqrt{\log Q'_j}
        =O(\mathfrak r^{7/8}w'_j).
$$

To use these data on one input, traverse all $aB$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). Use the given subgroup generators for the dictionary traversal and compress tied generators as they accumulate. First apply $a$ to the input in the original space. On $B$ apply [descent](3_kernels.md#6_positions/3_kernels::prop::descent) to $B\to B/D$, with $N_1=D$ and $M=1$. For each subgroup request in $B/D$ take its full preimage under $\alpha$, with the action pulled back as in [projections](1_problem.md#6_positions/1_problem::lem::projections). This needs an action only on that preimage. The sum of prime dimensions for the branch is at most $m$, and the direct work is polynomial in the constructed data.

Project the replies and restore the labels of $B$ through the descent. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) for the original $J$ action. In particular, if $D$ acts nontrivially on the original cyclic subspace, this action has been handled before any quotient request. The same $B$, epimorphisms and choice of list are used for all branches. $\blacksquare$

---

<a id="6_positions/6_small::thm::passive"></a>`thm::passive` << [def::small](#6_positions/6_small::def::small), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/1_problem::def::named](1_problem.md#6_positions/1_problem::def::named), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Terminal algorithm for small sections).**
For a small-section input, the cyclic problem with all its outputs has a deterministic algorithm of bit cost

$$
                      2^{O(W+\mathfrak r^2)}N^{O(1)} .
$$

It uses no external canonical image requests.

**Proof.**

1. **Parameters along a path.**
   Declare all listed groups active and set $t=\lceil\mathfrak r^{1/8}\rceil$. Run the tree reduction of [weight](5_frames.md#6_positions/5_frames::prop::weight). At a residual call perform [change](#6_positions/6_small::lem::change) to start new trees, unless the path has already made eight changes. All the new listed positions are again active. The only passive factor at each change is solvable. We keep the original threshold $B_*$.

   Initially take $r_0=\mathfrak r$. At most eight applications of constant factor bounds give $W_a=O(W)$ and a choice $\mathfrak r\le r_0=O(\mathfrak r)$ in every tree. Within a tree deletions can only lower the current sums. Initially the powers of a single matrix in dimension $n_i$ lie in the algebra it generates, of dimension at most $n_i$ by Cayley–Hamilton. Faithfulness gives $b_i\le w_i$. The change lemma gives $b_i=O(w_i)$ at the later steps. The initial local order hypothesis and its preservation in that lemma give, for every tree,

   $$
      A=O(\mathfrak r^{7/8}W),\qquad
      e=O(\mathfrak r^{15/8}),\qquad v=O(\mathfrak r^{9/8}) .
   $$

   Thus $te=O(\mathfrak r^2)$ and $\sqrt{Av}=O(\mathfrak r\sqrt W)$. For $A>0$, $Av/M_0\le\sqrt{Av}$, also valid for $A=0$. Using $2\mathfrak r\sqrt W\le\mathfrak r^2+W$ yields

   $$
           M_0+te+v+Av/M_0=O(W+\mathfrak r^2).
   $$

2. **Terminals.**
   Initially $U_0\le\mathfrak r W$. On a path making eight changes, the quadratic sum at the new entry satisfies

   $$
          U_8\le(C_3/t)^8U_0
                \le C_3^8\mathfrak r W/t^8=O(W).
   $$

   The active order bound gives total log order $O(W)$ there. Enumerate the actual active image at this point. At an earlier tree terminal it has size at most $2^{M_0}$. In both cases move the entire input by one label per left coset of the active kernel. This kernel embeds in the solvable permutation factor. Use [solvable](../3_algebra/3_solvable.md#3_algebra/3_solvable::thm::solvable) on the ordinary subspace $xC$ under its projective action. The subspace itself is the cyclic object, so this returns all required labels. Apply [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) and recover the unit by [coordinates](1_problem.md#6_positions/1_problem::lem::coordinates). This includes the empty list case.

3. **Total work.**
   Use $c_i=2b_i$ and $c_0=0$ in the tree estimate. In a tree with starting prime dimension $m$ the sum of node dimensions is at most $m 2^{O(W+\mathfrak r^2)}$. At each node the one possible change uses at most $2^{O(W)}$ cosets since $\log^3(r_0+2)/t=O(1)$. For each coset the outgoing dimensions sum to at most the node dimension. Iterating the linear estimate through at most eight changes bounds even the sum of all node dimensions by $m 2^{O(W+\mathfrak r^2)}$ in the original parameters. This counts the positive-dimensional nodes as well.

   Within each tree rebuild the groups on the retained individual domains, compress generators, and evaluate the new matrices on those generators. Rebuild the algebra and the field in current basis coordinates. A positive prime dimension bounds both the absolute field degree and the matrix dimension. Each tree's input sizes are therefore bounded by a fixed polynomial in its initial data, independent of complementary depth. A group change reconstructs the solvable domain, lists and action in size $2^{O(\mathfrak r^2)}$ times a fixed polynomial in the current data.

   There are only eight transitions between trees on any path. Combining the dimension sum with the fixed number of polynomial size substitutions as in [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) leaves an absolute polynomial exponent. The local work, terminal enumerations and solvable calls fit the stated total. Correctness follows by induction on the remaining changes and, within a tree, the remaining active mass. $\blacksquare$
