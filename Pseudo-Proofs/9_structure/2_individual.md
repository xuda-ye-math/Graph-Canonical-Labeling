---
namespace: 9_structure/2_individual
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../4_tables/1_records.md
  - ../4_tables/6_general.md
  - ../8_restriction/2_search.md
  - 1_factors.md
---

# Testing one vertex at a time

The centralizer of one vertex is normal in its stabilizer. To work there, records originally written in the whole group must be translated to genuine quotient records in the stabilizer.

<a id="9_structure/2_individual::def::individual"></a>`def::individual` << [9_structure/1_factors::def::layer](1_factors.md#9_structure/1_factors::def::layer), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search)

**Definition (The individual tables).**
First project the current table $X$ row by row modulo $S$ as in [projection](../8_restriction/2_search.md#8_restriction/2_search::lem::projection). If $X/S$ moves we use that descent and stop the present computation. Assume in this file that $X/S$ is fixed. At each $D\in\mathcal D$ take the named object $Y_D$ consisting of $D$ and the ordered table whose row $i$ is the independent $C_D$-orbit

$$
                (\tau_i,U_{\tau_i}a_i C_D).
$$

The set notation denotes all underlying record cosets in this orbit. Put $Y=(Y_D)_{D\in\mathcal D}$. The indices $i$ inside each table move by the original row action. The vertex names move by conjugation. These data are equivariant since $C_D^g=C_{D^g}$.

---

<a id="9_structure/2_individual::lem::coset_chart"></a>`lem::coset_chart` << [def::individual](#9_structure/2_individual::def::individual), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Writing records in a vertex stabilizer).**
Fix a reference vertex $D$ and write $J=G_D$, $C=C_D$. The content of $Y_D$ can be written losslessly and equivariantly as a table in $J/C$, at cost polynomial in $Q_dN$.

**Proof.**

The subgroup $C$ is normal in $J$ and fixes every row index. List the at most $|\mathcal D|$ left cosets $qJ$ in $G$, using fixed representatives and ordering by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). Given an original record $(\tau,Ua)$ with $U=U_\tau$, take the least such $q$ with $a\in UqJ$. This depends only on $UaJ$.

Find a representation $a=u q h$ with $u\in U$, $h\in J$ by intersecting $Ua$ with $qJ$ via [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport).

Give the new record type $(\tau,q)$ and content

$$
        \left((J\cap q^{-1}Uq)C/C\right)\bar h .
$$

Changing the representation of $a$ changes $h$ only by left multiplication by $J\cap q^{-1}Uq$. At a common type, equality of two new cosets says exactly that $h'$ belongs to $(J\cap q^{-1}Uq)hC$, since $C$ is normal in $J$. This is equivalent to $Uqh'C=UqhC$. Conversely the latter equality already forces the same $UqJ$ and hence the same choice of $q$ for the same $\tau$.

Right multiplication by $J$ updates the displayed coset in $J/C$. Thus it is an exact record of the orbit set. Compute its subgroup by intersection in $G$ and take the product with the normal $C$ in $J$. All the stated calculations fit [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) and [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). $\blacksquare$

---

<a id="9_structure/2_individual::lem::individual_records"></a>`lem::individual_records` << [def::individual](#9_structure/2_individual::def::individual), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (Compressing a vertex object).**
The tuple $Y$ can be represented as a table in $G$ with one record for each vertex. The row action factors through $P_0$. Its construction uses at most $|\mathcal D|(|I|+d+2)^{O(1)}$ permitted local requests and other work polynomial in $Q_dN$.

**Proof.**

For a vertex orbit move the named object to a fixed reference vertex by any transporter. Write the resulting table by [coset_chart](#9_structure/2_individual::lem::coset_chart) and apply [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) to it in $G_D/C_D$ at this reference. By [factor_action](1_factors.md#9_structure/1_factors::lem::factor_action) and [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) all the requests fit [local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request). Lift the chosen map and the full target stabilizer to $G_D$, retaining $C_D$. A named stabilizer in $G$ at this reference is contained in $G_D$, so this is the full answer for the named object.

Use [records](../2_groups/1_actions.md#2_groups/1_actions::lem::records) for its record in $G$. The whole procedure is independent of the pretransport within a fixed named orbit and records exactly the correct updates. By [vertices](1_factors.md#9_structure/1_factors::lem::vertices) the vertex action factors through $P_0$. One table calculation per vertex with $|I|$ rows gives the claimed count. $\blacksquare$

---

<a id="9_structure/2_individual::lem::individual_choice"></a>`lem::individual_choice` << [def::individual](#9_structure/2_individual::def::individual), [8_restriction/2_search::def::search](../8_restriction/2_search.md#8_restriction/2_search::def::search), [2_groups/1_actions::def::restriction](../2_groups/1_actions.md#2_groups/1_actions::def::restriction), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (When individual tests move).**
Assume $Y$ moves. The current search needs at most one descent after forming its records. When $Y/S$ is fixed it needs no descent and no additional selection requests.

**Proof.**

For moving $Y/S$ use [descent_rule](../8_restriction/2_search.md#8_restriction/2_search::lem::descent_rule) and return the lifted restriction. Suppose instead $Y/S$ is fixed. At vertex $D$ every factor $E\in\mathcal D$ distinct from $D$ lies in $C_D$, so it fixes the row content. Also $S$ fixes all vertex names. Thus the action on the $D$-row depends only on its $D$-coordinate. Independent $S$-movements of the rows can be made by a single product of these coordinates. In particular $Y^G=Y^S$ by [projection](../8_restriction/2_search.md#8_restriction/2_search::lem::projection).

For the encoded row $U v$ choose a fixed $a\in U v S=U S v$, for example the image of its least lifted permutation. This choice uses only the fixed projected row. Solve for $s\in S\cap v^{-1}Ua$ by [transport](../2_groups/2_quotients.md#2_groups/2_quotients::prop::transport). It exists by construction. Retain only its $D$-coordinate. The direct product projection can be evaluated by evaluating a straight-line program for $s$ in the union of factor generators, replacing generators outside $D$ by the identity, using [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The resulting product over the vertices moves every row to its prescribed $Ua$.

The prescribed records give an actual table in the orbit and depend only on the fixed projected rows. Return the resulting restriction by [target](../8_restriction/2_search.md#8_restriction/2_search::lem::target) for $Y$ in the whole $G$. No further double coset selection was used. $\blacksquare$
