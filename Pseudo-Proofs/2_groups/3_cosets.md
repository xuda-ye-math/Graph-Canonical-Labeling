---
namespace: 2_groups/3_cosets
imports:
  - ../1_model/2_machine.md
  - 1_actions.md
  - 2_quotients.md
---

# Double cosets and correlated actions

Even when left and right actions start independently, after the first choice the admissible pairs can satisfy joint constraints. They must move together.

<a id="2_groups/3_cosets::def::double"></a>`def::double` << [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [2_groups/1_actions::def::image](1_actions.md#2_groups/1_actions::def::image)

**Definition (Double coset selection).**
For fixed $H$ and $A,B\le H$, write $D(H)$ for the task of choosing from $x\in H$ an element $c_{A,B}(x)$ such that

$$
       c_{A,B}(x)\in AxB,\qquad
       c_{A,B}(a x b)=c_{A,B}(x)\quad(a\in A,\ b\in B).
$$

Use the same selection rule on the same fixed ordered presentation of $H,A,B$. A request for $D(H)$ asks for the element. Where maps are required we specify how to obtain them.

---

<a id="2_groups/3_cosets::lem::pullback"></a>`lem::pullback` << [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [def::double](#2_groups/3_cosets::def::double)

**Lemma (Selection on a section).**
If $J=Y/R$ with $Y\le H$, one call to $D(H)$ suffices for $D(J)$. Only polynomial work on the given presentations and quotient maps is needed in addition.

**Proof.**

Take the full preimages $\widetilde A,\widetilde B$ of the two subgroups under $Y\to J$ and any lift $\widetilde x$ of the member. The set $\widetilde A\widetilde x\widetilde B$ lies in $Y$, projects onto $AxB$ and contains the full fiber above each projected element because $R\le\widetilde B$. It is independent of every lift and depends on the member only through $AxB$. Apply the specified selection in $H$ and project its answer. The operations use [presentation](2_quotients.md#2_groups/2_quotients::lem::presentation). $\blacksquare$

---

<a id="2_groups/3_cosets::lem::pairs"></a>`lem::pairs` << [def::double](#2_groups/3_cosets::def::double), [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A subgroup of pairs).**
For $P\le H^2$ acting by $x^{(a,b)}=a^{-1}xb$, one call to $D(H^2)$ suffices for a canonical image. For $P=A\times B$ one can instead use $D(H)$. When $H\in\widehat\Gamma_d$, recovering a full answer to the chosen target costs an additional $(Q_dN)^{O(1)}$.

**Proof.**

Let $\Delta_H=\{(h,h):h\in H\}$. In the double coset

$$
                      \Delta_H(1,x)P
$$

every pair $(u,v)=(ha,hxb)$ gives $u^{-1}v=a^{-1}xb$. Replacing $x$ by $a^{-1}xb$ with $(a,b)\in P$ leaves this double coset unchanged, since $(1,a^{-1}xb)=(a^{-1},a^{-1})(1,x)(a,b)$. Decode any selected pair as above. For independent sides the orbit is already $AxB$.

The elements carrying $x$ to $y$ in the given action are exactly

$$
                P\cap (x,1)\Delta_H (y^{-1},1).
$$

Indeed $a^{-1}xb=y$ means $a=xby^{-1}$. The displayed translate of the diagonal is a right coset of its conjugate by the left multiplier. Use [closure](2_quotients.md#2_groups/2_quotients::lem::closure) and [transport](2_quotients.md#2_groups/2_quotients::prop::transport) in $H^2$, including when $P$ is a direct product. The source subgroup and representative give a full answer by [image](1_actions.md#2_groups/1_actions::def::image). $\blacksquare$

---

<a id="2_groups/3_cosets::lem::joint"></a>`lem::joint` << [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [2_groups/1_actions::def::image](1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::factors](2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Two projections with a common acting group).**
Let $H$ embed by two projections into $J\times M$. Suppose $H,J,M$ are given permutation quotients in $\widehat\Gamma_d$ with explicit projection maps. For $P\le H^2$ acting by left and right multiplication as in [pairs](#2_groups/3_cosets::lem::pairs), choose the first projected member canonically under the projected pairs. Retain its full stabilizer in $P$ and then choose the second projected member under the image of that stabilizer. This gives a canonical member of the original orbit. Apart from the two selection procedures, the cost is $(Q_dN)^{O(1)}$.

**Proof.**

Lift a transporter for the first projected pair to $P$ by [presentation](2_quotients.md#2_groups/2_quotients::lem::presentation), applying it to the actual member. Also take the full preimage of the target stabilizer in $P$. By [fiber](1_actions.md#2_groups/1_actions::lem::fiber) the remaining choices are exactly one orbit under this subgroup. Do the same for the second projection, using the actual subgroup of pairs on $M$. A map in this subgroup has a lift that preserves the first target. The two targets determine the resulting member uniquely by injectivity. Their common stabilizer in $P$ is exact. All fixed-target costs are covered by [pairs](#2_groups/3_cosets::lem::pairs), and the lifts are taken within images. $\blacksquare$

---

<a id="2_groups/3_cosets::def::product"></a>`def::product` << [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section)

**Definition (Wreath product coordinates).**
Let $W$ act on $q\ge1$ positions. Use the convention

$$
 \begin{aligned}
 H\wr W&=H^q\rtimes W,\\
 ((u_i),\pi)((v_i),\sigma)&=((u_i v_{i^\pi}),\pi\sigma).
 \end{aligned}
$$

If $H$ acts faithfully on $s$ points and $W\le S_q$, use $q$ copies of the point set with one marker in each copy. On copy $i$ a member acts by $u_i$ and moves the result to copy $i^\pi$. Markers record the position permutation, even for $s=0$. This gives faithful degree $q(s+1)$.

---

<a id="2_groups/3_cosets::lem::wreath"></a>`lem::wreath` << [def::double](#2_groups/3_cosets::def::double), [2_groups/2_quotients::def::section](2_quotients.md#2_groups/2_quotients::def::section), [def::product](#2_groups/3_cosets::def::product), [2_groups/2_quotients::def::factors](2_quotients.md#2_groups/2_quotients::def::factors)

**Lemma (Lifting a request on a wreath product).**
For $Y\le H$, $R\trianglelefteq Y$ and $W\le S_q$, a request for $D((Y/R)\wr W)$ reduces to one request for $D(H\wr W)$ with polynomial extra work in the explicit sizes including $q$. If $H,W\in\widehat\Gamma_d$, the larger group also belongs to $\widehat\Gamma_d$.

**Proof.**

The map $Y\wr W\to(Y/R)\wr W$ given by coordinate projection and the identity on $W$ is a surjective homomorphism by the displayed multiplication law. Its kernel is $R^q$, acting independently in all positions. Apply [pullback](#2_groups/3_cosets::lem::pullback) inside $H\wr W$. Construct the cover with copies and markers as in [product](#2_groups/3_cosets::def::product), lifting the generators of $W$ by identity local maps and adding one copy of the base generators at each position. At a quotient base use the corresponding product of denominators. Apply [presentation](2_quotients.md#2_groups/2_quotients::lem::presentation) to the lifted subgroups. Membership in the class follows from [closure](2_quotients.md#2_groups/2_quotients::lem::closure) using $W$ itself. $\blacksquare$
