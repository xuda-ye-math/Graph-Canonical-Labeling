---
namespace: 6_positions/1_problem
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../3_algebra/1_tools.md
  - ../3_algebra/3_solvable.md
---

# Fixed positions and the objects they move

The positions of a product can have fixed names even when the group imposes relations between them. For example, a diagonal subgroup may forbid every change at one position alone. We keep the actual labels throughout, including when a smaller space suffices to choose an image.

<a id="6_positions/1_problem::def::labels"></a>`def::labels` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [3_algebra/1_tools::def::algebra](../3_algebra/1_tools.md#3_algebra/1_tools::def::algebra)

**Definition (Labels and cyclic subspaces).**
Let $P$ be a solvable permutation group on an ordered domain $\Omega$. Let $G_1,\ldots,G_s$ be individually listed groups with their regular permutation representations. Use joint generators for

$$
                  H\le P\times\prod_{i=1}^s G_i .
$$

The position names are fixed. A **label** is an element of $H$. Take a finite field $F$ of characteristic $p$, an $F$-space $V$ and a projective right action of $H$ given by generator lifts. On nonzero spaces write the lifts as $\rho(g)$, with

$$
 \rho(1)=1,\qquad \rho(g)\rho(h)=\omega(g,h)\rho(gh),
 \qquad \omega(g,h)\in F^\times .
$$

Only $H$ needs an action. Let $C\le\operatorname{End}_F(V)$ be a unital $F$-algebra commuting elementwise with every lift. This is the label model of [YCL_19](../references.md#references::ref::YCL_19). Use the size convention of [size](../1_model/2_machine.md#1_model/2_machine::def::size), counting the individual lists and permutation domains, the field degrees, the matrices and $p$ by value. Write $m=\dim_{\mathbf F_p}V$ for the **prime dimension**.

In the **cyclic problem**, the input $x\in V$ represents $X=xC$. The label $g$ sends $X$ to $X^g=X\rho(g)$. Choose a canonical image<sup>[image](../2_groups/1_actions.md#2_groups/1_actions::def::image)</sup> $X^*$ in this action. In particular the output must be constant under $x\mapsto x\rho(g)c$ for $g\in H$, $c\in C^\times$. Return

$$
 T_H(X,X^*)=\{g\in H:X^g=X^*\}=H_Xh_0=h_0H_{X^*},
$$

by one member and stabilizer generators. Choose a generator $x^*$ depending only on $X^*$ and the fixed data, and give a unit $c_0\in C^\times$ with $x\rho(h_0)c_0=x^*$ for the lift used.

The **ordinary problem** asks for a canonical image of a given subspace under $H$, with all transporting labels. It allows no additional motion of that subspace by $C^\times$. The zero subspace has the whole group as stabilizer. On the zero space use the unique map and the trivial group of units.

---

<a id="6_positions/1_problem::def::named"></a>`def::named` << [def::labels](#6_positions/1_problem::def::labels)

**Definition (Named matrix positions).**
In the label model take the listed groups to be faithful matrix groups $G_i\le\mathrm{GL}_{a_i}(q_i)$, with $a_i\ge1$ and each $q_i$ a power of $p$. A zero-dimensional position is trivial and can be removed. Use the bounds

$$
 w_i=a_i\lceil\log q_i\rceil,\qquad
 W=\sum_i w_i,\qquad
 \mathfrak r\ge
 \max\bigl(\{3,\lceil\log(s+2)\rceil\}\cup\{w_i:1\le i\le s\}\bigr).
$$

One can take the least permitted integer $\mathfrak r$. The empty product has $W=0$. Matrix actions used as auxiliary data on listed positions may have central kernels when this is specified. Their labels are still elements of the listed groups.

---

<a id="6_positions/1_problem::lem::coordinates"></a>`lem::coordinates` << [def::labels](#6_positions/1_problem::def::labels)

**Lemma (Fixed coordinates and witnesses).**
For the cyclic problem, an image subspace and one successful label suffice to select its generator and recover a correcting unit in polynomial bit time. The same assertion holds on invariant subquotients. Fixing a cyclic subspace as an intermediate target permits the use of its full label stabilizer, even when the corresponding generators require different correcting units.

**Proof.**

On an ordered cover, use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to give each subgroup and coset a fixed description. Compute matrices for fixed generators by membership programs, dividing each projective matrix by its first nonzero entry if necessary. Use row reduction with a fixed ordering for spaces, transposing first for column spaces. Run the deterministic algebra and field algorithms of [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) on these descriptions. In particular, the choice of a decomposition or a section can depend on an already selected target. It must be independent of the temporary label used to reach that target.

For a cyclic subspace $T$, put $J=\operatorname{rad}C$. Decompose $T/TJ$ over $C/J$ into matrix blocks. On a block $\operatorname{Mat}_e(K)$ express the module as arrays with $z$ rows and $e$ columns, acted on by right multiplication.

A generator has column span $K^z$, so $z\le e$. Use the array $[I_z\ 0]$ in each block and lift the resulting element by a fixed linear section to $t\in T$. From $T=tC+TJ$ one obtains $T=tC+TJ^j$ for every positive $j$. Nilpotence gives $T=tC$.

By [generators](../3_algebra/1_tools.md#3_algebra/1_tools::lem::generators), the generators of $T$ are exactly $tC^\times$. Thus from $X\rho(h_0)=T$ we can compute $c_0$ with $x\rho(h_0)c_0=t$. In an algebra image first compute the unit there and lift it through the algebra epimorphism. If the label lift is rescaled, absorb the inverse scalar in the unit.

For clarity, on $H\times C^\times$ use multiplication

$$
            (g,c)(h,d)=(gh,\omega(g,h)cd).
$$

The scalar identity from associativity of the lifts makes this a group, acting by $x\mapsto x\rho(g)c$. The stabilizer of $t$ projects onto $H_T$ by the unit calculation. Its kernel is

$$
          (1+\{b\in C:tb=0\})\cap C^\times .
$$

One can therefore keep the projected stabilizer and solve again for corrections as needed. There is no requirement that the chosen units form a homomorphism. All the operations use polynomial time with the stated size convention. $\blacksquare$

---

<a id="6_positions/1_problem::lem::stack"></a>`lem::stack` << [def::labels](#6_positions/1_problem::def::labels)

**Lemma (Ordinary subspaces as cyclic subspaces).**
An ordinary subspace of rank $k>0$ in prime dimension $m$ needs one cyclic problem of prime dimension $km$ with unchanged labels. Both its canonical image and its full transporter are recovered from the cyclic answer.

**Proof.**

Put an ordered row basis in the $k$ copies of $V$ in $V^{\oplus k}$, use the same lift on every copy, and let the full matrix algebra on the copy index act by taking arbitrary linear combinations of the rows. It commutes with the diagonal lifts. For subspace $Z$ this gives precisely $Z^{\oplus k}$ as the cyclic subspace, independent of the basis, as in [YCL_19](../references.md#references::ref::YCL_19). Projecting to the first copy recovers $Z$ and commutes with the label action. This proves both assertions. Rank zero requires no call. $\blacksquare$

---

<a id="6_positions/1_problem::lem::projections"></a>`lem::projections` << [def::labels](#6_positions/1_problem::def::labels), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Lemma (Changing a cover on a descended action).**
Suppose a group $L$ acts through a given epimorphism $\pi:L\to L'$. Let $D\le L$ be the current subgroup and $\alpha:\widetilde L\to L'$ another epimorphism on permutation presentations<sup>[section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)</sup>. A canonical image and transporter can be obtained by using the induced action of $\pi(D)$ pulled back to

$$
                         \widetilde D=\alpha^{-1}(\pi(D)).
$$

This transfer uses polynomial time apart from the call on $\widetilde D$. When the object is a vector or subspace it does not increase the dimension.

**Proof.**

The two actions have exactly the same reachable points. For each pair $x,y$ of points the desired transporter is

$$
 T_D(x,y)=(\pi|_D)^{-1}\bigl(\alpha(T_{\widetilde D}(x,y))\bigr).
$$

Indeed every image label has a lift into $\widetilde D$ and all such lifts have the same action. On return take all preimages in $D$. Every preimage operation here is applied to a subgroup of the known image, or its coset. Use [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) to lift generators and include the whole kernel. The canonical choice may depend on the fixed cover and the fixed current subgroup. There is no need for an action on elements of $\widetilde L$ outside $\widetilde D$. $\blacksquare$

---

<a id="6_positions/1_problem::lem::cosets"></a>`lem::cosets` << [def::labels](#6_positions/1_problem::def::labels)

**Lemma (Right translation of a coset at fixed positions).**
For $A,B\le H$ and $z\in H$ one can canonize $Az$ under right translation by $B$ and return all transporting elements of $B$ in polynomial time. The input and the output may be given by generators of $A$ and one element.

**Proof.**

Apply the right action $(a,b):z\mapsto a^{-1}zb$ of $A\times B$. At a listed position $i$, enumerate the image of the current subgroup in $G_i^2$, of size at most $|G_i|^2$. Choose a least reachable value of the coordinate, apply a joint lift to every coordinate, and retain the full preimage of the new value stabilizer. Each step is an application of [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber). Hence we pay a sum of local enumeration costs.

The last coordinate is a permutation $f\in P$. The pair $(a,b)$ takes its graph to

$$
                  \{(\omega^a,(\omega^f)^b):\omega\in\Omega\},
$$

the graph of $a^{-1}fb$. Use the actual remaining image in $P^2$, a solvable permutation group, to canonize the binary indicator vector on $\Omega^2$ by [solvable](../3_algebra/3_solvable.md#3_algebra/3_solvable::thm::solvable). Pull back the full pair transporter, including the kernel of this last projection.

Let $c$ be the resulting member of $AzB$. The result for the coset is $Ac$. Changing $z$ by left multiplication in $A$ does not change its pair orbit. A label $b\in B$ sends $Az$ to $Ac$ precisely when $a^{-1}zb=c$ for some $a\in A$. Projecting the full pair answer to $B$ therefore gives exactly the required coset. $\blacksquare$

---

<a id="6_positions/1_problem::lem::lists"></a>`lem::lists` << [def::labels](#6_positions/1_problem::def::labels), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Tables with a small row permutation image).**
Let $L\le H$ permute a finite row set and transport objects between the rows, with a genuine action on the objects carrying their row names. A table has one object per row. Suppose the row names are explicit and the row permutation image has order at most $D$. A known label can be applied to a represented object in polynomial time. Standard named objects have fixed comparable encodings. Objects may be represented by any member of an equivalence class when the action respects that equivalence.

After one canonical image computation per source row in the stabilizer of a fixed reference row, with all transporting labels, one can canonize the table under $L$ and recover the full transporter in time polynomial in $D$ and the explicit data, including the table and the row answers.

**Proof.**

In each row orbit fix one reference row and one canonical procedure for its stabilizer. Send each named object there by any row transporter and use that same procedure. Write $a$ for the resulting standard named object, $h$ for one total transporter to it and $L_a$ for its stabilizer. By [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records) the data

$$
                              (a,L_a h^{-1})
$$

encode the original named object faithfully. Its right action keeps $a$ and right translates the coset. The code includes the row orbit and the full standard target. The choice of the initial row transporter cannot affect the result.

Enumerate the attainable row permutations and use one actual lift for each. In the kernel on rows, process the translated records in fixed row order by [cosets](#6_positions/1_problem::lem::cosets), restricting each time to the target stabilizer within the current kernel subgroup. The left subgroup of each record stays fixed. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to choose among the candidates in the same table coordinates and merge all tied transporters. The same kernel procedure is used in every branch. Any branch that can reach the winning table belongs to its kernel orbit and selects that same table.

Apply a winning transporter to the original table or decode the records. The row computations have all finished before the permutation enumeration begins. In particular none of them is repeated for a different row permutation. $\blacksquare$
