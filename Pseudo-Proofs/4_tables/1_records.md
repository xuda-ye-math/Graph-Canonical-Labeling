---
namespace: 4_tables/1_records
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
---

# Coset records and tables

Use right actions throughout. A record will describe a particular object by giving a fixed representative of its orbit and **all** maps back from that representative. An already encoded block can then be moved by multiplying one coset.

<a id="4_tables/1_records::def::table"></a>`def::table` << [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section)

**Definition (Table with a specified row action).**
Fix an explicit permutation quotient $H$, an actual subgroup $G\le H$ and an explicit action of $G$ on an ordered set $\Omega$ of $m$ rows. The order gives coordinates and need not be preserved. The action may have a kernel. Each type $\tau$ has an ordered encoding specifying a subgroup $U_\tau\le H$. A record of this type consists of the type and a right coset $U_\tau a$, with $a\in H$. A table $X$ has one record at each row. Its action is

$$
 X_i=(\tau_i,U_{\tau_i}a_i)
 \quad\Longrightarrow\quad
 (X^g)_{i^g}=(\tau_i,U_{\tau_i}a_i g)
 \qquad (g\in G).
$$

There is no requirement that $U_\tau\le G$. A fixed color is a type with subgroup $H$. A row may also carry an ordered tuple of records, all multiplied by the same element. Tuple lengths are part of the data and move with the row.

