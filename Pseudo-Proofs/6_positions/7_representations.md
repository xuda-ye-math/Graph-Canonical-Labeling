---
namespace: 6_positions/7_representations
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - 1_problem.md
  - 2_layers.md
  - 3_kernels.md
  - 4_rows.md
  - 5_frames.md
  - 6_small.md
---

# Two representations at an active position

A change of list may now occur an unbounded number of times. We retain the original field on each selected summand to control the sum of the widths. For the decrease at a change of group we measure movement on a second representation of the same labels.

<a id="6_positions/7_representations::def::pair"></a>`def::pair` << [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/5_frames::def::frame](5_frames.md#6_positions/5_frames::def::frame), [6_positions/5_frames::def::gap](5_frames.md#6_positions/5_frames::def::gap), [6_positions/6_small::def::small](6_small.md#6_positions/6_small::def::small)

**Definition (Inherited width and quadratic weight).**
Fix the same integer $\mathfrak r$ and threshold $B_*$ throughout. Call a nonabelian simple group large if its log order exceeds $B_*$. Take the label model with active and passive factors as in [frame](5_frames.md#6_positions/5_frames::def::frame). Keep the passive group $P_0$ on its individual domains, namely the solvable domain and small listed groups. Use their actual joint image as $P_0$. By [closure](6_small.md#6_positions/6_small::lem::closure) this is small. Its listed factors satisfy the individual width and order bounds of [small](6_small.md#6_positions/6_small::def::small).

Each active position carries two representations with kernels in the center, both in characteristic $p$,

$$
           \psi_i:G_i\to\mathrm{GL}_{a_i}(q_i),\qquad
           \eta_i:G_i\to\mathrm{GL}_{n_i}(Q_i).
$$

Use $\eta_i$ for the frame calculation and the gap, and set

$$
 \begin{aligned}
       w_i&=a_i\lceil\log q_i\rceil\le\mathfrak r,&
       W_a&=\sum_i w_i,\\
       U&=\sum_i n_i^2\log Q_i,&
       z&=\sum_i\log|\ker\psi_i|.
 \end{aligned}
$$

Here and in the changes of group the sums are over the active positions. The two representations start equal and faithful in an ordinary named matrix input. The structural estimates below apply for all sufficiently large $\mathfrak r$, with an absolute threshold, as in [YCL_22](../references.md#references::ref::YCL_22).

---

<a id="6_positions/7_representations::lem::pieces"></a>`lem::pieces` << [def::pair](#6_positions/7_representations::def::pair), [6_positions/6_small::def::small](6_small.md#6_positions/6_small::def::small)

**Lemma (What one actual projection contributes).**
Let $J$ be the current label subgroup and put $X_i=\operatorname{pr}_i J$. Semisimplify the first matrix image $\psi_i(X_i)$ on its original field, calling the module $M_i$ and the faithful group on that module $\bar G_i$. In $\bar G_i$ there is a normal central product $E_i$ of quasisimple groups with large simple quotients, with $\bar G_i/E_i$ small. Write

$$
       M_{f,i}=M_i^{E_i},\qquad M_{m,i}=[M_i,E_i],\qquad
       d_i=\dim M_{f,i}.
$$

Then $M_i=M_{f,i}\oplus M_{m,i}$, and each simple $E_i$-summand of $M_{m,i}$ detects exactly one component. The image $L_i$ on $M_{f,i}$ is small. If $G_{0,i}$ consists of the elements acting on $M_{m,i}$ by elements of $E_i$, then $G_{0,i}\trianglelefteq\bar G_i$ and

$$
 \begin{aligned}
      \log |L_i|&=O(\mathfrak r^{7/8}d_i\lceil\log q_i\rceil),\\
      \log[\bar G_i:G_{0,i}]+\log|Z(E_i)|
                    &=O(w_i/\sqrt{\mathfrak r}).
 \end{aligned}
$$

For each large simple quotient $T$ there is an explicit central cover by a classical matrix model in characteristic $p$, with scalar kernel. Its dimension $h$ and field order $Q$ satisfy, for $\mu(T)$ the least index of a proper subgroup,

$$
    \log|T|\le h^2\log Q\le64\log|T|,\quad
    h\log Q=O(\log\mu(T)),\qquad h=\Omega(\mathfrak r^{3/4}).
$$

**Proof.**

Pass to the direct sum of the factors of a composition series over $\mathbb F_{q_i}$. The kernel in the matrix image on these factors is a normal $p$-group by block triangularity. Conversely, every normal $p$-subgroup acts trivially on each factor by the nonzero fixed-space argument. Thus the group used here is exactly the semisimplification in the large-component and inherited-summand results of [YCL_22](../references.md#references::ref::YCL_22). It acts faithfully and completely reducibly in dimension $a_i$ with $a_i\lceil\log q_i\rceil\le\mathfrak r$.

Those results give $E_i$, the splitting, the center and index estimates and the stated classical models. The image on $M_{f,i}$ factors through $\bar G_i/E_i$. It is completely reducible, so the small-image order estimate there applies, including the zero-dimensional case.

The disjointness assertion uses the field in an essential way. On the moving space $E_i$ acts faithfully since it is trivial on $M_{f,i}$. For a nontrivial absolute tensor factor of dimension $h'$ belonging to a component over $T$, the component dimension bound of [YCL_22](../references.md#references::ref::YCL_22) gives

$$
       \mathfrak r^{7/4}<\log|T|
          \le h'(\dim M_{m,i})\log q_i\le h'\mathfrak r .
$$

Two nontrivial factors on one absolute constituent would give dimension greater than $\mathfrak r^{3/2}>a_i$. The Frobenius conjugates of an original-field simple constituent detect the same components. Hence on the original field that constituent still detects just one component. These estimates are used only on the current projection $X_i$, allowing any relations among the original group coordinates. $\blacksquare$

---

<a id="6_positions/7_representations::lem::quotient"></a>`lem::quotient` << [def::pair](#6_positions/7_representations::def::pair), [6_positions/3_kernels::def::central](3_kernels.md#6_positions/3_kernels::def::central), [6_positions/6_small::def::small](6_small.md#6_positions/6_small::def::small)

**Lemma (The common quotient and its original kernel).**
For the actual group $J$ in [pieces](#6_positions/7_representations::lem::pieces) one can find $H_0\trianglelefteq J$ and a surjection

$$
                  \pi:H_0\twoheadrightarrow P'_0\times\prod_j T_j ,
$$

where $P'_0\le P_0\times\prod_i L_i$ is the actual passive image including the new fixed summands. Omit the zero-dimensional summands. The $T_j$ are large simple groups, counted once per diagonal. With $N_1=\ker\pi$, there is a normal $p$-subgroup $D$ of $H_0$ contained in $N_1$ such that

$$
 \begin{aligned}
       \log[J:H_0]&=O(W_a/\sqrt{\mathfrak r}),\\
       N_1/D&\le Z(H_0/D),&
       \log|N_1/D|&\le z+O(W_a/\sqrt{\mathfrak r}).
 \end{aligned}
$$

**Proof.**

Impose simultaneously the inverse images of the normal subgroups $G_{0,i}$ of [pieces](#6_positions/7_representations::lem::pieces). This gives $H_0$ and the stated index after summing. Each local quotient has log order $O(w_i/\sqrt{\mathfrak r})=O(\sqrt{\mathfrak r})$. By [closure](6_small.md#6_positions/6_small::lem::closure) the whole $J/H_0$ is small as a subgroup of their product, regardless of the total order of that product.

The projection of $H_0$ into $\bar G_i$ contains $E_i$. Indeed its quotient in $\bar G_i$ is an image of $J/H_0$. A nontrivial image of one of the quasisimple components of $E_i$ would still admit its large simple quotient. Thus on $M_{m,i}$ the image of $H_0$ equals that of $E_i$. Faithfulness of $E_i$ there supplies a map to $E_i$ and then to $E_i/Z(E_i)$.

The joint image in all the simple coordinates is subdirect. It is a product of diagonal copies by the diagonal decomposition of [YCL_4](../references.md#references::ref::YCL_4). Count each diagonal once and denote the resulting product by $\prod_jT_j$. The actual image of $H_0$ on the old passive coordinates and on the spaces $M_{f,i}$ is $P'_0$, small by closure. The kernel of this passive projection still maps onto the entire simple product. Indeed its image there is a normal subproduct. Any missing factor would be a large simple quotient of $P'_0$. This proves joint surjectivity onto the displayed target, retaining the relations internal to $P'_0$.

For each $i$, let $D_i$ be a Sylow $p$-subgroup of the kernel of $X_i\to\bar G_i$. Modulo $X_i\cap\ker\psi_i$ that kernel is a $p$-group by semisimplification. The subgroup $X_i\cap\ker\psi_i$ is central, so together with $D_i$ it fills the kernel and normalizes $D_i$. Hence $D_i$ is unique and normal in $X_i$. We get a central extension

$$
                 X_i/D_i\twoheadrightarrow\bar G_i
$$

with kernel of order at most $|\ker\psi_i|$. In $H_0$ take $D$ to be the joint kernel on $P_0$ and every $X_i/D_i$. It embeds in $\prod_iD_i$ and is contained in $N_1$. Each image of $N_1$ in $\bar G_i$ fixes $M_{f,i}$ pointwise and acts on $M_{m,i}$ by a member of $Z(E_i)$. By the faithful splitting it belongs to $Z(E_i)$. Therefore

$$
 \log |N_1/D|
        \le \sum_i\bigl(\log|\ker\psi_i|+\log|Z(E_i)|\bigr)
        \le z+O(W_a/\sqrt{\mathfrak r}).
$$

It remains to check centrality on the labels before passing to the matrix images. In $X_i/D_i$ let $F_i$ be the terminal derived subgroup of the full preimage of $E_i$. This group is perfect and surjects onto $E_i$ since $E_i$ is perfect. Together with the central kernel it fills that preimage. If an element centralizes $E_i$ after projection, its commutator on $F_i$ gives a homomorphism from $F_i$ to the central kernel. Such a homomorphism is trivial. In particular all elements above $Z(E_i)$ centralize $F_i$.

Each projected label from $H_0$ acts on $E_i$ by an inner automorphism, since it acts by a member of $E_i$ on the moving summand and $E_i$ is trivial on the other one. Multiply the label in $X_i/D_i$ by a correcting element of $F_i$ to centralize $E_i$ after projection.

The corrected label centralizes $F_i$ by the preceding argument, hence the entire preimage of $E_i$. The correction itself commutes with the preimage of $Z(E_i)$. The uncorrected label thus commutes with the image of $N_1$ in $X_i/D_i$. As $N_1$ is trivial on the old passive domain, we have $[H_0,N_1]\le D$. This proves centrality in the required group. $\blacksquare$


---

<a id="6_positions/7_representations::lem::models"></a>`lem::models` << [def::pair](#6_positions/7_representations::def::pair), [6_positions/5_frames::def::gap](5_frames.md#6_positions/5_frames::def::gap), [6_positions/6_small::def::small](6_small.md#6_positions/6_small::def::small), [6_positions/4_rows::def::batch](4_rows.md#6_positions/4_rows::def::batch)

**Lemma (Disjoint widths and simultaneous movement).**
For $J$ with the movement gap, take the quotient of [quotient](#6_positions/7_representations::lem::quotient). Each diagonal factor $T_j$ has a listed cover $G'_j$ with two representations $\psi'_j,\eta'_j$ as in [pair](#6_positions/7_representations::def::pair). With primed width and matrix parameters, the inherited widths satisfy

$$
          \sum_i d_i\lceil\log q_i\rceil+\sum_j w'_j\le W_a,
          \qquad w'_j\le\mathfrak r .
$$

For absolute constants one has

$$
 \begin{aligned}
       n'_j\lceil\log Q'_j\rceil&\le C w'_j,&
       \sum_j\log|\ker\psi'_j|&\le C W_a/\sqrt{\mathfrak r},\\
       \log|G'_j|&\le C(n'_j)^2\log Q'_j,&
       b'_j=\log\max_{g\in G'_j}|g|&\le C w'_j,\\
       U'=\sum_j(n'_j)^2\log Q'_j&\le C_4 U/t .
 \end{aligned}
$$

**Proof.**

Choose one occurrence of each diagonal $T_j$ and a simple $\mathbb F_{q_i}E_i$-summand detecting its component in $M_{m,i}$. Use one fixed direct sum decomposition at each position. These choices are disjoint by [pieces](#6_positions/7_representations::lem::pieces). Their dimensions and original fields give $a'_j,q'_j$. All new passive summands have already been set aside. This proves the first inequality including the ceilings in the widths, with no multiplicative loss.

Let $J_j$ be the image of the chosen component on its summand. It still surjects with central kernel onto $T_j$. Use the classical model $\widetilde T_j$ of dimension $n'_j$ over the field of order $Q'_j$ from [pieces](#6_positions/7_representations::lem::pieces). With the diagonal identifications define

$$
                  G'_j=J_j\times_{T_j}\widetilde T_j .
$$

The two matrix projections have central kernels. The action of $J_j$ on vectors bounds $\mu(T_j)$ by $(q'_j)^{a'_j}$. Indeed stabilize vectors one after another until the image in $T_j$ first becomes proper. This occurs by faithfulness. The preceding stabilizer still surjects, and the step has index at most the number of vectors. Thus $\log\mu(T_j)\le w'_j$ and the model bound gives $n'_j\lceil\log Q'_j\rceil\le C w'_j$.

The first kernel uses only scalars of the natural model and $n'_j=\Omega(\mathfrak r^{3/4})$. Therefore

$$
            \log|\ker\psi'_j|\le\log Q'_j
                        =O(w'_j/\mathfrak r^{3/4}).
$$

Sum using the width inequality. The order of an element of $G'_j$ divides the product of the orders of the two matrices. Their powers lie in algebras of dimensions at most their respective matrix dimensions over their fields. The log element order bound follows. The center of $J_j$ lies in the endomorphism field of the simple summand, since all other components act trivially on it. Its log order is at most $w'_j$. Thus

$$
          \log |G'_j|
            \le\log |T_j|+w'_j+\log Q'_j
            =O((n'_j)^2\log Q'_j),
$$

using $w'_j\le\mathfrak r<B_*<\log|T_j|$.

For the quadratic sum, work in the kernel of $H_0\to P'_0$, which still surjects onto $\prod_jT_j$. Use the perfect block families in the large simple groups supplied by [YCL_17](../references.md#references::ref::YCL_17) and the joint movement estimate of [YCL_18](../references.md#references::ref::YCL_18). For this surjection the estimate gives nontrivial perfect subgroups $Y_j$ with nontrivial image supported on the $j$-th simple factor. The same $Y_j$ work on every module of the kernel. The kernel may have arbitrary composition factors.

Each $Y_j$ is in $J$ and acts trivially on the old passive factors, so the gap gives $g_I(Y_j)>4t$. Apply the movement estimate on the old $\eta_i$-modules with these same groups. It gives

$$
 \begin{aligned}
   4t\sum_j\log|T_j|
      &\le \sum_i\sum_j(\log|T_j|)
          \operatorname{mov}_{\mathbb F_{Q_i}^{n_i}}
                    \bigl(\eta_i((Y_j)_i)\bigr)\\
      &\le C'\sum_i n_i^2\log Q_i=C'U.
 \end{aligned}
$$

The classical model bounds $(n'_j)^2\log Q'_j\le64\log|T_j|$ prove the contraction. The constant depends only on the joint movement estimate and the model bound. In particular it does not compound previous comparisons between the two representations. For an empty simple product $U'=0$. $\blacksquare$

---

<a id="6_positions/7_representations::prop::change"></a>`prop::change` << [def::pair](#6_positions/7_representations::def::pair), [6_positions/5_frames::def::gap](5_frames.md#6_positions/5_frames::def::gap), [6_positions/6_small::def::small](6_small.md#6_positions/6_small::def::small), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge), [1_model/2_machine::def::request](../1_model/2_machine.md#1_model/2_machine::def::request)

**Proposition (A change of both representations).**
Consider the cyclic problem in prime dimension $m$ on the group $J$ with the movement gap. Use the construction of [quotient](#6_positions/7_representations::lem::quotient) and [models](#6_positions/7_representations::lem::models). There is a single-input reduction to cyclic problems on subgroups of

$$
                     P'_0\times\prod_j G'_j
$$

with prime dimensions satisfying

$$
          \sum_\nu m_\nu
             \le [J:H_0]\,|N_1/D|^2m
             \le 2^{2z+O(W_a/\sqrt{\mathfrak r})}m .
$$

The work apart from these calls is at most $2^{O(\mathfrak r^2+z+W_a/\sqrt{\mathfrak r})}N^{O(1)}$ bit operations. The output recovers all original labels and a unit witness.

**Proof.**

The group data are the two-representation construction of [YCL_22](../references.md#references::ref::YCL_22). Its construction cost before coset enumeration is $2^{O(\mathfrak r^2)}N^{O(1)}$. We specify how the actual subgroups enter this bound. Use the individual lists to compute $X_i$ and the semisimple matrices by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras). Compute the components in each image and impose membership in $G_{0,i}$ by its quotient map. Take the joint kernel of these maps on the actual $J$. Compute the Sylow subgroups and the quotient kernels by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) and [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

List pair images of the simple projections to identify a diagonal by the graph of an isomorphism. Construct the models and fiber products individually. These calculations require only single and paired group lists, each of size at most $2^{O(\mathfrak r^2)}$ or polynomial in the given lists.

The passive group keeps its original joint domains and the new fixed matrix images $L_i$. The maps are given on generators on disjoint unions of these domains and individual regular domains. The full product need never be enumerated. This includes an empty active output list, when only the passive image remains.

Traverse all left cosets $aH_0$ in $J$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). Use the given subgroup generators for the dictionary traversal and compress tied generators as they accumulate. First move the original input by $a$. On $H_0$ use [descent](3_kernels.md#6_positions/3_kernels::prop::descent) with the original kernel $N_1$ and $M=|N_1/D|$. For each actual image subgroup $Y\le P'_0\times\prod_jT_j$ obtained by that reduction, use its full inverse image under

$$
      \alpha:P'_0\times\prod_j G'_j
                 \twoheadrightarrow P'_0\times\prod_j T_j .
$$

Even when the large simple product separates from the passive factor in the target of $\pi$, a subgroup $Y$ can impose new relations between them. Pull the action back only to $\alpha^{-1}(Y)$. The surjections and decompositions are fixed before moving the input. Later subgroup descriptions and affine origins in the descent depend only on fixed data and the canonical prefixes in the branch.

By [projections](1_problem.md#6_positions/1_problem::lem::projections) project the answers along $\alpha$ and then restore the labels of the descent, including any scalar adjustments there. Each branch gives a canonical answer in the same $H_0$ action. Thus [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) applies on $J$. Recover the correcting unit on the original algebra by [coordinates](1_problem.md#6_positions/1_problem::lem::coordinates).

The sum per coset is at most $M^2m$ by descent. Substituting the index and center estimates gives the stated sum over all cosets. The additional work per coset is polynomial in the constructed data and $M$, yielding the indicated bit bound. $\blacksquare$
