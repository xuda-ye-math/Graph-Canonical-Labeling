---
namespace: 2_groups/1_actions
imports: []
---

# Choosing an image and retaining all maps

We use the full set of ways to reach a chosen object. Later tests can distinguish maps that the earlier tests could not distinguish.

<a id="2_groups/1_actions::def::image"></a>`def::image`

**Definition (Fixed action and canonical image).**
Let a finite group $G$ act on the right on a set of encoded objects. Keep the action, its ordered ambient coordinates and all distinguished group data fixed while $x$ varies. Write $x^G$ for its orbit, $G_x$ for its stabilizer and

$$
                  T_G(x,y)=\{g\in G:x^g=y\}.
$$

A canonical image is a function $c$ on these inputs with $c(x)\in x^G$ and $c(x^g)=c(x)$ for all $g\in G$. Equality here is equality of the objects in their common coordinates. For subspaces and cosets one uses fixed encodings of the subspaces and cosets whenever comparing answers.

A full answer supplies $z=c(x)$, one $t$ with $x^t=z$ and generators for $G_z$ or $G_x$. Either list gives the other, since

$$
             T_G(x,z)=G_xt=tG_z,\qquad G_z=t^{-1}G_xt.
$$

These identities follow by composing a transporter with $t^{-1}$ on the appropriate side. An ineffective kernel belongs to both stabilizers. The particular $t$ and the lists of generators need not be canonical.

---

<a id="2_groups/1_actions::lem::fiber"></a>`lem::fiber` << [def::image](#2_groups/1_actions::def::image)

**Lemma (Moving to a fixed fiber).**
Let $f$ be an equivariant map. If $f(x)^t=z$ with $z$ canonical for $f(x)$, then

$$
             x^G\cap f^{-1}(z)=(x^t)^{G_z}.
$$

Any further canonical choice in this orbit, made using fixed target data, is canonical for $x$. All of its transporters are obtained by composing $t$ with the transporters in $G_z$.

**Proof.**

A map $u$ reaches the fiber exactly when $f(x)^u=z$, or $t^{-1}u\in G_z$. This proves the equality and the transporter formula. Replacing $x$ by $x^g$ gives the same intersection. Every stabilizer of an object in the intersection fixes its projection $z$, so the final target stabilizer inside $G_z$ is already the full one.

In particular, when fixing an ordered list of projections, at each step move the entire object and retain the stabilizer of all the targets chosen so far. If the projections separate objects, the last object is determined uniquely. $\blacksquare$

---

<a id="2_groups/1_actions::lem::branches"></a>`lem::branches` << [def::image](#2_groups/1_actions::def::image)

**Lemma (One subgroup and all tied branches).**
Fix $K\le G$ and take one $r$ for each left coset $rK$ of $K$ in $G$. Compute the same $K$-canonical image of $x^r$ in every branch. The least encoded result is a canonical image for $G$. If every branch gives a full answer then the full answer for $G$ can be recovered by group operations on the tied answers.

**Proof.**

Left multiplication by $g$ permutes the cosets $rK$. The $K$-orbits of the branch inputs for $x^g$ are therefore the same multiset as for $x$. If a branch can reach the least chosen image $z$, its $K$-orbit contains $z$ and is the orbit of a winning branch. It uses the same rule and must also return $z$.

For each winning branch, multiply its entire set of transporters on the left by $r$. Their union is $T_G(x,z)$. Write the pieces as $L_i z_i$ and choose $t$ in the union. Right multiplication by $t^{-1}$ gives a union equal to the subgroup $G_x$. Each $z_i t^{-1}$ lies in that subgroup, hence so does $L_i$. Conversely the indicated generators include each piece after translation. Thus

$$
                    G_x=\langle L_i,z_i t^{-1}: i\text{ wins}\rangle .
$$

If only the images were covered in a reduction, an additional computation of the complete transporter to the chosen target can be necessary. $\blacksquare$

---

<a id="2_groups/1_actions::lem::records"></a>`lem::records` << [def::image](#2_groups/1_actions::def::image)

**Lemma (Objects with moving names).**
Suppose $w$ includes its name $i$ and the projection to names is equivariant. One may send $i$ to the first name $i_0$ in its orbit and choose a canonical object in the fiber under $G_{i_0}$. If $w^t=z$ is the resulting named target, then

$$
                        (z,G_z t^{-1})
$$

is a lossless record. Under $w\mapsto w^g$ the first entry stays fixed and the second is multiplied on the right by $g$.

**Proof.**

The assertion about names follows from [fiber](#2_groups/1_actions::lem::fiber). The second entry is precisely $T_G(z,w)$. Every element in it sends $z$ to $w$, establishing losslessness. Also $T_G(z,w^g)=T_G(z,w)g$. The argument applies to a named tuple or a whole named substructure, even when the stabilizer of the name acts nontrivially on its content. $\blacksquare$

---

<a id="2_groups/1_actions::def::restriction"></a>`def::restriction` << [def::image](#2_groups/1_actions::def::image)

**Definition (One strict restriction).**
For a fixed action a restriction procedure reports a singleton orbit if the whole group fixes $x$. Otherwise it supplies $t_x\in G$ and a proper subgroup $K_x<G$ such that, for all $g\in G$,

$$
             K_{x^g}=K_x,\qquad t_x^{-1}g t_{x^g}\in K_x .
$$

Equivalently the nonempty proper coset $C(x)=t_xK_x$ satisfies $C(x^g)=g^{-1}C(x)$. The subgroup can be read off as $C(x)^{-1}C(x)$. A nonconstant equivariant projection on the orbit supplies such a coset by taking all maps to a canonical value of that projection.

---

<a id="2_groups/1_actions::lem::restart"></a>`lem::restart` << [def::image](#2_groups/1_actions::def::image), [def::restriction](#2_groups/1_actions::def::restriction)

**Lemma (Lifting and restarting on the original object).**
A strict restriction on an equivariant projection through a quotient of $G$ lifts to a strict restriction on $x$. If a restriction procedure is available also on every resulting subgroup with its fixed action, iteration produces a full canonical answer after at most $\lfloor\log|G|\rfloor$ strict steps.

**Proof.**

Let $\pi:G\to H$ be onto and suppose $f(x^g)=f(x)^{\pi(g)}$. The preimage of a proper coset in $H$ is a proper coset in $G$. The defining transformation rule passes to this preimage. Any lift of its representative suffices.

For one strict step, compare $x^{t_x}$ with $(x^g)^{t_{x^g}}$. They differ by $t_x^{-1}g t_{x^g}\in K_x$. The new group is common to both computations. Recompute its fixed data from that group, and use the original object in its new position. If $g\in G_x$, the defining condition gives $t_x^{-1}gt_x\in K_x$. Thus the full stabilizer of $x^{t_x}$ in $G$ is contained in $K_x$.

Every target reached thereafter is $(x^{t_x})^k$ with $k\in K_x$. Its full stabilizer is still in $K_x$ by conjugation, and every transporter from $x$ to this target is in $t_xK_x$. Induction on the group order now proves canonicity and completeness, with the identity and the whole current group in the singleton case. Each strict step decreases the order by at least a factor of two. $\blacksquare$
