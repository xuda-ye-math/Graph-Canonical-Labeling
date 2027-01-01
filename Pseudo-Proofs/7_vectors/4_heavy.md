---
namespace: 7_vectors/4_heavy
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../4_tables/7_local.md
  - ../6_positions/1_problem.md
  - ../6_positions/8_iteration.md
  - 1_batches.md
  - 2_records.md
  - 3_light.md
---

# One layer for heavy positions

To canonicalize a line we can use a stronger conclusion from the batch tests than for a general coefficient algebra. Only one layer will use this extra information. Its complementary calls will allow an arbitrary commuting algebra.

<a id="7_vectors/4_heavy::def::weighted"></a>`def::weighted` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Weighted positions for a line).**
Use the mixed action with $C=F1_V$ and $p=\operatorname{char} F$. Each local group $G_i$ is listed as a subgroup of $\operatorname{GL}_{n_i}(E_i)$ on a space $V_i=E_i^{n_i}$ of row vectors, $n_i\ge1$. Positions of the same type have identical fields, bases and groups. Use the regular domains as well as the local matrix data. For weights and movement only, give each letter a trivial local group on a one-dimensional binary space. Its ambient name action is still the specified alternating group. Put

$$
 \begin{aligned}
       w_i&=n_i\lceil\log |E_i|\rceil,\qquad W=\sum_i w_i,\\
       u&\ge\max(5,k),\qquad \lambda=\lceil\log(u+2)\rceil,\\
       \mathfrak r&\ge\max\bigl(\{3,\lambda\}\cup\{w_i\}_i\bigr),\\
       \mathcal H&=\{i:w_i\ge\lambda\},\qquad
       \mathcal L=\{i:w_i<\lambda\}.
 \end{aligned}
$$

