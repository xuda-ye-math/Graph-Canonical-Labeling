---
namespace: 4_tables/2_wreath
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../2_groups/4_strings.md
  - 1_records.md
---

# The short wreath product

The top degree of a wreath request will be polynomial in $d$. The main point is to fix their types before constructing its left subgroup. Throughout, $d\ge5$, with $Q_d$ and $N$ as in [size](../1_model/2_machine.md#1_model/2_machine::def::size).

<a id="4_tables/2_wreath::def::short_request"></a>`def::short_request` << [1_model/2_machine::def::request](../1_model/2_machine.md#1_model/2_machine::def::request), [2_groups/3_cosets::def::product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Definition (Allowed request).**
Fix the ambient group $H\in\widehat\Gamma_d$ given by an explicit permutation quotient. A request asks for a canonical **member** of a double coset in

$$
         H\wr W,\qquad W\le S_q,\qquad W\in\widehat\Gamma_d,
         \qquad 1\le q\le (d+2)^c
$$

for a fixed absolute integer $c\ge1$. For each such group and pair of subgroups use a fixed selection rule as in [double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double). It need not give any factors of the chosen member. Count requests separately from local bit work. A local polynomial bound here means $(Q_d N)^{O(1)}$. In particular $q=1$ gives a request in $H$ itself.

Use the wreath product coordinates of [product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product). The multiplication in order of application is

$$
        (u,\pi)(v,\sigma)=\bigl((u_i v_{i^\pi})_i,\pi\sigma\bigr).
$$

For $H=Y/D$, realize the group on $q$ copies of the fixed cover, with an extra marker at each position to display the top action. The quotient is $(Y\wr W)/D^q$. The wreath product belongs to $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). No bound on the factors of $Y$ is needed.

---

<a id="4_tables/2_wreath::lem::one"></a>`lem::one` << [def::short_request](#4_tables/2_wreath::def::short_request), [4_tables/1_records::def::operations](1_records.md#4_tables/1_records::def::operations)

**Lemma (One record in the ambient group).**
The operation on one record takes one allowed request and local polynomial work. For any $s$ records at fixed ordered positions, the joint operation takes at most $s$ requests and a local polynomial amount of work in their explicit input size.

**Proof.**

Use the case $q=1$ and [ordered](1_records.md#4_tables/1_records::lem::ordered). Its intersection is internal to the actual quotient $H$, so [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) applies after the target is known. At each step retain a subgroup in the original quotient, compressed by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). No call is made on a group enlarged by a previous answer. $\blacksquare$

---

<a id="4_tables/2_wreath::lem::short_table"></a>`lem::short_table` << [def::short_request](#4_tables/2_wreath::def::short_request), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (One request on a short table).**
Let $G\le H$ act on $q$ rows, $1\le q\le(d+2)^c$, with one record per row. The canonical image and full transporter of the table require only one allowed request, together with local polynomial work. Its top group is an actual image of a subgroup of $G$.

**Proof.**

Sort the distinct types and successively canonicalize their binary indicator strings under the actual row action by [short](../2_groups/4_strings.md#2_groups/4_strings::thm::short). There are at most $q$ such strings. Move the whole table at each step and retain the full inverse image of the new stabilizer, including the row kernel. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber), a witness $p\in G$ for this procedure leaves as residual group the stabilizer $B\le G$ of the chosen type string. The type string and $B$ are the same on equivalent inputs, and the moved tables are in one $B$-orbit.

Write the moved records as $(\tau_i,U_i a_i)$, where $U_i=U_{\tau_i}$. Put $\sigma_b$ equal to the row permutation of $b$ and $W=\{\sigma_b:b\in B\}$. Every $\pi\in W$ satisfies $U_i=U_{i^\pi}$. In $H\wr W$ put

$$
 \begin{aligned}
       A&=\Bigl(\prod_i U_i\Bigr)\rtimes W,
       & x&=((a_i)_i,1),\\
       \psi(b)&=((b)_i,\sigma_b),
       & R&=\psi(B).
 \end{aligned}
$$

The map $\psi$ is an injective homomorphism since $q>0$. Use the individual base generators and pure top permutations to generate $A$, and the images of the generators of $B$ to generate $R$. For $H=Y/D$, include $D^q$ in both subgroup preimages on the cover. The group $W$ is in $\widehat\Gamma_d$ by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure), even if $q>d$. It is given by generators throughout.

Decode $z=(v,\delta)$ by placing $U_i v_i$ at row $i^\delta$ with that row's prescribed type. In the double coset,

$$
          z=(u,\pi)x\psi(b)
            =\bigl((u_i a_{i^\pi}b)_i,\pi\sigma_b\bigr),
$$

so the record placed at $i^\delta=(i^\pi)^{\sigma_b}$ is exactly the record from $i^\pi$ acted on by $b$. The same $b$ works in every row. More generally $z'=(v',\delta')$ decodes to the same table as $z$ precisely when

$$
       v'_i\bigl(v_{i^{\delta'\delta^{-1}}}\bigr)^{-1}\in U_i
          \quad\text{for all }i,
       \qquad\text{equivalently}\qquad z'z^{-1}\in A .
$$

Indeed the row filled from $i$ by $z'$ is filled from $i^{\delta'\delta^{-1}}$ by $z$, and the two subgroups coincide. The formula for multiplication identifies these tests with membership in $A$.

