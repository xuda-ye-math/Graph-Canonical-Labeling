---
namespace: 11_bounds/1_local
imports:
  - ../1_model/2_machine.md
  - ../2_groups/1_actions.md
  - ../2_groups/2_quotients.md
  - ../2_groups/3_cosets.md
  - ../2_groups/4_strings.md
  - ../8_restriction/1_blocks.md
  - ../8_restriction/2_search.md
  - ../9_structure/5_propagation.md
  - ../10_abelian/2_projections.md
---

# One localization of a double coset

Each search follows a single chain of quotients. On obtaining a strict restriction, the algorithm restarts on the original list of block bijections. The two chain lengths multiply only once.

<a id="11_bounds/1_local::thm::localization"></a>`thm::localization` << [8_restriction/1_blocks::def::blocks](../8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks), [8_restriction/2_search::def::local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request), [2_groups/3_cosets::def::double](../2_groups/3_cosets.md#2_groups/3_cosets::def::double), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Theorem (Selection relative to one partition).**
For a faithful $H\le S_s$ in $\widehat\Gamma_d$ and a fixed invariant partition, there is a deterministic algorithm for $D(H)$ using at most $(s+d+2)^{O(1)}$ requests for

$$
                    D\big((P\times E)\wr W\big)
$$

with $P,E,W$ as in [local_request](../8_restriction/2_search.md#8_restriction/2_search::def::local_request). In particular $W$ is an actual permutation group in $\widehat\Gamma_d$ on $q\le(d+2)^{O(1)}$ positions. Local work and the length of each request are polynomial in $Q_d N$. After compression of the original group and subgroup lists, they are polynomial in $Q_d(s+2)$. No solver for the requested groups is assumed in these local estimates.

**Proof.**

1. **The request list.** Choose the block permutation by [reset](../8_restriction/1_blocks.md#8_restriction/1_blocks::lem::reset), using $D(P)$ with trivial extra factor and top. Form the table by [block_records](../8_restriction/1_blocks.md#8_restriction/1_blocks::lem::block_records). Each request for $D(L_\alpha^2)$ is a request on a subgroup of $P\times L_\alpha^2$ with trivial top and can be lifted by [pullback](../2_groups/3_cosets.md#2_groups/3_cosets::lem::pullback). This starts the search of [search](../8_restriction/2_search.md#8_restriction/2_search::def::search) on the paired cover. The construction adapts the block comparison principle of [YCL_8](../references.md#references::ref::YCL_8) to a selected projection on a single input.

2. **One descent per visit.** If the table is fixed, return that fact. At $K=1$ use [descent_rule](../8_restriction/2_search.md#8_restriction/2_search::lem::descent_rule). Otherwise compute the solvable radical by [operations](../2_groups/2_quotients.md#2_groups/2_quotients::prop::operations). If trivial use [nonabelian](../9_structure/5_propagation.md#9_structure/5_propagation::prop::nonabelian) and if nontrivial use [abelian](../10_abelian/2_projections.md#10_abelian/2_projections::prop::abelian). Each case produces the required restriction immediately or specifies one nonfixed feature in a strictly smaller quotient. In the latter case return its lifted restriction by [restart](../2_groups/1_actions.md#2_groups/1_actions::lem::restart). This proves correctness by induction on $|K|$. Requests on sections lift by [wreath](../2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) without further selection calls.

3. **Counts.** Put $c=2s\lceil\log(s+2)\rceil$. Since $|\widetilde G|\le |H|^2\le(s!)^2$, there are at most $c+1$ successive visited quotients for a fixed paired cover. Every descent kills a nontrivial normal subgroup. By [block_restart](../8_restriction/1_blocks.md#8_restriction/1_blocks::lem::block_restart) there are at most $c+1$ original table constructions including the last one. Each visit has at most $c$ input rows, since it inherits the preceding set, uses the original blocks or uses at most $\log|K|$ vertices. The two preceding cases thus give $(s+d+2)^{O(1)}$ selection calls in total.

4. **Length.** Re-encode by [alphabet](../8_restriction/2_search.md#8_restriction/2_search::lem::alphabet) at each quotient change and by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation) at each restart. A search on the next quotient receives a table, the original paired cover, its current denominator and the block and row data. It never receives the history of intermediate choices that produced an individual record. Witnesses and subgroup replies are compressed back on the two copies of the original domain as well.

   The vector and table reductions have separate bounds on local work and request count. Their local costs are polynomial in $Q_dN$ and their count parameters are bounded by polynomials in $s+d+2$. Lifting through one section and forming a wreath product add only fixed polynomial overhead. Use [accounts](../1_model/2_machine.md#1_model/2_machine::lem::accounts) on these fixed levels and sum over at most $(c+1)^2$ visits. The original compressed lists have $O((s+2)^3\log(s+2))$ bits and the degree parameter is absorbed by $Q_d$. This proves the two cost estimates. $\blacksquare$

---

<a id="11_bounds/1_local::def::scale"></a>`def::scale` << [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Definition (What is short in a calculation).**
At an entry with size $N$ use $\sigma=(d+2)(1+\log(N+2))$. A number is short if it is at most $\sigma^c$ for a fixed absolute constant $c$. The constant will be chosen uniformly for each stated family of requests. At a faithful recursion node with $s>d$ and compressed lists it is equivalent to use $\sigma_s=(d+2)(1+\log(s+2))$.

---

<a id="11_bounds/1_local::lem::short_cost"></a>`lem::short_cost` << [def::scale](#11_bounds/1_local::def::scale), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size), [2_groups/4_strings::def::string](../2_groups/4_strings.md#2_groups/4_strings::def::string)

**Lemma (Changing local coordinates).**
For $N'\le(Q_d N)^b$ with absolute $b$, a quantity short at $(d,N')$ is short at $(d,N)$. A fixed number of sums, products and fixed powers of short bounds is again short. Selection in any explicit action on a short string domain, including a product of two short letter sets, costs at most $(Q_d N)^{O(1)}$ on data of size at most $N'$.

**Proof.**

Use

$$
               1+\log(N'+2)=O_b(1+r_d^2+\log(N+2)).
$$

The right side is at most a fixed power of $\sigma$. The arithmetic claims follow by adding or multiplying fixed exponents. Now use [short](../2_groups/4_strings.md#2_groups/4_strings::thm::short) with the original bound for the domain size and the polynomial bound on $N'$. This argument is for a fixed number of changes of scale. Longer chains use fresh size bounds from their original domains. $\blacksquare$