We seek a canonical image<sup>[image](../2_groups/1_actions.md#2_groups/1_actions::def::image)</sup> $Z$ and the full transporter

$$
       T_G(X,Z)=\{g\in G:X^g=Z\}=bG_Z=G_X b
$$

given by a witness $b$ and generators for the stabilizer, with the other stabilizer obtained by conjugation. The empty table has transporter $G$. The fixed data include the ordered cover, group maps, row action and conventions for encoding data. The list of records is the variable input. A coset denotes a set, independent of the supplied representative or generators.

---

<a id="4_tables/1_records::def::operations"></a>`def::operations` << [def::table](#4_tables/1_records::def::table), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Definition (Operation on one record).**
For every $B\le H$, $U\le H$ and $a\in H$, the operation chooses a right coset $Uc$ in $(Ua)^B$, constant on this orbit for the fixed groups. It also gives all $b\in B$ with $Uab=Uc$. In a reduction, each use of this operation will be counted. Its choice can be based on a fixed double coset procedure $D(H)$<sup>[double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)</sup> together with a separate intersection calculation.

---

<a id="4_tables/1_records::lem::ordered"></a>`lem::ordered` << [def::operations](#4_tables/1_records::def::operations), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Lemma (Fixed order and joint constraints).**
The operation on one record takes one request for a canonical member of $UaB$ and one internal coset intersection. For a fixed ordered tuple of $s$ records under a single allowed subgroup $B$, at most $s$ such operations give its canonical image and full transporter. The remaining group calculations use only presentations, multiplication and transport of subgroups.

**Proof.**

A canonical member $c\in UaB$ determines the required $Uc$, and

$$
   T_B(Ua,Uc)=B\cap a^{-1}Uc
             =B\cap (a^{-1}Ua)a^{-1}c.
$$

If $b$ is one member, the set is $b(B\cap c^{-1}Uc)$. The intersection therefore gives the witness and the whole target stabilizer.

For a tuple, apply this rule to the first record. Move the entire tuple by the witness and retain the full stabilizer of the first target. Continue in this subgroup, in the given order. By [fiber](../2_groups/1_actions.md#2_groups/1_actions::lem::fiber), at each stage the remaining possibilities form precisely the orbit of the moved tuple in the current group. The group at the end fixes all the chosen records, and the product of the witnesses followed by that group gives the full transporter. For $s=0$ use the identity and $B$. $\blacksquare$

---

<a id="4_tables/1_records::lem::encode"></a>`lem::encode` << [def::table](#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Encoding a movable object).**
Let $P\le H$ act on objects equipped with a deterministic equality test and ordering. Suppose that for an object $w$ we have its canonical image $z=w^b$ and the full transporter in $P$. There is a lossless record for $w$ which transforms by right multiplication by $P$. In particular, the object can include its row name or its block name. An ordered tuple can be encoded using the operations of [ordered](#4_tables/1_records::lem::ordered).

**Proof.**

Set $U=P_z$ and use

$$
                  \bigl(\operatorname{code}(z,U),\,U b^{-1}\bigr).
$$

Here and below, fixed coordinates identifying the kind of object and its action are understood in the type. The coset is precisely the set of maps from $z$ back to $w$. Any member reconstructs $w$. For $p\in P$, if $(w^p)^{b'}=z$, then $b^{-1}p b'\in U$ and $U(b')^{-1}=U b^{-1}p$. This is the record construction of [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records).

For an object with a name in an explicit $P$-set, first move that name to a fixed reference in its orbit. Compute the canonical content there under the reference stabilizer. Any two preliminary maps differ on the right by this stabilizer. Including the reference name in $z$ makes the stabilizer just computed the full stabilizer in $P$ of the named target. The preliminary map followed by the content witness gives $b$. For a tuple one may also omit the name and apply [ordered](#4_tables/1_records::lem::ordered) directly under $P$.

Consequently, for an equivariant list or family of these encodings, any map between encoded objects works on the originals, and every map between the originals works on the encodings. For a canonical encoded target, apply any returned witness to the input itself to read the unique decoded target. All the returned maps survive. The calculation begins with actual canonical objects. Knowing only how an object maps to itself would, for instance, give the same information for two different fixed colors. $\blacksquare$

---

<a id="4_tables/1_records::lem::reset"></a>`lem::reset` << [def::table](#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (A common subgroup marker).**
Let $L\le P\le H$. Suppose objects $X$ with an $L$-action have an injective $L$-equivariant encoding $e(X)$ into a nonempty table on which $P$ acts. The encoding includes a distinguished additional record with coset $L$ at every row. The marker may travel with the other records as part of a tuple. Given a canonical image $Y$ of $e(X)$ under $P$ and the full transporter $T$, one can recover a canonical image of $X$ under $L$ with its full transporter, using no further canonicalization.

**Proof.**

Every marker in $Y$ has the same coset $Lh$ for any $h\in T$. Choose $r\in Lh$ deterministically from the coset on the fixed cover by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Then $h r^{-1}\in L$, so $Y^{r^{-1}}=e(X^{h r^{-1}})$ lies in the image of $e$. Decode it to obtain $Z$. For two $L$-equivalent inputs the extended tables are $P$-equivalent, and hence both $Y$ and the choice of $r$ agree.

The exact answer is

$$
                        T_L(X,Z)=T r^{-1}.
$$

Every element on the right belongs to $L$ by the marker and sends $X$ to $Z$ by injectivity. If $g\in L$ sends $X$ to $Z$, then $e(X)^{gr}=e(Z)^r=Y$, so $gr\in T$. This also shows why the table need only decode on its $L$-orbit after the common correction. If the tuple rows were compressed, use [encode](#4_tables/1_records::lem::encode) to recover the marked target before reading $Lh$. $\blacksquare$

---

<a id="4_tables/1_records::lem::layers"></a>`lem::layers` << [def::operations](#4_tables/1_records::def::operations), [def::table](#4_tables/1_records::def::table), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image)

**Lemma (Combining blocks in a fixed forest).**
Suppose $G$ acts explicitly on a fixed rooted forest, preserving the parent relation and fixing each root. Its leaves are the rows of a table. A node carries the restriction to its descendant leaves. Fix a reference node in each orbit.

Suppose one can canonicalize a record at a reference leaf and a table of child records at an internal reference, in each case under the full stabilizer of the reference and with all transporters. One application per node and at most one operation on a single record per root suffice for the original problem.

**Proof.**

Proceed from leaves to roots. For each node move it to its reference, transporting the data with it. At a leaf use the given operation. At an internal node the children already have records for their named objects under $G$. Move these records with the preliminary map, including the child names. The stabilizer of the reference node permutes its children and acts on their records by common right multiplication, exactly as in [table](#4_tables/1_records::def::table).

By [encode](#4_tables/1_records::lem::encode), the child table determines the original data on every child. Since the children partition the descendant leaves, a witness for the canonical child table also gives a canonical restriction with its full stabilizer at the reference. Encode this **named restriction** by [encode](#4_tables/1_records::lem::encode) for use at the next level. The computation moves the existing child records without recomputing their contents.

The root records in a fixed order determine the whole table. Use [ordered](#4_tables/1_records::lem::ordered) to impose one group element on them all. Injectivity and equivariance give exactly the full transporter claimed. If the forest has no roots, return the empty table and $G$. $\blacksquare$

---

<a id="4_tables/1_records::lem::dictionaries"></a>`lem::dictionaries` << [def::table](#4_tables/1_records::def::table), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Representation at a procedure boundary).**
In the record constructions above one can compare targets, distinguish types and return stabilizers without expanding a term for the entire recursive computation. More precisely, if a procedure has an input array using a fixed type dictionary, an intermediate type for a subarray can be stored using a name, a moved copy of that subarray in the entrance dictionary and a compressed subgroup. This costs a fixed polynomial in the explicit array length with type indices, the name length and the cover degree. The original dictionary itself is stored once.

**Proof.**

Use full preimages on the original ordered cover and the normalized representations of [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) for subgroups and cosets. At the entrance to any procedure, sort the distinct types in its data by their encodings and assign consecutive indices with an inverse dictionary. Under right translation the occurring types are merely permuted among the entries. Corresponding calls on equivalent inputs thus have identical entrance dictionaries.

When a call returns a witness, apply it directly to the data retained by its caller. The resulting target in the caller's coordinates is independent of the witness. For each node of a common layer, use the moved restriction of the entrance array, as in [layers](#4_tables/1_records::lem::layers), in the type of [encode](#4_tables/1_records::lem::encode). It has at most the size of that array in entries. Each entry needs only an entrance type index and a coset in the original group. Encode that type once.

Sort the full types for the whole layer and pass only indices and subgroups to the next calculation. This also applies to ordered records of bounded length. Before comparing targets reconstruct them in a **common** dictionary. A number local to one recursive call has no meaning in another call.

The parent retains the inverse table of indices assigned to a child. On return no descendant dictionary is needed to write the target. For an unordered array, sort the actual names and records on return. This implements equality, ordering and decoding by a polynomial number of comparisons and group operations on the indicated data. Acting on current generators and compressing them back to the original cover prevents growth of words from successive witnesses. The bound uses the explicit size convention of [size](../1_model/2_machine.md#1_model/2_machine::def::size). $\blacksquare$

---

<a id="4_tables/1_records::lem::lift_pairs"></a>`lem::lift_pairs` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double)

**Lemma (Correlated pairs through a quotient).**
Suppose $\eta:Y\twoheadrightarrow H$ is the given quotient map and $P\le H^2$ acts by $x\mapsto a^{-1}xb$ for $(a,b)\in P$. Take the full preimage $\widetilde P$ under $\eta\times\eta$. Canonicalizing any lift of $x$ under $\widetilde P$ and projecting the result gives a canonical member of its $P$-orbit. The projection of the full transporter to the chosen lift target is the full transporter in $P$.

**Proof.**

Write $D=\ker\eta$. The group $\widetilde P$ contains $D\times D$. Right multiplication by the second copy of $D$ gives every lift of the same element, so equivalent inputs give exactly the same lifted orbit. If a pair sends $x$ to the projection of a chosen target $z\in Y$, a lift of that pair sends the lifted input to $zn$ for some $n\in D$. Follow this by $(1,n^{-1})$. The resulting pair still projects to the prescribed pair and now hits $z$. This proves both directions of the transporter assertion. The calculation of the preimage uses lifts of the pair generators and generators of both kernel copies. $\blacksquare$