It follows that any identity-top encoding $x'$ for the table moved by $b$ lies in $Ax\psi(b)$. This includes arbitrary changes of the coset representatives. Thus $AxR$ is identical for all choices in the same orbit, including the choice of $p$. Request a canonical $z\in AxR$ and decode it. The exact transporter from the **original** table is

$$
                       p\,\psi^{-1}(R\cap x^{-1}Az).
$$

In fact $b$ succeeds on the moved table precisely when $x\psi(b)\in Az$. The intersection is internal to $H\wr W$, since $x^{-1}Az=(x^{-1}Ax)x^{-1}z$. Apply [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) and read $\psi^{-1}$ on its image from any base coordinate. This costs local polynomial time on the displayed cover. The result is again a coset in $G$. $\blacksquare$

---

<a id="4_tables/2_wreath::lem::listed_rows"></a>`lem::listed_rows` << [def::short_request](#4_tables/2_wreath::def::short_request), [4_tables/1_records::def::table](1_records.md#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (An enumerable row image).**
For any number $q$ of rows with one record each, if the actual row image has order $h$, at most $hq$ requests in $H$ and $h^{O(1)}$ times local polynomial work suffice. The same reduction to an operation on one record works without a composition factor bound when that operation is supplied directly.

**Proof.**

Compute the pointwise row kernel $K$ and list the row permutations, with one lift $r$ per permutation. The cosets $rK$ partition the acting group. Move the table by $r$ and use [ordered](1_records.md#4_tables/1_records::lem::ordered) on the resulting list in row order, under $K$. Use [branches](../2_groups/1_actions.md#2_groups/1_actions::lem::branches) to take the least candidate and all its realizing maps. Under the composition factor bound use [one](#4_tables/2_wreath::lem::one) for each entry. Only pointwise stabilizers, traversal, compression and the indicated record operations are needed. For $q=0$ the unique candidate is empty. $\blacksquare$

---

<a id="4_tables/2_wreath::prop::fixed"></a>`prop::fixed` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Direct calculation on ordered small domains).**
Let $Y\le\prod_{i=1}^s A_i$ be given faithfully on ordered coordinates, with $A_i\le S_{a_i}$ and

$$
                    a_i\le\bigl((d+2)(1+\log(N+2))\bigr)^c
$$

for some fixed $c$. For $H=Y/D$ and $P\le H^2$, the action $x\mapsto l^{-1}xr$ of $(l,r)\in P$ admits canonical images and full transporters in $(Q_dN)^{O(1)}$ time, with no requests and no restriction on composition factors.

**Proof.**

Use [lift_pairs](1_records.md#4_tables/1_records::lem::lift_pairs) to work on $Y$ under the complete preimage of $P$. At coordinate $i$, represent the current permutation $x_i$ by the indicator of its graph

$$
                    \{(u,u^{x_i}):1\le u\le a_i\}.
$$

Act on the two columns by $l_i$ and $r_i$. This sends the graph to the graph of $l_i^{-1}x_i r_i$. Canonicalize this string by [short](../2_groups/4_strings.md#2_groups/4_strings::thm::short) on the actual image of the current subgroup of pairs on the $a_i^2$ points. Lift a witness, apply it to **all** coordinates, and replace the subgroup by the full preimage of the target stabilizer. This works for arbitrary correlations between coordinates. Empty coordinates impose no condition.

By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber), after any prefix the remaining choices form one orbit under the retained subgroup. At the end the graphs determine a unique element of $Y$ by faithfulness. The product of the lifts followed by the last subgroup gives its full transporter, which projects as claimed. The cost holds because

$$
   \log^2(a_i^2+2)=O_c\bigl(\log^2(d+2)+\log^2(2+\log(N+2))\bigr)
                 =O_c\bigl(\log^2(d+2)+\log(N+2)\bigr),
$$

and the number of explicit coordinates is at most $N$. Compress every subgroup on the same two copies of the cover by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The empty product gives the trivial group. $\blacksquare$

---

<a id="4_tables/2_wreath::cor::small_images"></a>`cor::small_images` << [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Fixed coordinates with enumerable images).**
Let a presented group $P$ act on objects with an explicit ordered list of equivariant coordinates. Suppose the coordinates together distinguish the objects. For every coordinate assume its action factors through an explicit group of order at most $M$, with multiplication, evaluation, equality and comparison of coordinate values in time polynomial in $MN$. Assume also that a witness can be applied to the original object in this bound and that the ordered list is included in $N$. Then a canonical image and full transporter can be computed in $(MN)^{O(1)}$ time. In particular this covers listed images of linear or affine transformations.

**Proof.**

At a coordinate enumerate the image of the **current subgroup** by traversing with its generator images. Store a lift of each element by multiplying the successive generators on the cover. Choose the least image of the current value and one lift realizing it.

The residual subgroup is generated by the kernel and lifts of generators for the image stabilizer of the chosen value. To compute the kernel, let the image group act faithfully by right multiplication on its own list. Use this permutation presentation with [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation).

Move the original object by the chosen lift and proceed in the full target stabilizer. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber) the final image and full transporter are exact because the coordinates jointly distinguish objects. Each image list has at most $M$ elements, every subgroup is compressed on the original cover and the list of coordinates is explicit. If the coordinates distinguish only a given equivariant quotient, the argument applies to that quotient. $\blacksquare$