The parameters $u,\mathfrak r$ are integers. Require $\operatorname{char} E_i=p$ at the heavy positions $\mathcal H$. At the light positions $\mathcal L$ any characteristic is allowed. The task is to choose a canonical image of $Fx$ and its full transporter in the actual group $H$. The size $N$ includes the displayed parameters, lists and fields. This is the position model of [YCL_17](../references.md#references::ref::YCL_17) and the scalar case of [YCL_24](../references.md#references::ref::YCL_24) with a single input vector.

---

<a id="7_vectors/4_heavy::lem::heavy_names"></a>`lem::heavy_names` << [def::weighted](#7_vectors/4_heavy::def::weighted), [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [7_vectors/3_light::def::width](3_light.md#7_vectors/3_light::def::width)

**Lemma (Fixing names and bounding light orders).**
For any retained light positions satisfying [mixed](1_batches.md#7_vectors/1_batches::def::mixed), including the complements with short letter sets frozen, [light](3_light.md#7_vectors/3_light::thm::light) applies with $\omega=O(W)$ even for a general commuting algebra. For the weighted line problem we can pass to the subgroup fixing all heavy names by at most $2^W$ left coset branches. After this step every heavy position may be assigned a separate type, keeping its local group.

**Proof.**

A matrix at $i$ has $n_i^2$ entries, so

$$
                  \ell_i\le n_i^2\log|E_i|\le w_i^2.
$$

This holds also for letters. Since the weights are positive integers, on light positions the widths of [width](3_light.md#7_vectors/3_light::def::width) satisfy $a_i\le w_i^2\le\lambda^2$. Moreover $h(a_i)\le 1+2\log w_i=O(w_i)$. Apply the special case of the mixed bound with $v$ equal to the original $u$ after any deletion of positions, with retained letter sets as in [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions).

For $k>0$ the orbit of an ordered list of all heavy names has size at most

$$
                     k^{|\mathcal H|}\le 2^{|\mathcal H|\lambda}
                                          \le 2^W .
$$

Traverse that orbit to compute the pointwise name stabilizer and invert right coset representatives. Apply [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches), moving the entire input first in each branch. The subgroup is contained in the smaller ambient product obtained by removing heavy name permutations and retaining all heavy local groups. Its projective action is obtained by restriction and still has the required commutations. If there are no heavy positions the first assertion suffices. $\blacksquare$

---

<a id="7_vectors/4_heavy::def::frames"></a>`def::frames` << [def::weighted](#7_vectors/4_heavy::def::weighted), [7_vectors/1_batches::def::cut](1_batches.md#7_vectors/1_batches::def::cut), [7_vectors/1_batches::def::tests](1_batches.md#7_vectors/1_batches::def::tests)

**Definition (Batches and frames for fixed heavy names).**
Suppose $\mathcal H$ is nonempty and the heavy names have separate types. Put

$$
                     t=12\mathfrak r\lambda^2 .
$$

Use all batches $B=\mathcal H\cup I$ for $I\subseteq\mathcal L$, $|I|\le t$, including $I=\varnothing$. They are an invariant family.

Take as test names all ordered frames of at most $4\mathfrak r$ marks on heavy positions. A mark records the position, whether it is a vector or a linear form, and its value. Allow zero values, repetitions and the empty frame. A local matrix $g_i$ acts by $v\mapsto vg_i$ on vectors and by $\eta\mapsto(v\mapsto\eta(vg_i^{-1}))$ on linear forms. The subgroup $L_q\le P(U)$ fixes every mark of $q$ and fixes each position of $B\cap\mathcal L$ **trivially**, including its local arrow.

These are the marked tests of [YCL_24](../references.md#references::ref::YCL_24). Preserving an ordered frame alone need not give $L_q$. Conjugation moves the marks and transports the condition on the light part, since heavy names are fixed and light types preserved. Thus these tests satisfy [tests](1_batches.md#7_vectors/1_batches::def::tests).

---

<a id="7_vectors/4_heavy::lem::heavy_span"></a>`lem::heavy_span` << [def::weighted](#7_vectors/4_heavy::def::weighted), [def::frames](#7_vectors/4_heavy::def::frames), [7_vectors/2_records::def::batch_tasks](2_records.md#7_vectors/2_records::def::batch_tasks), [6_positions/1_problem::def::labels](../6_positions/1_problem.md#6_positions/1_problem::def::labels), [6_positions/1_problem::def::named](../6_positions/1_problem.md#6_positions/1_problem::def::named)

**Lemma (The actual light projection inside the batch).**
With fixed heavy names, the first task for $R=Q_B$ and for $R=M_B$ costs $2^{O(W+u+\mathfrak r^2)}N^{O(1)}$ per invocation. It does not use a complementary call.

**Proof.**

Here $[U]_C$ is just $U$. Compute the projection of $R$ on **$B\cap\mathcal L$**, including both the permutation and every local arrow there. Denote its image by $R_L$ and kernel by $R_H$. Counting possible local values and permutations gives

$$
 \begin{aligned}
   \log|R_L|
      &\le \sum_{i\in B\cap\mathcal L}\ell_i+t\log\max(2,k)\\
      &\le t(\lambda^2+\lambda)
       =O(\mathfrak r\lambda^4)=O(\mathfrak r^2+u).
 \end{aligned}
$$

The last inequality follows from $2\mathfrak r\lambda^4\le\mathfrak r^2+\lambda^8$ and $\lambda^8=O(u)$. No estimate of this kind is used for the light positions outside $B$.

List the actual image $R_L$ with lifts in $R$. These lifts yield a transversal for the left cosets of $R_H$. In each branch use the full lift on $U$, including its heavy part.

The group $R_H$ embeds faithfully into $\prod_{i\in\mathcal H}G_i$, since fixing the remaining coordinates there would make an element of the kernel trivial everywhere in $B$. Thus its given projective action descends to the image on these named positions. This is an arbitrary subgroup of the product with its joint generator data. The heavy fields have the required characteristic. The total weight is at most $W$ and the width parameter $\mathfrak r$ still dominates every weight and the required logarithm of the number of positions.

Apply the named-position subspace result [heavy](../6_positions/8_iteration.md#6_positions/8_iteration::cor::heavy) to this image, transferring all labels back along the faithful identification. Combine **all** light-image branches by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). The bound on $|R_L|$ gives the stated cost. For $Q_B$, the returned stabilizer is pulled back to $H_B^\circ$ in [alignment](2_records.md#7_vectors/2_records::lem::alignment), retaining the complementary kernel. The run with $M_B$ on the selected space supplies the larger group for the tests. $\blacksquare$

---

<a id="7_vectors/4_heavy::lem::frame_cost"></a>`lem::frame_cost` << [def::weighted](#7_vectors/4_heavy::def::weighted), [def::frames](#7_vectors/4_heavy::def::frames), [7_vectors/2_records::def::batch_tasks](2_records.md#7_vectors/2_records::def::batch_tasks)

**Lemma (One layer of complementary calls).**
For the frame tests the number of names is $2^{O(\mathfrak r^2)}$ and every test index satisfies $[P:L_q]\le2^{O(\mathfrak r^2+u)}$. The whole outer table method after heavy names are fixed costs $2^{O(W+u+\mathfrak r^2)}N^{O(1)}$ with no external requests.

**Proof.**

Each mark has at most $2k2^{\mathfrak r}$ choices because $|E_i|^{n_i}\le 2^{w_i}$. Padding to $4\mathfrak r$ places gives the asserted frame count, using $\log k\le\lambda\le\mathfrak r$. Fixing a frame costs at most this count in index. The further index for the light part is bounded by the order of its image under $M_B$, estimated in [heavy_span](#7_vectors/4_heavy::lem::heavy_span).

Compute $L_q$ by successive stabilizers of the indicated vectors or forms and the identity points of light regular fibers or letters. The position vector and dual domains required here have at most $2k2^{\mathfrak r}$ points in total. In $J_q$ impose the same point conditions via the first projection. This constructs the subgroup of [test_row](2_records.md#7_vectors/2_records::lem::test_row) in the joint group.

There are at most $2^k$ batches and $48^k$ sign branches per batch by [cut_actions](1_batches.md#7_vectors/1_batches::lem::cut_actions). Use [outer_table](2_records.md#7_vectors/2_records::prop::outer_table) with [heavy_span](#7_vectors/4_heavy::lem::heavy_span). The call count and index bounds allow $2^{O(u+\mathfrak r^2)}$ complementary calls. Only light positions remain.

The induced coefficient algebra $D_q$ need not be scalar. By [heavy_names](#7_vectors/4_heavy::lem::heavy_names) and [light](3_light.md#7_vectors/3_light::thm::light) each call costs $2^{O(W+u)}N^{O(1)}$, since its compressed data are matrices on a subspace and generators on remaining original domains. All frame lists and vector domains used to impose stabilizers stay in the parent.

There are at most $2^k48^k$ inner tables and one outer table. The applications of [local](../4_tables/7_local.md#4_tables/7_local::thm::local) have at most $k$ positions, maximum local order at most $2^{\mathfrak r^2}$ and explicit lengths at most $2^{O(u+\mathfrak r^2)}N^{O(1)}$. The number of heavy layers on a path is one, so multiplying the displayed bounds yields the claim. $\blacksquare$

---

<a id="7_vectors/4_heavy::def::movement"></a>`def::movement` << [def::weighted](#7_vectors/4_heavy::def::weighted), [def::frames](#7_vectors/4_heavy::def::frames), [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed)

**Definition (Eligible perfect subgroups).**
For a subgroup $Z$ with fixed heavy names put

$$
 \begin{aligned}
    [V_i,Z]&=\sum_{z\in Z} V_i(z_i-1),\qquad
    V_i^Z=\{v\in V_i:vz_i=v\ \text{for every }z\in Z\},\\
    g_H(Z)&=\sum_{i\in\mathcal H}
              \bigl(\dim_{E_i}[V_i,Z]+\operatorname{codim}_{V_i}V_i^Z\bigr),\\
    a_L(Z)&=|\mathcal L\cap\operatorname{supp}(Z)|.
 \end{aligned}
$$

Call $Z$ eligible when it is perfect, $g_H(Z)\le4\mathfrak r$ and $a_L(Z)\le t$. The light support includes nonidentity local arrows at fixed names. These are the two movement conditions of [YCL_18](../references.md#references::ref::YCL_18).

---

<a id="7_vectors/4_heavy::lem::frame_separation"></a>`lem::frame_separation` << [def::weighted](#7_vectors/4_heavy::def::weighted), [def::frames](#7_vectors/4_heavy::def::frames), [def::movement](#7_vectors/4_heavy::def::movement), [7_vectors/1_batches::def::batch_row](1_batches.md#7_vectors/1_batches::def::batch_row)

**Lemma (An eligible subgroup preserves the line).**
Let $x'$ be the vector reached by an outer table witness for the frame tests and $S$ the target table stabilizer. Every eligible $Z\le S$ fixes $Fx'$.

**Proof.**

Use the batch containing all heavy positions and exactly the light support of $Z$. Its elements act trivially outside the batch. Perfectness makes every restricted sign on the letter pieces trivial. Thus $Z\le M_B$ and [support](2_records.md#7_vectors/2_records::lem::support) gives

$$
                     Z\le P,\qquad s(Z)\subseteq D_*^\times
$$

on the span of $x'$ for this batch. At this layer $C=F1_V$ and $A=F1_U$. In particular $s$ is projective.

At each heavy position mark a basis of $[V_i,Z]$ and a basis of the annihilator $(V_i^Z)^\perp\le V_i^*$. The total length is $g_H(Z)$, so this gives one of the frames $q$. For $z\in Z$ and $b\in L_q$, fixation of the first basis gives $(z_i-1)(b_i-1)=0$. Fixation of the linear forms implies $V_i(b_i-1)\subseteq V_i^Z$, hence $(b_i-1)(z_i-1)=0$. Therefore $z_i$ and $b_i$ commute. On the light part the test imposes trivial action. It follows that $Z$ and $L_q$ commute elementwise.

For fixed $b\in L_q$ the commutator relation has the form

$$
               s(b)^{-1}s(z)s(b)=\chi_b(z)s(z),
               \qquad \chi_b(z)\in F^\times .
$$

Applying it to a product of two lifts cancels the scalar in their multiplication law. Thus $\chi_b$ is a homomorphism on $Z$, trivial by perfectness. The set $s(Z)$ commutes elementwise with $D_q$ because the latter is spanned by the $s(b)$ over $F$. It also lies inside $D_q$ by the displayed inclusion in $D_*^\times$. Its projective image is therefore both abelian and perfect, hence trivial. This yields $s(Z)\subseteq A^\times$. Apply [support](2_records.md#7_vectors/2_records::lem::support) once more to obtain the assertion. $\blacksquare$

---

<a id="7_vectors/4_heavy::thm::lines"></a>`thm::lines` << [7_vectors/1_batches::def::mixed](1_batches.md#7_vectors/1_batches::def::mixed), [def::weighted](#7_vectors/4_heavy::def::weighted), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Lines under a mixed action).**
The weighted line problem can be solved deterministically, including all transporters in the actual group, in

$$
                         2^{O(W+u+\mathfrak r^2)}N^{O(1)}
$$

bit operations without external requests.

**Proof.**

Return the zero subspace directly when appropriate. With no heavy position use [heavy_names](#7_vectors/4_heavy::lem::heavy_names) and [light](3_light.md#7_vectors/3_light::thm::light). Otherwise first split into left cosets fixing the heavy names by [heavy_names](#7_vectors/4_heavy::lem::heavy_names), and in each branch obtain the outer table target using [frame_cost](#7_vectors/4_heavy::lem::frame_cost). Use the group $S$ of [frame_separation](#7_vectors/4_heavy::lem::frame_separation) on the original letters and regular domains with the heavy names fixed.

Apply the moving-position join and residual index results of [YCL_18](../references.md#references::ref::YCL_18). Their inputs are the listed local linear groups with the weights in [weighted](#7_vectors/4_heavy::def::weighted), a type-preserving group fixing the heavy names, $u\ge\max(5,k)$, and $\mathfrak r$ at least every weight, $\lambda$ and three. Ordinary letters have the trivial binary model. The results construct the normal subgroup $K$ generated by all eligible subgroups of $S$ and an actual solvable $R\le S$ with

$$
                     [S:KR]\le2^{O(W)}
$$

in $2^{O(\mathfrak r^2+u)}N^{O(1)}$ bit operations.

The join construction imposes the two conditions together. For a possible light support $I$ of size at most $t$, require trivial fixation of every light position outside $I$. For a frame with heavy vector spans $U_i$ and dual spans $F_i$, require $V_i(g_i-1)\subseteq U_i$ and $F_i^\perp(g_i-1)=0$ at each heavy position. These last conditions are fixation of $U_i^\perp$ in the dual and of $F_i^\perp$ in the natural space.

In the joint subgroup take the terminal derived subgroup. Its heavy movement is at most the sum of the dimensions of $U_i$ and $F_i$, hence at most the frame length. Conversely every eligible subgroup lies in one of these terminal groups by its basis frame and perfectness. There are at most $2^k$ possible light supports and $2^{O(\mathfrak r^2)}$ frames. All data for this construction and the choice of $R$ can be fixed from $S$ and the ambient groups.

By [frame_separation](#7_vectors/4_heavy::lem::frame_separation) the whole join fixes the current line. Use [recover](2_records.md#7_vectors/2_records::lem::recover) with $K$ retained, then combine the heavy-name branches by [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches). All factors, including $2^W$ for the initial choices, enter only once above the light computations. This proves the time and transporter claims. $\blacksquare$
