---
namespace: 6_positions/4_rows
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/2_bimodules.md
  - 1_problem.md
  - 2_layers.md
  - 3_kernels.md
---

# A batch and its complementary problems

We use the label model<sup>[labels](1_problem.md#6_positions/1_problem::def::labels)</sup>. A batch will yield canonical data shared by all solutions of the cyclic problem. Two measures of a batch matter. Its group order pays for local enumeration. The maximum order of an element controls how many distinct field identifications require new cyclic problems.

<a id="6_positions/4_rows::def::batch"></a>`def::batch` << [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Definition (A batch of fixed positions).**
For a nonempty subset $B$ of the listed positions put

$$
 \begin{aligned}
    u_i&=1+\lceil\log|G_i|\rceil,&
    b_i&=\log\max_{g\in G_i}|g|,\\
    u(B)&=\sum_{i\in B}u_i,& b(B)&=\sum_{i\in B}b_i .
 \end{aligned}
$$

Take the two kernels on the actual labels

$$
 \begin{aligned}
 K_B&=\ker\left(H\to P\times\prod_{i\notin B}G_i\right),\\
 D_B&=\ker\left(H\to\prod_{i\in B}G_i\right),\\
 D_B^0&=\{d\in D_B:\rho(d)\rho(k)=\rho(k)\rho(d)
                                   \text{ for all }k\in K_B\}.
 \end{aligned}
$$

An auxiliary matrix representation of a listed group may forget labels. These two projections retain the entire corresponding group coordinates. A row set for $B$ is a given finite set of names on which $H$ acts through the projection onto $B$. Write $R_0$ for its size. For $x\in V$ put

$$
             U_x=\operatorname{span}_F\{x\rho(d):d\in D_B^0\}.
$$

---

<a id="6_positions/4_rows::lem::orders"></a>`lem::orders` << [def::batch](#6_positions/4_rows::def::batch)

**Lemma (Literal commutation).**
The group $D_B^0$ is normal in $H$ and computable in polynomial time. It satisfies

$$
 |H/D_B^0|\le 2^{2u(B)},\qquad
 \max_{h\in H/D_B^0}|h|\le 2^{2b(B)} .
$$

**Proof.**

The two projection kernels are normal and commute elementwise on labels. Their lifts commute up to scalars. These scalar commutators are independent of all choices and multiplicative in each variable. Conjugation preserves their being one. We obtain the injection of [YCL_20](../references.md#references::ref::YCL_20)

$$
                     D_B/D_B^0\hookrightarrow
                         \operatorname{Hom}(K_B,F^\times).
$$

The character count in [commutators](3_kernels.md#6_positions/3_kernels::lem::commutators) gives at most $|K_B|$ possibilities. Each character's image is cyclic and a generator has a preimage in $K_B$, so its order is at most the maximum element order in $K_B$. Both $K_B$ and $H/D_B$ embed in the batch product. Its order is at most $2^{u(B)}$, and its element orders are at most $2^{b(B)}$. For the element bound in the extension first raise an element to the order of its image in $H/D_B$, then use the bound for elements of $D_B/D_B^0$.

To compute $D_B^0$, form the linear span of the lifts of $K_B$ by closing the identity under right multiplication by generator lifts. Projective scalar factors do not affect this closure. Conjugation by $D_B$ on the span is genuinely linear with kernel $D_B^0$. Apply [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). $\blacksquare$

---

<a id="6_positions/4_rows::lem::align"></a>`lem::align` << [def::batch](#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra)

**Lemma (The first entry of a batch).**
The $C^\times$-orbit of $U_x$ is equivariant in $xC$. Within $2^{O(u(B))}N^{O(1)}$ bit operations one can choose a fixed subspace $U$ representing the canonical image of this entry. One also obtains all labels $h\in H$ with $U_x\rho(h)c=U$ for some $c\in C^\times$, and a successful pair $(h,c)$. Put

$$
 \begin{aligned}
 H_1&=\{g\in H:U\rho(g)c_g=U\text{ for some }c_g\in C^\times\},\\
 A_0&=\{a|_U:a\in C,\ Ua\subseteq U\},&
 s(g)&=(\rho(g)c_g)|_U .
 \end{aligned}
$$

Then $H_1$ is the full target stabilizer of the entry, $D_B^0\le H_1$, and the corrected lifts $s(g)$ are determined modulo right multiplication by $A_0^\times$. They normalize $A_0$ and satisfy $s(g)s(g')\in s(gg')A_0^\times$. One may set $s(1)=1$ and $s(d)=\rho(d)|_U$ on $D_B^0$.

**Proof.**

Normality and commutation with $C$ give

$$
                    U_{x\rho(h)c}=U_x\rho(h)c
                 \qquad(h\in H,\ c\in C^\times).
$$

By [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators) this makes the first entry well defined and equivariant. Close $Fx$ linearly under the generator lifts of $D_B^0$ to find $U_x$. Every space obtained in the displayed formula is invariant under $D_B^0$. Thus by [orders](#6_positions/4_rows::lem::orders) we can enumerate the quotient $H/D_B^0$ and use [subspaces](../3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) for the full unit orbit at each value. Choose the least normalized subspace $U$ and merge the successful label cosets. This is a union over all labels attaining the chosen unit orbit. It gives one transporter coset and the full target stabilizer $H_1$. Apply a successful pair to get $w=x\rho(h)c$ with $U_w=U$.

All data for $H_1$ are now based on $U$. The correcting units on its generators can also be found by normalizing $U\rho(g)$ and $U$ to the same subspace and composing the witnesses. The subalgebra of $C$ preserving $U$ maps onto $A_0$. Its units surject onto $A_0^\times$ by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). Any unit in $C$ preserving $U$ has inverse preserving $U$ by dimension.

The full corrected matrices normalize $C$ and preserve $U$, so their restrictions normalize $A_0$. Two choices for the same label differ on the right by the restriction of a preserving unit. Products satisfy the stated rule, absorbing the projective scalar into the unit. For each $d\in D_B^0$ no correction is needed. Its uncorrected restriction commutes with $A_0$ and with every corrected lift of $H_1\cap K_B$ by definition of $D_B^0$.

If $w_i=x\rho(h_i)c_i$ are two successful choices and $g=h_1^{-1}h_2$, then $g\in H_1$ and

$$
           w_2=w_1s(g)a,\qquad
           a=(\zeta c_g^{-1}c_1^{-1}c_2)|_U\in A_0^\times
$$

for a nonzero scalar $\zeta$. The remaining unit preserves $U$ since the two choices align the entire span and $s(g)$ is invertible on it. In particular the later calculations need only one alignment. $\blacksquare$

---

<a id="6_positions/4_rows::def::rows"></a>`def::rows` << [def::batch](#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels)

**Definition (The whole batch object).**
On any span $U=U_w$ use the stabilizer, restriction algebra and lifts of [align](#6_positions/4_rows::lem::align). For every row name $\xi$ define

$$
        L_\xi=(H_1)_\xi\cap K_B,\qquad
        A_\xi^U=\sum_{\ell\in L_\xi}s(\ell)A_0 .
$$

Write $A_\xi$ when $U$ is understood. The batch object before alignment is

$$
       \mathcal B_B(x)=
          \left[U_x,\ (\xi,xA_\xi^{U_x})_\xi\right]_{C^\times}.
$$

The brackets denote simultaneous right multiplication by **one** unit of $C$ on the span and all its indicated subspaces. The row names are unchanged by the unit. A label $g$ moves the subspaces by its lift and the names by $\xi\mapsto\xi^g$.

---

<a id="6_positions/4_rows::lem::action"></a>`lem::action` << [def::rows](#6_positions/4_rows::def::rows), [def::batch](#6_positions/4_rows::def::batch)

**Lemma (Rows on the actual complement).**
The batch object is well defined on $xC$ and equivariant for $H$. After alignment, equality in its fiber is equality of the tables of submodules $(\xi,wA_\xi)_\xi$. The group $H_1$ acts genuinely on these tables by the corrected lifts. For a fixed reference row $\xi$, the action on its submodules factors through

$$
                  E=(H_1)_\xi/L_\xi ,
$$

the actual projection onto the complementary labels, including $P$. Writing $A=A_\xi$, the lifts in $E$ normalize $A$ and multiply modulo $A^\times$. The image $R$ of $D_B^0$ is normal in $E$, fixes each block and acts trivially on each center of $A/\operatorname{rad} A$. Also $E/R$ is a section of $H/D_B^0$.

**Proof.**

The product rule of [align](#6_positions/4_rows::lem::align) implies that $A_\xi$ is a unital algebra. The summands for $\ell,\ell'$ multiply into the summand for $\ell\ell'$ because $s(\ell')$ normalizes $A_0$. Starting with $A_0$ and lifts of generators of $L_\xi$ one obtains the entire algebra by linear and multiplicative closure. Changing the lifts by $A_0$-units does not affect it.

Take $T=\rho(g)c$ with $c\in C^\times$. It takes $U$ onto $UT$. The corresponding stabilizers of the unit orbits are conjugate by $g$ and $K_B$ is normal. Conjugation by $T$ transports the restriction algebras. It transports corrected lifts to corrected lifts at the new span up to units of its restriction algebra, since $T$ normalizes $C$ and the underlying labels are conjugated by $g$. Consequently, as operators between the two span coordinates,

$$
                     T^{-1}A_\xi^U T=A_{\xi^g}^{UT}.
$$

This proves equivariance and independence of the chosen generator. At fixed $U$ a preserving unit restricts to a unit of $A_0$, which preserves every $A_\xi$-submodule. Equality of the tables is therefore exactly equality of the batch objects there. The discrepancy in products of corrected lifts fixes the row submodules, proving the genuine action assertion.

In the row stabilizer the kernel on the complement is exactly $L_\xi$. Its lifts are units of $A$, as any invertible element of a unital matrix algebra has inverse in it. Thus they fix every $A$-submodule, and the indicated action descends to $E$. A change of lift from $E$ to $(H_1)_\xi$ changes the operator by an $A$-unit on the right. This proves the normalizing and product assertions.

The subgroup $D_B^0$ fixes every row name and its original lifts commute with the generators of $A$. Other choices of lift on $E$ give at most an inner automorphism on $A$. This fixes the block names and centers modulo the radical. The remaining quotient is a quotient of $(H_1)_\xi/D_B^0$. On restriction to any $E'\le E$ use $E'\cap R$, so the same bounds on the resulting quotient persist. $\blacksquare$


---

<a id="6_positions/4_rows::lem::blocks"></a>`lem::blocks` << [def::rows](#6_positions/4_rows::def::rows), [def::batch](#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge)

**Lemma (One call for each center identification).**
Use the row group $E$, its normal subgroup $R$ and the algebra $A$ of [action](#6_positions/4_rows::lem::action). Let $I=\operatorname{rad} A$. On an invariant $A$-subquotient of prime dimension $m_0$ killed by $I$, take a submodule admitting an embedding into a cyclic semisimple $A/I$-module. Use any current subgroup $E'\le E$ preserving the subquotient. Its canonical submodule and full transporter require cyclic problems on actual complementary subgroups of prime dimensions $m_j$ with

$$
                m_j\le m_0,\qquad
                \sum_j m_j\le 2^{2b(B)}m_0 .
$$

The other work is polynomial in the data and $2^{u(B)}$.

**Proof.**

In the decomposition of $A/I$ by [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras), consider an occurring block $\operatorname{Mat}_e(K)$ of multiplicity $c$. The module component consists of $c$ by $e$ arrays. A submodule on this component consists of all arrays with columns in a single subspace $S\le K^c$, since matrix units permit moving and adding individual columns. Its simple multiplicity equals $j=\dim_K S$. A cyclic semisimple module can use at most $e$ independent columns here. The embedding hypothesis gives $j\le e$ even if the given submodule is presented without a generator.

Treat the blocks as row names and their submodules as row contents. Normalizing lifts can permute blocks with their field identifications. For each source block first move its content to the fixed reference block of its orbit. This move includes the induced identification of the centers. The block size and multiplicity are preserved because the lift gives compatible isomorphisms of the algebra blocks and their module components. Work in the fixed model of the reference block. Let $L\le E'$ be its stabilizer and $L_0$ the subgroup fixing its center pointwise.

For $L_0$ an algebra automorphism of the block is inner by [YCL_14](../references.md#references::ref::YCL_14). Compose the operator on the right with a block unit so it commutes with the standard matrix units. Extend that unit by the identity in the other blocks and lift to an $A$-unit by [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators). Such a unit acts within each submodule.

The corrected operator is $K$-linear and is the same linear transformation on each column. The freedom in the inner correction is just a scalar, since a matrix commuting with every matrix unit is scalar. Changing the lift by an $A$-unit is absorbed by this correction. Products of corrected operators give the same kind of correction for the product label. Thus the column action of $L_0$ is projective over $K$.

The group $L/L_0$ is cyclic as a group of automorphisms of a finite field. It is an image of $L/(L\cap R)$ because $R$ fixes the centers. The latter group is a section of $H/D_B^0$ by [action](#6_positions/4_rows::lem::action). Lift a generator of the cyclic image through the relevant subgroups and quotients. Its order divides the order of some element of $H/D_B^0$, so by [orders](#6_positions/4_rows::lem::orders)

$$
                            [L:L_0]\le 2^{2b(B)} .
$$

Determine the center action on field basis elements. Its image and kernel may also be found by enumerating the image modulo $E'\cap R$, of order at most $2^{2u(B)}$. Use one lift for each **distinct** center value, hence one left coset $rL_0$ per value. Move the current submodule by that lift, then canonize the column space in the common reference coordinates under $L_0$. For positive rank, [stack](1_problem.md#6_positions/1_problem::lem::stack) asks for one cyclic problem of prime dimension

$$
                 cj[K:\mathbf F_p]\le ce[K:\mathbf F_p]=v,
$$

where $v$ is the prime dimension of the block component. Zero rank is direct. Apply [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to recover all successful labels in $L$ and restore the initial row move. This gives precisely the named-object answer needed at this block.

Only after these computations apply [lists](1_problem.md#6_positions/1_problem::lem::lists) to the block table. The name permutation image factors through $E'/(E'\cap R)$ and has order at most $2^{2u(B)}$. The combination makes no new cyclic calls. The table determines the submodule by direct sum. With $v_\beta$ the individual source component dimensions, the sum of the dimensions sent out is at most

$$
               2^{2b(B)}\sum_\beta v_\beta
                   =2^{2b(B)}m_0 .
$$

The field identifications are counted per source block. Sending each source to one reference and retaining its full record avoids an additional sum over target blocks. The column actions and table calculations are thus within the claimed cost. $\blacksquare$

---

<a id="6_positions/4_rows::lem::row_cost"></a>`lem::row_cost` << [def::rows](#6_positions/4_rows::def::rows), [def::batch](#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge)

**Lemma (Lifting one row through the radical).**
In prime dimension $m$ at the start of the batch, the canonical image of a cyclic row submodule of $U$ under its reference row stabilizer requires cyclic problems on subgroups of the complementary product only. Their prime dimensions satisfy

$$
                   m_j\le m,\qquad
               \sum_j m_j\le 2^{2b(B)}m .
$$

The other work is polynomial in $2^{u(B)}$ and the explicit data. The answer includes every transporting label in the reference stabilizer.

**Proof.**

By [action](#6_positions/4_rows::lem::action) work in $E$ with algebra $A=A_\xi$ and put $I=\operatorname{rad} A$. Canonize the images of the row submodule successively in $U/UI^l$, beginning with the zero quotient. The lifts normalize $A$, so they preserve the filtration. Fix the preceding target and act in its complete stabilizer. In $U/UI^{l+1}$ set

$$
             B_0=UI^l/UI^{l+1},\qquad
             Z=X+B_0,\qquad T=ZI\cap B_0 ,
$$

where $X$ is the current image of the cyclic submodule. The submodule $Z$ is the full inverse image of the fixed preceding target. Thus $Z$ and $T$ are fixed data. Since $B_0I=0$, we have $T=XI\cap B_0\le X\cap B_0$.

The intersection $X\cap B_0$ by itself need not embed into a cyclic semisimple module. For example in the regular module $X=U=F[a,b]/(a,b)^2$, the radical has two simple copies over the unique block of size one. The common term $T$ removes the obstruction. The natural map gives an embedding

$$
                  (X\cap B_0)/T\hookrightarrow X/XI,
$$

since its kernel before factoring is precisely $T$. Canonize this submodule in $B_0/T$ by [blocks](#6_positions/4_rows::lem::blocks). The inverse image of the selected target is the new fixed $B_1=X\cap B_0$, after moving $X$ by one successful label. Work in its full target stabilizer.

There remains a fixed exact sequence

$$
        0\longrightarrow B_0/B_1\longrightarrow Z/B_1
          \longrightarrow Z/B_0\longrightarrow0 .
$$

The projection restricted to $X/B_1$ is an isomorphism onto $Z/B_0$. Its inverse is an $A$-linear section. Choose an origin among all such sections by fixed linear equations for this exact sequence. The set is nonempty because of the current $X$, but the origin is chosen independently of its section. The difference space is

$$
                         \operatorname{Hom}_A(Z/B_0,B_0/B_1).
$$

Transport a section by the inverse lift on its input and the direct lift on its output. The two lifts have the same twist on the algebra, so the new section is $A$-linear. An $A$-unit acts trivially by $A$-linearity. Products of lifts therefore give a genuine affine action on the chosen coordinates, independent of lift choices.

Use [affine](2_layers.md#6_positions/2_layers::lem::affine) on the space of sections. Its acting group is an actual subgroup of the complementary product on the solvable domain and the remaining lists. That lemma uses only line requests of total charge at most the prime dimension of the difference space. Each line is a cyclic request with scalar algebra. A zero difference space needs no call. The section determines $X$ as the inverse image of its range in $Z$. Use [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) for both refinements and every layer, then pull back to the reference stabilizer with the kernel $L_\xi$.

The intersection and section share a single multiplicity bound. Put $Y=Z/B_0$, the image of $X$. There is an exact sequence of semisimple modules

$$
       0\longrightarrow B_1/T\longrightarrow X/XI
                       \longrightarrow Y/YI\longrightarrow0 .
$$

Indeed the preimage of $YI$ in $X$ is $B_1+XI$ and $B_1\cap XI=T$. At a block $\operatorname{Mat}_e(K)$ let $c,j,t$ be the simple multiplicities in $B_0/T,B_1/T,Y/YI$, respectively. Since $X/XI$ is cyclic, $j+t\le e$. The multiplicity in $B_0/B_1$ is $c-j$. This last module is killed by $I$, so every difference map factors through $Y/YI$. Thus the contribution of this block to the prime dimension of the difference space is $t(c-j)[K:\mathbf F_p]$.

For the intersection, [blocks](#6_positions/4_rows::lem::blocks) uses at most $2^{2b(B)}$ cyclic requests of dimension $cj[K:\mathbf F_p]$ at this block. Moving to its fixed target may permute the blocks. It preserves their sizes and multiplicities under that permutation, so we can add these charges in the new coordinates. Writing $q=2^{2b(B)}$, the combination of the two bounds at this block is

$$
      \bigl(qcj+t(c-j)\bigr)[K:\mathbf F_p]
                  \le q c(j+t)[K:\mathbf F_p]
                  \le qce[K:\mathbf F_p].
$$

Here one sums the section dimensions over the blocks before applying the affine lemma. No independent action on individual blocks of the section space is needed. Summing gives at most $q\dim_{\mathbf F_p}(B_0/T)$ in the layer, and hence at most $qm$ through the filtration. Each individual intersection request is bounded by its block dimension. Each section request is bounded by the dimension of the layer. The remaining work is polynomial in the data and $2^{u(B)}$. $\blacksquare$

---

<a id="6_positions/4_rows::prop::batch"></a>`prop::batch` << [def::rows](#6_positions/4_rows::def::rows), [def::batch](#6_positions/4_rows::def::batch), [6_positions/1_problem::def::labels](1_problem.md#6_positions/1_problem::def::labels), [6_positions/2_layers::def::charge](2_layers.md#6_positions/2_layers::def::charge), [1_model/2_machine::def::request](../1_model/2_machine.md#1_model/2_machine::def::request)

**Proposition (One canonical batch).**
The object $\mathcal B_B(x)$ has a canonical image and full label transporter computable with the complementary calls of at most $R_0$ source rows. For each source row the sum of prime dimensions is at most $2^{2b(B)}m$, and each dimension is at most $m$. Apart from these calls the bit cost is

$$
                      2^{O(u(B))}\bigl((R_0+1)N\bigr)^{O(1)} .
$$

**Proof.**

Take the first entry and one alignment by [align](#6_positions/4_rows::lem::align). By [action](#6_positions/4_rows::lem::action) the residual data are a genuine table in a single fixed group $H_1$. The encoding uses the fixed $U$ and the row subspaces themselves. Canonize each named source row once by transporting it to its reference name, applying [row_cost](#6_positions/4_rows::lem::row_cost) and restoring the row transporter. The row permutation image has order at most $|H_1/D_B^0|\le 2^{2u(B)}$. Combine the answers by [lists](1_problem.md#6_positions/1_problem::lem::lists) and restore the preliminary label. Distinct alignments give the same $H_1$ orbit and hence the same chosen batch.

The enumeration for the first entry is finished before any row is processed. The enumeration of row permutations starts only after every row has its complete record. Neither one multiplies the number of complementary calls. This gives the single-input counterpart of the row bound in [YCL_20](../references.md#references::ref::YCL_20). $\blacksquare$
