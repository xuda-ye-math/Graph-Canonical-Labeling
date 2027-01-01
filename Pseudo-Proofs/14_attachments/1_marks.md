---
namespace: 14_attachments/1_marks
imports:
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../2_groups/4_strings.md
  - ../3_algebra/1_tools.md
  - ../7_vectors/5_coordinates.md
  - ../7_vectors/6_affine.md
---

# Separating two permutation groups

A child may admit many numberings of its boundary. We will distinguish them in stages. One stage needs a finite object fixed by a prescribed subgroup and moved by the current group. We derive the construction of [YCZ_marks](../references.md#references::ref::YCZ_marks) from the structural results of [YCL_4](../references.md#references::ref::YCL_4) and [YCL_7](../references.md#references::ref::YCL_7), allowing a specified normal subgroup to act trivially.

<a id="14_attachments/1_marks::def::mark"></a>`def::mark` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Definition (A separating mark).**
Let $D\trianglelefteq R\le S_b$ with $D\le\Theta<R$, on a fixed ordered set of $b$ letters. A mark consists of a finite ordered domain $\Omega$, an action of $R$ on it specified on generators, and a set $Z$ of ordered tuples of letters from $\Omega$ such that

$$
          D\le\ker(R\to\operatorname{Sym}(\Omega)),\qquad
          \Theta\le\operatorname{Stab}_R(Z)<R .
$$

The action on tuples is entrywise and preserves positions. The inclusion for $D$ need not be an equality. Subsets are sets of one-letter tuples. We list only the tuples of $Z$. Put $B=\max\{5,b\}$ and use $Q_B$ and $N$ from [size](../1_model/2_machine.md#1_model/2_machine::def::size). Call a construction small if its deterministic bit cost, including the entire output, is $(Q_B N)^{O(1)}$.

All choices are made from the ordered data $(R,\Theta,D)$ after replacing generating sets by the fixed lists of [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). No invariance under renaming the positions is needed. We normally take $D=1$.

---

<a id="14_attachments/1_marks::def::layer"></a>`def::layer` << [def::mark](#14_attachments/1_marks::def::mark), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Definition (A supplemented chief factor).**
In $R/D$ take an ascending chief series. Lift it to $D=R_0<\cdots<R_c=R$. Take the first $i$ with $\Theta R_i=R$ and put

$$
        K=R/R_{i-1},\quad M=R_i/R_{i-1},\quad
        P=\Theta R_{i-1}/R_{i-1},\quad L=P\cap M .
$$

Then $K=PM$, $P<K$, $L<M$ and $L\trianglelefteq P$. Moreover $M$ is a minimal nontrivial normal subgroup of $K$. It is elementary abelian or a direct product of isomorphic nonabelian simple groups by [YCL_4](../references.md#references::ref::YCL_4).

---

<a id="14_attachments/1_marks::lem::reduction"></a>`lem::reduction` << [def::layer](#14_attachments/1_marks::def::layer), [def::mark](#14_attachments/1_marks::def::mark)

**Lemma (One moved set).**
It suffices to construct a small explicit $K$-set of letters and a small set of tuples on these letters invariant under $P$ and moved by $M$.

**Proof.**

Compute the chief series and all quotient data by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). Test the products by orders. Minimality of $i$ gives $\Theta R_{i-1}<R$, and $M\le P$ would contradict $PM=K$. Thus the indicated conditions give a proper stabilizer containing $P$. Pull back along $R\to K$. This kills $R_{i-1}$ on every letter, and in particular kills $D$.

To specify actions on the original generators one may first give the action on generators from $\Theta$ and $R_i$. Once the action law on $K$ is proved, constructive membership in their product $R$ evaluates it on the original list by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). $\blacksquare$

---

<a id="14_attachments/1_marks::lem::scalars"></a>`lem::scalars` << [def::layer](#14_attachments/1_marks::def::layer)

**Lemma (Scalars on a conjugation section).**
Suppose $M$ is elementary abelian of exponent $p$. Write $V=M$ over $\mathbb F_p$ with the conjugation action of $R$. Every eigenvalue of each element on $V$ or $V^*$ over the algebraic closure has order at most $b^2$.

**Proof.**

Fix $g\in R$ and choose a Sylow $p$-subgroup $U$ of $R_i$. Its image in $V$ is all of $V$ because the index divides $[R_i:U]$ and is a power of $p$. Choose $a\in R_i$ with $U^a=U^{g^{-1}}$ by Sylow conjugacy. Then $s=ag$ normalizes $U$ and induces the same map as $g$ on $V$.

Regard permutations as matrices on $W=\mathbb F_p^b$. In the span of $U$ let $I$ be the ideal spanned by $u-1$ for $u\in U$. A finite $p$-group acting linearly on a nonzero space over $\mathbb F_p$ fixes a nonzero vector by orbit counting. Iterating on quotients makes $U$ unitriangular, so $I^b=0$. Conjugation by $s$ preserves $I$. For $U_j=U\cap(1+I^j)$ the map

$$
                 U_j/U_{j+1}\longrightarrow I^j/I^{j+1},
                 \qquad uU_{j+1}\longmapsto u-1+I^{j+1}
$$

is an equivariant additive injection since $I^{2j}\subseteq I^{j+1}$ for $j\ge1$. These successive groups are thus prime-field spaces. Their images give the successive quotients of the filtration of $V$ by the images of $U_1=U$ through $U_b=1$.

Every eigenvalue on $V$ therefore occurs on $\operatorname{End}(W)$ under conjugation by $s$. This action permutes the $b^2$ matrix units. An eigenvalue on a cycle has order dividing its length, even if the length is divisible by $p$. Passing to the dual inverts the eigenvalues. $\blacksquare$

---

<a id="14_attachments/1_marks::lem::direction"></a>`lem::direction` << [def::mark](#14_attachments/1_marks::def::mark), [def::layer](#14_attachments/1_marks::def::layer), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [7_vectors/5_coordinates::def::leaf](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::def::leaf), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (A dual line with few images).**
For elementary abelian $M$, put $V=M$ and $u=\dim_{\mathbb F_p} V$. In small cost one can construct a finite extension $E/\mathbb F_p$ of degree at most $u$ and a nonzero prime-field linear map $f:V\to E$ for which the line $Ef$ has at most $Q_B^{O(1)}$ images under $R$. The action on forms is by inverse substitution.

**Proof.**

1. **A single summand.** Minimal normality makes $V$ simple under $R$. Its source is exactly the section $R_i/R_{i-1}$ on $b$ permutation points, and $p\le b$, $u\le\log(b!)$. Obtain coordinates by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). Use the splitting in [ordinary](../7_vectors/6_affine.md#7_vectors/6_affine::prop::ordinary) and [YCL_7](../references.md#references::ref::YCL_7). The endomorphism field $E_0$ makes $V$ absolutely simple. At a nonscalar center of dimension $z$, extend the field by degree at most $z$ and project to one of the $z$ transitively permuted summands. Restrict to its stabilizer of index $z$. The new dimension is divided by $z$.

   Iterating gives a homogeneous space $X$ of dimension $m$ over $E$ for $Y\le R$. In fact $[E:\mathbb F_p]m\le u$ and $[R:Y]m\le u$, since each increase in field degree or subgroup index is paid for by the dimension drop. Composing the projections after extension to $E$ gives a $Y$-equivariant surjection

   $$
                          E\otimes_{E_0} V\longrightarrow X .
   $$

   The image of $1\otimes V$ spans $X$ over $E$. By [inherit](../7_vectors/6_affine.md#7_vectors/6_affine::lem::inherit) the sum $\Sigma$ of $\log\mu(T)$ over the original nonabelian slots of this leaf is $O(\log(b+2))$. Here $\mu$ denotes the least proper subgroup index.

2. **A line in each factor.** Use the chief tensor decomposition of [YCL_7](../references.md#references::ref::YCL_7) as in [coordinates](../7_vectors/5_coordinates.md#7_vectors/5_coordinates::lem::coordinates), before taking tensor powers. Each active elementary abelian layer contributes a factor of dimension $a>1$. Each simple slot contributes one of dimension $e\ge2$. The product of these dimensions is $m$. Fix the names of all simple slots at index at most $\lfloor\log m\rfloor!$. The remaining action is projective on each factor, and scalar ambiguity does not affect lines in the dual.

   For an elementary abelian layer $A$, its projective lifts $B_x$ for $x\in A$ form a basis of the full matrix algebra and $|A|=a^2$. The projective normalizer has order at most $|\operatorname{Aut}(A)|\,|A|$. Indeed a lift in the kernel of the action on $A$ scales each $B_x$ by $c_x$. Since $B_xB_y$ is proportional to $B_{xy}$, these scalars form a character. A trivial character centralizes a full matrix algebra. There are at most $|A|$ characters and an automorphism is determined on at most $\log|A|$ generators. Any dual line thus costs $2^{O(\log^2 a)}$ images.

   For a simple slot $T$, the same character argument and perfectness give an injection of the projective normalizer into $\operatorname{Aut}(T)$. The faithful projective action is absolutely simple and its lifts span the full matrix algebra. Except for $A_j$ with $j\ge7$, [YCL_4](../references.md#references::ref::YCL_4) gives $|\operatorname{Aut}(T)|\le |T|^2=2^{O(\log^2\mu(T))}$. Take any dual line.

   For $A_j$ with $j\ge7$ the constructive alternating line result of [YCL_7](../references.md#references::ref::YCL_7) gives a dual line over the current field $E$ fixed by the alternating group off $s\le32\log e$ prescribed letters. Since the projective normalizer embeds in $S_j$ and contains the inner action, the orbit has size at most $2j^s$. Here $j=\mu(A_j)\le b$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). The same bound holds for any subgroup of the normalizer.

3. **Pullback.** Take the tensor of the chosen forms, with the whole dual line when $m=1$. The logarithm of its line orbit under $Y$ is at most

   $$
       O\big(\log^2(m+1)+\Sigma^2+\log(b+2)\log m\big)
               =O(\log^2(b+2)).
   $$

   This includes the slot permutation index. Pull back along the surjection and restrict to $1\otimes V$. The form remains nonzero by spanning. Its line orbit under $R$ grows by at most $[R:Y]\le u$. The constructions on one path use [algebras](../3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras) and the effective tensor and line constructions of [YCL_7](../references.md#references::ref::YCL_7) on explicit fields of degree at most $u$, with the characteristic counted by value. This proves the cost as well as the bound. $\blacksquare$

---

<a id="14_attachments/1_marks::lem::equations"></a>`lem::equations` << [def::layer](#14_attachments/1_marks::def::layer), [def::mark](#14_attachments/1_marks::def::mark)

**Lemma (Affine equations for an abelian factor).**
If $M$ is abelian there is a small mark with stabilizer precisely the inverse image of $P$.

**Proof.**

1. **Prime-field forms.** For $Ef$ as in [direction](#14_attachments/1_marks::lem::direction), the line stabilizer acts by a cyclic subgroup of $E^\times$. A generator of this subgroup is an eigenvalue of some element on $E\otimes_{\mathbb F_p}V^*$. By [scalars](#14_attachments/1_marks::lem::scalars) there are at most $b^2$ scalars. A prime-field coordinate of $f$ nonzero on some basis vector therefore has at most $b^2|(Ef)^R|$ images. Taking that coordinate commutes with inverse substitution. List its orbit $\mathcal L$ by [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). The orbit spans $V^*$, since the annihilator of its span is an invariant proper subspace of the simple module $V$.

2. **An affine action.** As $M$ centralizes $L$ and $P$ normalizes it, $L$ is normal in $K=PM$. Since $L<M$, minimal normality gives $L=1$.

   Write $M=\{n_x:x\in V\}$ additively with row coordinates. Each $g\in K$ has a unique expression $g=y n_{a_g}$ with $y\in P$. Define $n_{xD_g}=g^{-1}n_xg$. The right action on the cosets $P n_x$ sends $x$ to $xD_g+a_g$, so

   $$
                    D_{gh}=D_gD_h,\qquad a_{gh}=a_gD_h+a_h .
   $$

   On generators from $\Theta$ the translation is zero. Generators from $R_i$ give their translations directly in $V$.

3. **The mark.** On $\Omega=\mathcal L\times\mathbb F_p$, with forms written as columns, use

   $$
             (\lambda,c)^g=(D_g^{-1}\lambda,\ c+a_gD_g^{-1}\lambda),
             \qquad Z=\mathcal L\times\{0\}.
   $$

   This sends the equation $x\lambda=c$ to its image under the affine action. The identities above give the right action law on the pairs themselves. The set $Z$ is fixed precisely when $a_g$ annihilates all of $\mathcal L$, equivalently $a_g=0$. Thus its stabilizer in $K$ is $P$. The $p|\mathcal L|$ letters have the asserted cost. Apply [reduction](#14_attachments/1_marks::lem::reduction). $\blacksquare$

---

<a id="14_attachments/1_marks::def::letters"></a>`def::letters` << [def::layer](#14_attachments/1_marks::def::layer)

**Definition (Letters at a nonabelian factor).**
For $M=\prod_{i\in I}T_i$ nonabelian, write $r=|I|$ and let $L_i$ be the projection of $L$ to $T_i$. Use a disjoint union $\Omega=\coprod_i\Omega_i$. If $T_i\simeq A_j$ with $j\ge7$, use its $j$ natural letters. In all other cases use the elements of $T_i$. The action between blocks is the one induced by conjugation $x\mapsto g^{-1}xg$ between factors.

---

<a id="14_attachments/1_marks::lem::blocks"></a>`lem::blocks` << [def::letters](#14_attachments/1_marks::def::letters), [def::layer](#14_attachments/1_marks::def::layer), [def::mark](#14_attachments/1_marks::def::mark)

**Lemma (The block action).**
The prescribed $K$-action on $\Omega$ exists and is small. Each factor acts faithfully on its own block alone. The $L_i$ are either all trivial, all full, or all nontrivial and proper.

**Proof.**

The factors are precisely the minimal normal subgroups of $M$ by [compact_product](../2_groups/4_strings.md#2_groups/4_strings::cor::compact_product). Compute them by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations) on $M$. Conjugation by $K$ permutes them transitively since a proper nonempty orbit would give a smaller nontrivial normal subgroup in $M$. The group $P$ is already transitive since $K=PM$ and $M$ fixes the indices. Also $P$ normalizes $L$, proving the assertion about projections.

For the natural blocks use [compact](../2_groups/4_strings.md#2_groups/4_strings::lem::compact). In all other cases enumerate the elements and use the isomorphisms themselves on them. The simple group order and effective letter results of [YCL_4](../references.md#references::ref::YCL_4) bound this computation by $(Q_BN)^{O(1)}$ since each $T_i$ embeds in $S_B$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) and $r\le\log(b!)$. The bijections respect composition, on natural letters by uniqueness and on elements by definition. Inner automorphisms act faithfully since the factors are centerless. Distinct factors commute. $\blacksquare$

---

<a id="14_attachments/1_marks::lem::pairs"></a>`lem::pairs` << [def::layer](#14_attachments/1_marks::def::layer), [def::letters](#14_attachments/1_marks::def::letters), [def::mark](#14_attachments/1_marks::def::mark)

**Lemma (A pair or one ordering).**
If some $L_i$ is nontrivial, then either a $P$-orbit on $\Omega^2$ is moved by $M$, or the blocks are natural alternating blocks and the $P$-orbit of any ordering of one block has size at most $r Q_B^{512}$ and is moved by $M$.

**Proof.**

1. **Full projections.** By [blocks](#14_attachments/1_marks::lem::blocks) they are all full in this case. As $L<M$, the subdirect product description of [YCL_4](../references.md#references::ref::YCL_4) gives distinct factors $T_i,T_j$ on which $L$ projects to the graph of an isomorphism $\phi:T_i\to T_j$. Equivalently two projection kernels coincide. Indeed, if all kernels were distinct then every kernel other than the $i$th would project onto $T_i$ by simplicity. Their intersection would still project onto $T_i$ by taking successive commutators and using perfectness. This would put each whole factor in $L$.

   Let $\bar\phi$ be the induced letter bijection. Take $x\in\Omega_i$ with $y=x^{\bar\phi}$ moved by some $m\in T_j$. If $(x,y)^p=(x,y)^m$ for $p\in P$, then $p$ preserves both blocks and fixes $x$. Since $p$ normalizes $L$, its two factor maps intertwine $\phi$. By compatibility with composition the letter maps intertwine $\bar\phi$, forcing $p$ to fix $y$. This contradiction proves the pair assertion.

2. **Proper nontrivial projections.** Assume every pair orbit is preserved. On an element block choose $x\in L_i$. The image of $(x,x)$ by any element of $T_i$ can be reproduced by an element of $P$ preserving that block. Such an element preserves $L_i$. Thus $L_i$ would be normal in $T_i$, which is impossible.

   On a natural block of size $j\ge7$ the action $F\le S_j$ of its stabilizer in $P$ normalizes $L_i$, viewed on the natural letters. Hence $A_j\not\le F$. Every ordered pair of distinct letters can be moved to any other by $T_i$, so the same holds for $F$ by the pair hypothesis. In particular $F$ is primitive.

   The primitive order alternative of [YCL_4](../references.md#references::ref::YCL_4) gives $\log|F|\le512\log^2 j$. Indeed a product action with at least two coordinates preserves Hamming distances, and an action on $k$-subsets with $2\le k\le v/2$ of $v$ letters preserves intersection sizes. Neither is doubly transitive. The remaining natural case would contain $A_j$.

   An ordering has $|F|$ images in its own block and as many in each of the $r$ blocks. Since $j\le b$, this gives the stated bound. An even permutation outside $F$ moves the ordering outside its $P$-orbit. $\blacksquare$

---

<a id="14_attachments/1_marks::thm::separate"></a>`thm::separate` << [def::mark](#14_attachments/1_marks::def::mark), [def::layer](#14_attachments/1_marks::def::layer), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Small separating marks).**
For any $D\trianglelefteq R\le S_b$ and $D\le\Theta<R$ there is a deterministic construction of a mark in $(Q_B N)^{O(1)}$ bit operations. The action on letters factors through $R/D$.

**Proof.**

Select the factor of [layer](#14_attachments/1_marks::def::layer). For the abelian case use [equations](#14_attachments/1_marks::lem::equations). Otherwise use [blocks](#14_attachments/1_marks::lem::blocks) and test the $P$-orbits of ordered pairs by applying each generator of $M$ to the orbit. If a generator moves one, take that orbit as the mark by [reduction](#14_attachments/1_marks::lem::reduction).

On natural blocks also try one ordering of the first block. Stop the orbit traversal as soon as its size exceeds $rQ_B^{512}$. Test the orbit only when completed within this limit. The tuple length is at most $b$ and the traversal uses [bounded_index](../2_groups/2_quotients.md#2_groups/2_quotients::lem::bounded_index). If neither test supplied a mark, [pairs](#14_attachments/1_marks::lem::pairs) shows that $L=1$, even when the traversal was cut short.

Now $P\to K/M$ is an isomorphism. On two tagged copies of $\Omega$ let $K$ act on the first as before and on the second through $K\to K/M\simeq P$. This second action agrees on $P$ and kills $M$. Mark the ordered pairs consisting of the two copies of the same letter. They are preserved by $P$ and moved by every nonidentity element of $M$. Compute both actions and pull them back by [reduction](#14_attachments/1_marks::lem::reduction). All traversals are bounded by a polynomial in $Q_BN$. $\blacksquare$
