---
namespace: 11_bounds/5_selection
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../2_groups/4_strings.md
  - ../4_tables/1_records.md
  - ../4_tables/6_general.md
  - ../7_vectors/6_affine.md
  - 3_small.md
  - 4_cuts.md
---

# Solving the recurrence

The outer recursion has a faithful permutation domain. The parameter cost belongs to individual nodes. Only the number of smaller requests can multiply along a path.

<a id="11_bounds/5_selection::thm::faithful"></a>`thm::faithful` << [11_bounds/4_cuts::def::faithful_request](4_cuts.md#11_bounds/4_cuts::def::faithful_request), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Double coset selection on faithful domains).**
For every $d\ge5$ and every $H\le S_s$ in $\widehat\Gamma_d$, the task $D(H)$ has a deterministic algorithm of bit cost

$$
                       (Q_dN)^{O(1)}.
$$

The choice is constant on each double coset for fixed $H,A,B$ on the ordered domain, independently of their generating lists.

**Proof.**

1. **Program.** Compress the data by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). If $s\le d$ solve directly on the graph of the permutation by [graphs](../2_groups/4_strings.md#2_groups/4_strings::lem::graphs) and [short](../2_groups/4_strings.md#2_groups/4_strings::thm::short). This includes the trivial groups on zero and one points. Otherwise use [proposals](4_cuts.md#11_bounds/4_cuts::lem::proposals). For this local reduction install a selection rule with the parent degree $s$ and parameter $d$ as fixed data. Every proposal of a given degree $v$ at this parent uses the same dispatch. Recurse if and only if

   $$
                              v^4\le s^3 .
   $$

   In the other case solve that proposed request directly by the same graph procedure. This is a uniform integer decision that uses no unknown constant. Two different parent degrees may use different canonical rules on the same proposal. For each fixed parent the rule is common to the whole orbit being compared. Only actual recursive calls use the child program, whose own fixed data then omit the parent degree.

2. **Correctness.** A recursive step has $v<s$. By induction it installs a canonical selection for every fixed faithful request of smaller degree. The other calls have fixed rules for their displayed domains and group data. All representations used to define subsequent actions are recomputed from the fixed groups and the chosen targets. The lifting and fiber rules in [proposals](4_cuts.md#11_bounds/4_cuts::lem::proposals) then give a canonical image of the original member. In particular no guessed isomorphism or choice of transporter is used to distinguish inputs in a common orbit.

3. **Direct cases.** When the integer test fails, the degree estimate in [proposals](4_cuts.md#11_bounds/4_cuts::lem::proposals) gives

   $$
           s^{1/4} < (d+2)^{C_1}(1+\log(s+2))^{C_1}.
   $$

   There is an absolute $c_1$ with $(1+\log(s+2))^{C_1}\le c_1s^{1/8}$ for $s\ge1$. Hence $s^{1/8}< c_1(d+2)^{C_1}$ and $s\le (d+2)^{O(1)}$. The same degree estimate makes $v$ polynomial in $d+2$ as well. Thus all directly solved pair domains are short. Their number is polynomial in $s+2$ and all their costs are local.

4. **The recurrence.** Write $T_d(s)$ for the maximum cost of the compressed program over faithful degrees at most $s$ with parameter $d$. Pass only the list data of [faithful_request](4_cuts.md#11_bounds/4_cuts::def::faithful_request) to a child. The cost of processing its answer and using the caller's projection maps belongs to the caller. For an absolute integer $c>0$ and $s>d$,

   $$
          T_d(s)\le Q_d^c(s+2)^c+
                  (s+2)^c T_d\big(\lfloor s^{3/4}\rfloor\big).
   $$

   For $s\le d$ the first term alone suffices after increasing $c$. The count term has no factor $Q_d$ because both localizations count only the requests at the next faithful degree.

5. **Summing actual visits.** If successive degrees along a path are $s_0,s_1,\ldots$, each internal degree exceeds $d\ge5$ and $\log s_{i+1}\le(3/4)\log s_i$ for a positive next degree. Thus

   $$
      \sum_{\text{internal }i}\log s_i\le4\log s_0,\qquad
      \sum_{\text{internal }i}\log(s_i+2)\le8\log s_0
   $$

   whenever the root is internal. Its path depth is $O(1+\log(1+\log(s_0+2)))$. With equal shares at each split, [paths](../1_model/2_machine.md#1_model/2_machine::lem::paths) bounds the total number of vertices by $(s_0+2)^{O(1)}$. Sum the local costs bounded by $Q_d^c(s_0+2)^c$ at each vertex. This gives $Q_d^{O(1)}(s_0+2)^{O(1)}$ in total. Uncompressed inputs add only polynomial preprocessing. The closed calculation obeys the bit convention by [execution](../1_model/2_machine.md#1_model/2_machine::lem::execution). $\blacksquare$

---

<a id="11_bounds/5_selection::thm::strings"></a>`thm::strings` << [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Canonical strings under an explicit action).**
For every explicit permutation quotient $J\in\widehat\Gamma_d$ acting on a finite set $\Omega$, a string with fixed color names has a deterministic canonical image, a witness and the entire target stabilizer on the original cover in time $(Q_dN)^{O(1)}$. There is no faithfulness assumption on the action on $\Omega$.

**Proof.**

First use a faithful permutation group $H\le S_s$ as ambient group, with any supplied action on the rows. Regard the string as a table with one fixed-color record per row and apply [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables). The requests have the form $D(H\wr W)$ with $q\le(d+2)^{O(1)}$ positions. By [product](../2_groups/3_cosets.md#2_groups/3_cosets::def::product) the marked model has faithful degree $q(s+1)$ and by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure) it belongs to the class. Use [faithful](#11_bounds/5_selection::thm::faithful) on this group. The number of requests is polynomial in $d+|\Omega|+2$, and each has input size polynomial in $Q_dN$. A fixed substitution by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) gives the asserted cost and the table procedure supplies the full answer.

For general $J$ pass to the actual image $H\le\operatorname{Sym}(\Omega)$ by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). This is a faithful permutation group in the class and its orbits on strings coincide with those of $J$. Use its canonical choice on the ordered $\Omega$, lift a witness and take the full preimage of the stabilizer. This recovers in particular the kernel on $\Omega$. The empty string has the original group as its stabilizer. $\blacksquare$

---

<a id="11_bounds/5_selection::cor::quotient"></a>`cor::quotient` << [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Double cosets in an arbitrary permutation quotient).**
Let $J=L/R\in\widehat\Gamma_d$ be an explicit permutation quotient, with no restriction on the composition factors of $L$. Then $D(J)$ has a deterministic algorithm of cost $(Q_dN)^{O(1)}$. It also returns a transporter and the full subgroup stabilizing the target in any specified subgroup of pairs for which the corresponding orbit is being selected.

**Proof.**

For a cover of degree $a$ take $h,k\le\log(a!)$ in [small_order](3_small.md#11_bounds/3_small::thm::small_order). Use [strings](#11_bounds/5_selection::thm::strings) for all its binary requests. Their individual lengths and their number give the bound by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). For $D(J)$ take the product of the two subgroups. $\blacksquare$

---

<a id="11_bounds/5_selection::cor::full_actions"></a>`cor::full_actions` << [4_tables/1_records::def::table](../4_tables/1_records.md#4_tables/1_records::def::table), [7_vectors/6_affine::def::affine_input](../7_vectors/6_affine.md#7_vectors/6_affine::def::affine_input), [7_vectors/6_affine::def::source](../7_vectors/6_affine.md#7_vectors/6_affine::def::source), [2_groups/1_actions::def::image](../2_groups/1_actions.md#2_groups/1_actions::def::image), [2_groups/2_quotients::def::section](../2_groups/2_quotients.md#2_groups/2_quotients::def::section), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Corollary (Canonical tables and affine points).**
The full answer for [tables](../4_tables/6_general.md#4_tables/6_general::thm::tables) takes deterministic time $(Q_d N)^{O(1)}$. For the points of [affine](../7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) it takes $(Q_dNL)^{O(1)}$ time with the same choices of $L$.

**Proof.**

All the requested groups belong to $\widehat\Gamma_d$ by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath). Apply [quotient](#11_bounds/5_selection::cor::quotient) to their double cosets. Both reductions use polynomially many requests in $N$, each of size polynomial in $Q_dN$. Add the local costs by [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts). $\blacksquare$
