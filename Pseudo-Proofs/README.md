# Graph Canonical Labeling with an Excluded Topological Minor is FPT

Given **one** finite simple undirected graph $G$ on $n$ vertices, choose a labeled copy $C(G)$, an isomorphism $\lambda_G:G\to C(G)$ and generators of the full automorphism group of $G$. [Theorem 2](15_topological/4_main.md#15_topological/4_main::thm::topological) gives a deterministic algorithm whose worst-case bit cost on graphs containing no subdivision of $K_h$ is

$$
                        h^{O(\log h)}n^{O(1)}
                        \qquad(n\ge2,\ h\ge3).
$$

The copy is on $[n]=\{0,\ldots,n-1\}$ and satisfies $C(G)=C(H)$ exactly when $G$ and $H$ are isomorphic. The input consists of adjacency lists in any order. The program needs neither $h$ nor a decomposition, handles disconnected graphs and returns at most $(n+1)^2$ group generators.

The same bound holds when [any graph on $h$ vertices](15_topological/4_main.md#15_topological/4_main::cor::forbidden) is excluded as a topological minor. A graph of maximum degree at most $d$ excludes a subdivision of $K_{d+2}$. This recovers $d^{O(\log d)}n^{O(1)}$ for $d\ge1$ and $n\ge2$. [Theorem 1](12_graph/1_main.md#12_graph/1_main::thm::main) gives a direct proof of the degree bound independent of the last three chapters.

[Proof reader](dependencies.html) · [Interactive graph](dependencies.html?graph=1) · [Reading order](#reading-order) · [File overview](#file-overview) · [Dependencies](#dependencies) · [Sources](references.md)

## The bound at every order

For absolute positive integers $C_0,a,C$ the [internal estimate](15_topological/4_main.md#15_topological/4_main::prop::strict) on the [bit machine](1_model/1_target.md#1_model/1_target::def::uniform) is

$$
       T(G)\le C_0 2^{a\lceil\log(h+2)\rceil^2}(n+2)^C
                     \qquad(n\ge0,\ h\ge3).
$$

The algorithm finds an [invariant threshold](15_topological/1_cores.md#15_topological/1_cores::prop::threshold) $t$ in polynomial time. It satisfies $t=O(h^5)$ under the exclusion. A successful decomposition has [at most $n$ root trials](15_topological/1_cores.md#15_topological/1_cores::lem::forest) across all pieces. Each child is [solved once](15_topological/4_main.md#15_topological/4_main::prop::forest_cost). The parameter factor is therefore independent of the depth. The running time is polynomial whenever $\log h=O(\sqrt{\log n})$.

## How the pieces fit together

A child can meet the core in several vertices, some shared with other children. Choosing a canonical copy of each child leaves open which of its marked vertices goes where. The [boundary record](15_topological/3_assembly.md#15_topological/3_assembly::def::attachment) keeps the entire set of permissible identifications.

The [simultaneous choice](14_attachments/2_records.md#14_attachments/2_records::thm::bounded) acts on every record by the same permutation of the core. The [extension criterion](15_topological/3_assembly.md#15_topological/3_assembly::lem::extension) says exactly when those choices fit together. [Lifting the core group](15_topological/3_assembly.md#15_topological/3_assembly::lem::kernel) and adding the exchanges of equal children and their internal symmetries recovers the full pointed group.

## Why the whole group is part of the output

The labeled copy is fixed on an isomorphism class. The witness may vary. With products acting from left to right, [all maps](1_model/1_target.md#1_model/1_target::lem::all_maps) onto that copy are

$$
                  \operatorname{Iso}(G,C(G))
                              =\operatorname{Aut}(G)\lambda_G .
$$

If $C(G)=C(H)$, the map $\lambda_G\lambda_H^{-1}$ goes from $G$ to $H$. Multiplying on the left by $\operatorname{Aut}(G)$ gives every such map. Inside the algorithm the same principle allows an arbitrary witness at one step, provided the next step keeps the entire stabilizer of the chosen object.

For example, take a four-cycle with a marked root. Its two neighbors carry one outgoing edge each to the last vertex. The two new incidences must be identified at that vertex. The [flag string](12_graph/1_main.md#12_graph/1_main::def::flag_string) records this equality and allows the reflection interchanging the two old neighbors. With more layers an automorphism can even move old vertices while fixing every flag. The [extension step](12_graph/1_main.md#12_graph/1_main::lem::extension) takes the stabilizer on the combined domain so that these automorphisms survive.

## From a single graph to a canonical string

For $d\ge5$ let $\widehat\Gamma_d$ be the finite groups whose composition factors all embed in $S_d$. Put $Q_d=2^{\lceil\log(d+2)\rceil^2}$ and use the [explicit size](1_model/2_machine.md#1_model/2_machine::def::size) $N$. Three intermediate results have deterministic bit cost $(Q_d N)^{O(1)}$.

| Input | Choice and output | Result |
|:--|:--|:--|
| $A,B\le H$, $x\in H$, with $H\le S_s$ in $\widehat\Gamma_d$ | Choose a member of $AxB$ constant on the double coset. | [Faithful degree](11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) |
| An explicit action of a permutation quotient $J\in\widehat\Gamma_d$ on a string domain | Choose an orbit representative and return a witness and the full target stabilizer on the original cover. | [String selection](11_bounds/5_selection.md#11_bounds/5_selection::thm::strings) |
| $x\in J$ and $A,B\le J$ or $P\le J^2$ in such a quotient | Choose a representative of $AxB$ for independent sides or of $x^P$ for specified pairs. Recover all maps to it. | [Arbitrary quotients](11_bounds/5_selection.md#11_bounds/5_selection::cor::quotient) |

The first result is proved before the second. The second suffices for the [direct maximum-degree algorithm](12_graph/1_main.md). The third uses the second and is available for the [refinement argument](13_refinement/1_nonmodular.md). Only the actual quotient is required to belong to $\widehat\Gamma_d$.

## How to check the exponent

1. **What is fixed.** After fixing part of an image, keep [a subgroup of pairs](2_groups/3_cosets.md#2_groups/3_cosets::lem::pairs). The two coordinates can be correlated. The [restriction procedure](2_groups/1_actions.md#2_groups/1_actions::def::restriction) specifies how the remaining coset changes when the input is moved.
2. **What is counted.** A [table](4_tables/6_general.md#4_tables/6_general::thm::tables) and an [affine point](7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) take local work polynomial in $Q_d N$ in the graph reduction. Its affine actions have small permutation sources. For arbitrary affine inputs the [full cost](11_bounds/5_selection.md#11_bounds/5_selection::cor::full_actions) is $(Q_dNL)^{O(1)}$ with the [source factor](7_vectors/6_affine.md#7_vectors/6_affine::def::source) $L$. Their numbers of requests are bounded separately by polynomials in the row count or dimension and $d+2$.
3. **What becomes smaller.** The [first cut](11_bounds/4_cuts.md#11_bounds/4_cuts::lem::cut) keeps block size at most $\sqrt s$. The [second partition](11_bounds/4_cuts.md#11_bounds/4_cuts::lem::second_partition) groups siblings under their parents. The two projections share the outer permutation. Choose the action on the new blocks first, while the two sides still act independently. Only this projection can lead to recursion. A proposed faithful degree $v$ is recursive only when $v^4\le s^3$. Otherwise the direct domain is polynomial in $d+2$.
4. **What gets summed.** For $s>d$ the [recurrence](11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful) has the form

   $$
          T_d(s)\le Q_d^c(s+2)^c+
                   (s+2)^c T_d(\lfloor s^{3/4}\rfloor).
   $$

   The sum of logarithms of the internal degrees on each path is at most $4\log s$. The number of actual visits is polynomial in $s+2$. The factor $Q_d^c$ is charged in the local term once per visit.

The short strings in these steps encode graphs of permutations, row types or tuples of residues. In each case the domain size is polynomial in $d+2$ and $1+\log(s+2)$.

## Smaller graph parameters

The [stable color bound](13_refinement/4_parameter.md#13_refinement/4_parameter::cor::color_degree) first complements dense pairs of stable color classes. The [refinement theorem](13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined) also allows repeated splitting of small classes with no chosen order on their members. Both bounds apply to every input graph, with the same output requirements. Their parameters are computable in polynomial time and satisfy

$$
                  t(G)\le b(G)\le\min\{\Delta(G),\Delta(\overline G)\}.
$$

For the [cycle powers](13_refinement/4_parameter.md#13_refinement/4_parameter::prop::powers) on $4m+1$ vertices, every pair at cyclic distance at most $m$ is joined. Then $\Delta(G)=b(G)=2m$ and $t(G)=2$.

The [boundary class parameter](15_topological/5_extensions.md#15_topological/5_extensions::thm::boundary) also permits large boundaries whose marked color classes are small. A [family of examples](15_topological/5_extensions.md#15_topological/5_extensions::prop::example) has $\tau(G_m)=5$ while both the total boundary threshold and $t(G_m)$ grow at least as $m-1$.

## Reading order

Start with the [main theorem](15_topological/4_main.md#15_topological/4_main::thm::topological) for the result or the [degree theorem](12_graph/1_main.md#12_graph/1_main::thm::main) for the shorter graph argument. The table below is in dependency order. **R** denotes the [bibliography](references.md).

The [reader](dependencies.html) links all 15 chapters of the outline to the [paper](../Paper/main.pdf). The links display printed page numbers and account for the eleven preliminary pages. Both main statements are on [page 1](../Paper/main.pdf#page=12). The proofs of Theorems 1 and 2 are on [page 136](../Paper/main.pdf#page=147) and [page 164](../Paper/main.pdf#page=175), respectively.

- **1·1–2·4** specify encoding, cost, canonical choices, quotients and short strings.
- **3·1–3·4** give algebraic tools. **4·1–4·7** reduce unordered records to controlled double coset calculations.
- **5·1–5·9** treat unit actions with a small permutation domain. **6·1–6·8** treat fixed position names. **7·1–7·6** combine these algorithms and produce the affine reduction.
- **8·1–8·2** isolate a single restriction. **9·1–9·5** treat nonabelian layers and **10·1–10·2** treat elementary abelian layers.
- **11·1–11·5** bound the degrees and solve the recurrence. **12·1** gives the direct algorithm at bounded maximum degree.
- **13·1–13·2** choose unordered families of subsets. **13·3** records the refinement history. **13·4** applies it to two smaller graph parameters.
- **14·1–14·2** construct separating marks and choose overlapping injections. **15·1–15·4** construct the cores, number them, assemble the pieces and prove the main theorem.
- **14·3** treats long injections with small position orbits. **15·5** gives the boundary class bound and the extension to relational structures. Neither module is needed for the main theorem.

The group algorithms use [Ye, Chu and Lin](references.md#the-bounded-degree-isomorphism-paper) for structure, including results based on the classification of finite simple groups, and for transport to a prescribed target. The proof uses [Ganz](references.md#references::ref::Ganz) for binary string selection on short domains.

We derive the [weight and moment bounds](references.md#references::ref::YCZ) and the [separating marks](references.md#references::ref::YCZ_marks) of Ye, Chu and Zhang here. The latter construction starts from the [simple group](references.md#references::ref::YCL_4) and [module](references.md#references::ref::YCL_7) results of Ye, Chu and Lin. The graph argument combines the [single-input construction of Ganz](references.md#references::ref::Ganz_topological) with [one expansion per piece](references.md#references::ref::YCZ_cores). The structural inputs are the closure theorems of [Grohe, Neuen and Wiebking](references.md#references::ref::GNW) and [Neuen](references.md#references::ref::Neuen_topological).

## File overview

| ID | File | Role | Key tags |
|:--|:--|:--|:--|
| R | [references](references.md) | Locate the external statements and the versions used here. | [`ref::YCL_4`](references.md#references::ref::YCL_4), [`ref::YCL_7`](references.md#references::ref::YCL_7), [`ref::YCL_24`](references.md#references::ref::YCL_24), [`ref::Ganz_topological`](references.md#references::ref::Ganz_topological), [`ref::YCZ_marks`](references.md#references::ref::YCZ_marks), [`ref::GNW`](references.md#references::ref::GNW), [`ref::Neuen_topological`](references.md#references::ref::Neuen_topological) |
| 1·1 | [1_model/1_target](1_model/1_target.md) | Specify a single graph, its labeling, the full group and both time conventions. | [`def::instance`](1_model/1_target.md#1_model/1_target::def::instance), [`def::labeling`](1_model/1_target.md#1_model/1_target::def::labeling), [`def::uniform`](1_model/1_target.md#1_model/1_target::def::uniform), [`lem::public_bound`](1_model/1_target.md#1_model/1_target::lem::public_bound) |
| 1·2 | [1_model/2_machine](1_model/2_machine.md) | Separate the local work of a procedure from the cost and number of its requests. | [`def::size`](1_model/2_machine.md#1_model/2_machine::def::size), [`def::request`](1_model/2_machine.md#1_model/2_machine::def::request), [`lem::accounts`](1_model/2_machine.md#1_model/2_machine::lem::accounts), [`lem::execution`](1_model/2_machine.md#1_model/2_machine::lem::execution) |
| 2·1 | [2_groups/1_actions](2_groups/1_actions.md) | Keep witnesses and full stabilizers when fixing an image, merging ties or restarting. | [`def::image`](2_groups/1_actions.md#2_groups/1_actions::def::image), [`lem::fiber`](2_groups/1_actions.md#2_groups/1_actions::lem::fiber), [`lem::records`](2_groups/1_actions.md#2_groups/1_actions::lem::records), [`lem::restart`](2_groups/1_actions.md#2_groups/1_actions::lem::restart) |
| 2·2 | [2_groups/2_quotients](2_groups/2_quotients.md) | Work on explicit covers and use transport to a prescribed target. | [`def::section`](2_groups/2_quotients.md#2_groups/2_quotients::def::section), [`def::factors`](2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [`lem::presentation`](2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation), [`prop::transport`](2_groups/2_quotients.md#2_groups/2_quotients::prop::transport) |
| 2·3 | [2_groups/3_cosets](2_groups/3_cosets.md) | Encode correlated pairs and lift restricted choices to ambient groups. | [`def::double`](2_groups/3_cosets.md#2_groups/3_cosets::def::double), [`lem::pullback`](2_groups/3_cosets.md#2_groups/3_cosets::lem::pullback), [`lem::pairs`](2_groups/3_cosets.md#2_groups/3_cosets::lem::pairs), [`lem::wreath`](2_groups/3_cosets.md#2_groups/3_cosets::lem::wreath) |
| 2·4 | [2_groups/4_strings](2_groups/4_strings.md) | Apply the small-domain string algorithm and construct compact actions on simple factors. | [`def::string`](2_groups/4_strings.md#2_groups/4_strings::def::string), [`thm::short`](2_groups/4_strings.md#2_groups/4_strings::thm::short), [`lem::graphs`](2_groups/4_strings.md#2_groups/4_strings::lem::graphs), [`lem::compact`](2_groups/4_strings.md#2_groups/4_strings::lem::compact) |
| 3·1 | [3_algebra/1_tools](3_algebra/1_tools.md) | Compute algebra coordinates, units and idempotents over finite fields. | [`def::algebra`](3_algebra/1_tools.md#3_algebra/1_tools::def::algebra), [`prop::algebras`](3_algebra/1_tools.md#3_algebra/1_tools::prop::algebras), [`lem::generators`](3_algebra/1_tools.md#3_algebra/1_tools::lem::generators), [`lem::fixed_unit`](3_algebra/1_tools.md#3_algebra/1_tools::lem::fixed_unit) |
| 3·2 | [3_algebra/2_bimodules](3_algebra/2_bimodules.md) | Choose representatives under algebra units and recover the conjugating maps. | [`def::bimodule`](3_algebra/2_bimodules.md#3_algebra/2_bimodules::def::bimodule), [`lem::descent`](3_algebra/2_bimodules.md#3_algebra/2_bimodules::lem::descent), [`thm::units`](3_algebra/2_bimodules.md#3_algebra/2_bimodules::thm::units), [`cor::subspaces`](3_algebra/2_bimodules.md#3_algebra/2_bimodules::cor::subspaces) |
| 3·3 | [3_algebra/3_solvable](3_algebra/3_solvable.md) | Split restriction algebras and solve the vector and subspace problems for solvable groups. | [`lem::center_split`](3_algebra/3_solvable.md#3_algebra/3_solvable::lem::center_split), [`lem::scalar`](3_algebra/3_solvable.md#3_algebra/3_solvable::lem::scalar), [`lem::affine_solvable`](3_algebra/3_solvable.md#3_algebra/3_solvable::lem::affine_solvable), [`thm::solvable`](3_algebra/3_solvable.md#3_algebra/3_solvable::thm::solvable) |
| 3·4 | [3_algebra/4_separation](3_algebra/4_separation.md) | Separate perfect subgroups from the units of a normalized algebra by orbit tests. | [`def::tests`](3_algebra/4_separation.md#3_algebra/4_separation::def::tests), [`lem::perfect_orbit`](3_algebra/4_separation.md#3_algebra/4_separation::lem::perfect_orbit), [`def::lift_law`](3_algebra/4_separation.md#3_algebra/4_separation::def::lift_law), [`prop::separate_units`](3_algebra/4_separation.md#3_algebra/4_separation::prop::separate_units) |
| 4·1 | [4_tables/1_records](4_tables/1_records.md) | Store a moving row by a named representative and a reverse coset. | [`def::table`](4_tables/1_records.md#4_tables/1_records::def::table), [`lem::encode`](4_tables/1_records.md#4_tables/1_records::lem::encode), [`lem::reset`](4_tables/1_records.md#4_tables/1_records::lem::reset), [`lem::layers`](4_tables/1_records.md#4_tables/1_records::lem::layers) |
| 4·2 | [4_tables/2_wreath](4_tables/2_wreath.md) | Encode short lists by double cosets and keep the whole row kernel. | [`def::short_request`](4_tables/2_wreath.md#4_tables/2_wreath::def::short_request), [`lem::one`](4_tables/2_wreath.md#4_tables/2_wreath::lem::one), [`lem::short_table`](4_tables/2_wreath.md#4_tables/2_wreath::lem::short_table), [`prop::fixed`](4_tables/2_wreath.md#4_tables/2_wreath::prop::fixed) |
| 4·3 | [4_tables/3_labels](4_tables/3_labels.md) | Subdivide injection labels, recombine tied fragments and count visits. | [`def::labels`](4_tables/3_labels.md#4_tables/3_labels::def::labels), [`lem::fragments`](4_tables/3_labels.md#4_tables/3_labels::lem::fragments), [`prop::sparse`](4_tables/3_labels.md#4_tables/3_labels::prop::sparse) |
| 4·4 | [4_tables/4_simple](4_tables/4_simple.md) | Use the alternating letters or a bounded-index chain inside a simple group. | [`lem::models`](4_tables/4_simple.md#4_tables/4_simple::lem::models), [`lem::chain`](4_tables/4_simple.md#4_tables/4_simple::lem::chain), [`lem::alternating`](4_tables/4_simple.md#4_tables/4_simple::lem::alternating), [`prop::normal_simple`](4_tables/4_simple.md#4_tables/4_simple::prop::normal_simple) |
| 4·5 | [4_tables/5_factors](4_tables/5_factors.md) | Combine simple factors and charge the row visits along a chief series. | [`lem::product`](4_tables/5_factors.md#4_tables/5_factors::lem::product), [`lem::abelian`](4_tables/5_factors.md#4_tables/5_factors::lem::abelian), [`prop::visits`](4_tables/5_factors.md#4_tables/5_factors::prop::visits) |
| 4·6 | [4_tables/6_general](4_tables/6_general.md) | Assemble a table under any explicit action with a polynomial count of requests. | [`lem::forest`](4_tables/6_general.md#4_tables/6_general::lem::forest), [`lem::specified`](4_tables/6_general.md#4_tables/6_general::lem::specified), [`thm::tables`](4_tables/6_general.md#4_tables/6_general::thm::tables), [`cor::transfer`](4_tables/6_general.md#4_tables/6_general::cor::transfer) |
| 4·7 | [4_tables/7_local](4_tables/7_local.md) | Choose rows with small listed local groups and permuted positions. | [`lem::halves`](4_tables/7_local.md#4_tables/7_local::lem::halves), [`lem::weight`](4_tables/7_local.md#4_tables/7_local::lem::weight), [`thm::local`](4_tables/7_local.md#4_tables/7_local::thm::local) |
| 5·1 | [5_units/1_system](5_units/1_system.md) | Set up one permutation action with two commuting algebras of corrections. | [`def::system`](5_units/1_system.md#5_units/1_system::def::system), [`def::normalized`](5_units/1_system.md#5_units/1_system::def::normalized), [`def::probes`](5_units/1_system.md#5_units/1_system::def::probes), [`lem::decode`](5_units/1_system.md#5_units/1_system::lem::decode) |
| 5·2 | [5_units/2_centers](5_units/2_centers.md) | Transfer a component problem to matrix blocks by resolving centers. | [`def::component`](5_units/2_centers.md#5_units/2_centers::def::component), [`def::vertices`](5_units/2_centers.md#5_units/2_centers::def::vertices), [`def::leaves`](5_units/2_centers.md#5_units/2_centers::def::leaves), [`lem::model`](5_units/2_centers.md#5_units/2_centers::lem::model) |
| 5·3 | [5_units/3_rectangles](5_units/3_rectangles.md) | Separate endpoint information and scalar choices on rectangular blocks. | [`lem::signs`](5_units/3_rectangles.md#5_units/3_rectangles::lem::signs), [`def::rectangle`](5_units/3_rectangles.md#5_units/3_rectangles::def::rectangle), [`lem::endpoint`](5_units/3_rectangles.md#5_units/3_rectangles::lem::endpoint), [`lem::edge_maps`](5_units/3_rectangles.md#5_units/3_rectangles::lem::edge_maps) |
| 5·4 | [5_units/4_paths](5_units/4_paths.md) | Compare maps along paths with common endpoints and reduce failures. | [`def::paths`](5_units/4_paths.md#5_units/4_paths::def::paths), [`lem::ratios`](5_units/4_paths.md#5_units/4_paths::lem::ratios), [`def::failure`](5_units/4_paths.md#5_units/4_paths::def::failure), [`lem::pair_leaf`](5_units/4_paths.md#5_units/4_paths::lem::pair_leaf) |
| 5·5 | [5_units/5_batches](5_units/5_batches.md) | Group path tests and encode simultaneous equations for their allowable maps. | [`def::levels`](5_units/5_batches.md#5_units/5_batches::def::levels), [`def::arrows`](5_units/5_batches.md#5_units/5_batches::def::arrows), [`lem::encode_batch`](5_units/5_batches.md#5_units/5_batches::lem::encode_batch), [`prop::large`](5_units/5_batches.md#5_units/5_batches::prop::large) |
| 5·6 | [5_units/6_roots](5_units/6_roots.md) | Choose compatible changes at roots and synchronize components. | [`lem::operators`](5_units/6_roots.md#5_units/6_roots::lem::operators), [`prop::radical_roots`](5_units/6_roots.md#5_units/6_roots::prop::radical_roots), [`prop::synchronize`](5_units/6_roots.md#5_units/6_roots::prop::synchronize), [`thm::components`](5_units/6_roots.md#5_units/6_roots::thm::components) |
| 5·7 | [5_units/7_reduction](5_units/7_reduction.md) | Control the labels still possible after fixing the semisimple quotient. | [`def::stage`](5_units/7_reduction.md#5_units/7_reduction::def::stage), [`lem::regular`](5_units/7_reduction.md#5_units/7_reduction::lem::regular), [`lem::cut`](5_units/7_reduction.md#5_units/7_reduction::lem::cut), [`prop::residue`](5_units/7_reduction.md#5_units/7_reduction::prop::residue) |
| 5·8 | [5_units/8_layers](5_units/8_layers.md) | Lift the selected quotient and its complete group one layer at a time. | [`def::layer`](5_units/8_layers.md#5_units/8_layers::def::layer), [`lem::correction`](5_units/8_layers.md#5_units/8_layers::lem::correction), [`prop::advance`](5_units/8_layers.md#5_units/8_layers::prop::advance), [`prop::normalized_answer`](5_units/8_layers.md#5_units/8_layers::prop::normalized_answer) |
| 5·9 | [5_units/9_algorithm](5_units/9_algorithm.md) | Charge all restrictions on the same letters and obtain the subspace algorithm. | [`lem::visits`](5_units/9_algorithm.md#5_units/9_algorithm::lem::visits), [`thm::small`](5_units/9_algorithm.md#5_units/9_algorithm::thm::small), [`cor::small_span`](5_units/9_algorithm.md#5_units/9_algorithm::cor::small_span) |
| 6·1 | [6_positions/1_problem](6_positions/1_problem.md) | Define cyclic subspace selection on an actual subgroup of a product. | [`def::labels`](6_positions/1_problem.md#6_positions/1_problem::def::labels), [`def::named`](6_positions/1_problem.md#6_positions/1_problem::def::named), [`lem::projections`](6_positions/1_problem.md#6_positions/1_problem::lem::projections) |
| 6·2 | [6_positions/2_layers](6_positions/2_layers.md) | Account for projections, sections and changes of scalar field. | [`def::charge`](6_positions/2_layers.md#6_positions/2_layers::def::charge), [`lem::columns`](6_positions/2_layers.md#6_positions/2_layers::lem::columns), [`prop::dimension`](6_positions/2_layers.md#6_positions/2_layers::prop::dimension) |
| 6·3 | [6_positions/3_kernels](6_positions/3_kernels.md) | Pass through a normal group in the coefficient characteristic and a central quotient. | [`def::central`](6_positions/3_kernels.md#6_positions/3_kernels::def::central), [`lem::splitting`](6_positions/3_kernels.md#6_positions/3_kernels::lem::splitting), [`prop::descent`](6_positions/3_kernels.md#6_positions/3_kernels::prop::descent) |
| 6·4 | [6_positions/4_rows](6_positions/4_rows.md) | Build compatible rows for the restricted complementary spans. | [`def::batch`](6_positions/4_rows.md#6_positions/4_rows::def::batch), [`lem::align`](6_positions/4_rows.md#6_positions/4_rows::lem::align), [`lem::row_cost`](6_positions/4_rows.md#6_positions/4_rows::lem::row_cost), [`prop::batch`](6_positions/4_rows.md#6_positions/4_rows::prop::batch) |
| 6·5 | [6_positions/5_frames](6_positions/5_frames.md) | Detect small movement and bound the search tree after each test. | [`def::frame`](6_positions/5_frames.md#6_positions/5_frames::def::frame), [`def::gap`](6_positions/5_frames.md#6_positions/5_frames::def::gap), [`lem::separation`](6_positions/5_frames.md#6_positions/5_frames::lem::separation), [`prop::weight`](6_positions/5_frames.md#6_positions/5_frames::prop::weight) |
| 6·6 | [6_positions/6_small](6_positions/6_small.md) | Use eight changes of group to reduce the total quadratic size. | [`def::small`](6_positions/6_small.md#6_positions/6_small::def::small), [`lem::closure`](6_positions/6_small.md#6_positions/6_small::lem::closure), [`lem::change`](6_positions/6_small.md#6_positions/6_small::lem::change), [`thm::passive`](6_positions/6_small.md#6_positions/6_small::thm::passive) |
| 6·7 | [6_positions/7_representations](6_positions/7_representations.md) | Track inherited widths separately from the dimensions used to prove contraction. | [`def::pair`](6_positions/7_representations.md#6_positions/7_representations::def::pair), [`lem::quotient`](6_positions/7_representations.md#6_positions/7_representations::lem::quotient), [`lem::models`](6_positions/7_representations.md#6_positions/7_representations::lem::models), [`prop::change`](6_positions/7_representations.md#6_positions/7_representations::prop::change) |
| 6·8 | [6_positions/8_iteration](6_positions/8_iteration.md) | Sum costs over changes of group and obtain selection on named positions. | [`lem::invariants`](6_positions/8_iteration.md#6_positions/8_iteration::lem::invariants), [`lem::sum`](6_positions/8_iteration.md#6_positions/8_iteration::lem::sum), [`thm::named`](6_positions/8_iteration.md#6_positions/8_iteration::thm::named), [`cor::heavy`](6_positions/8_iteration.md#6_positions/8_iteration::cor::heavy) |
| 7·1 | [7_vectors/1_batches](7_vectors/1_batches.md) | Derive actions on a batch and on spans formed with its complement. | [`def::mixed`](7_vectors/1_batches.md#7_vectors/1_batches::def::mixed), [`def::cut`](7_vectors/1_batches.md#7_vectors/1_batches::def::cut), [`lem::lift_algebras`](7_vectors/1_batches.md#7_vectors/1_batches::lem::lift_algebras), [`def::batch_row`](7_vectors/1_batches.md#7_vectors/1_batches::def::batch_row) |
| 7·2 | [7_vectors/2_records](7_vectors/2_records.md) | Keep pairs of labels and correcting units together when recovering a row. | [`lem::alignment`](7_vectors/2_records.md#7_vectors/2_records::lem::alignment), [`lem::test_row`](7_vectors/2_records.md#7_vectors/2_records::lem::test_row), [`prop::outer_table`](7_vectors/2_records.md#7_vectors/2_records::prop::outer_table), [`lem::recover`](7_vectors/2_records.md#7_vectors/2_records::lem::recover) |
| 7·3 | [7_vectors/3_light](7_vectors/3_light.md) | Use a small permutation domain to choose common spans and detect support. | [`lem::span_choice`](7_vectors/3_light.md#7_vectors/3_light::lem::span_choice), [`lem::small_support`](7_vectors/3_light.md#7_vectors/3_light::lem::small_support), [`thm::light`](7_vectors/3_light.md#7_vectors/3_light::thm::light) |
| 7·4 | [7_vectors/4_heavy](7_vectors/4_heavy.md) | Combine movement on the heavy part with support tests on the remaining positions. | [`def::weighted`](7_vectors/4_heavy.md#7_vectors/4_heavy::def::weighted), [`lem::heavy_span`](7_vectors/4_heavy.md#7_vectors/4_heavy::lem::heavy_span), [`lem::frame_separation`](7_vectors/4_heavy.md#7_vectors/4_heavy::lem::frame_separation), [`thm::lines`](7_vectors/4_heavy.md#7_vectors/4_heavy::thm::lines) |
| 7·5 | [7_vectors/5_coordinates](7_vectors/5_coordinates.md) | Choose projected vectors and recover both scalar choices in the actual group. | [`lem::coordinates`](7_vectors/5_coordinates.md#7_vectors/5_coordinates::lem::coordinates), [`lem::cover`](7_vectors/5_coordinates.md#7_vectors/5_coordinates::lem::cover), [`prop::homogeneous`](7_vectors/5_coordinates.md#7_vectors/5_coordinates::prop::homogeneous) |
| 7·6 | [7_vectors/6_affine](7_vectors/6_affine.md) | Use one small conjugacy class to choose affine points by displacements. | [`def::source`](7_vectors/6_affine.md#7_vectors/6_affine::def::source), [`lem::inherit`](7_vectors/6_affine.md#7_vectors/6_affine::lem::inherit), [`prop::ordinary`](7_vectors/6_affine.md#7_vectors/6_affine::prop::ordinary), [`lem::small_class`](7_vectors/6_affine.md#7_vectors/6_affine::lem::small_class), [`thm::affine`](7_vectors/6_affine.md#7_vectors/6_affine::thm::affine) |
| 8·1 | [8_restriction/1_blocks](8_restriction/1_blocks.md) | Encode the block bijections and restart on a strictly smaller group of pairs. | [`def::blocks`](8_restriction/1_blocks.md#8_restriction/1_blocks::def::blocks), [`lem::block_records`](8_restriction/1_blocks.md#8_restriction/1_blocks::lem::block_records), [`lem::block_restart`](8_restriction/1_blocks.md#8_restriction/1_blocks::lem::block_restart) |
| 8·2 | [8_restriction/2_search](8_restriction/2_search.md) | Project once, lift a restriction or descend to one smaller quotient. | [`def::search`](8_restriction/2_search.md#8_restriction/2_search::def::search), [`def::local_request`](8_restriction/2_search.md#8_restriction/2_search::def::local_request), [`lem::descent_rule`](8_restriction/2_search.md#8_restriction/2_search::lem::descent_rule), [`lem::alphabet`](8_restriction/2_search.md#8_restriction/2_search::lem::alphabet) |
| 9·1 | [9_structure/1_factors](9_structure/1_factors.md) | Compute the factor orbits and the maximum conjugation image. | [`lem::vertices`](9_structure/1_factors.md#9_structure/1_factors::lem::vertices), [`lem::maximum`](9_structure/1_factors.md#9_structure/1_factors::lem::maximum), [`lem::factor_action`](9_structure/1_factors.md#9_structure/1_factors::lem::factor_action) |
| 9·2 | [9_structure/2_individual](9_structure/2_individual.md) | Choose individual coordinates with their changing names. | [`lem::coset_chart`](9_structure/2_individual.md#9_structure/2_individual::lem::coset_chart), [`lem::individual_choice`](9_structure/2_individual.md#9_structure/2_individual::lem::individual_choice) |
| 9·3 | [9_structure/3_links](9_structure/3_links.md) | Find synchronized factors by a two-coordinate projection. | [`lem::diagonals`](9_structure/3_links.md#9_structure/3_links::lem::diagonals), [`lem::link_test`](9_structure/3_links.md#9_structure/3_links::lem::link_test), [`lem::compute_links`](9_structure/3_links.md#9_structure/3_links::lem::compute_links) |
| 9·4 | [9_structure/4_roots](9_structure/4_roots.md) | Make all constraints from closed walks consistent at the same root. | [`lem::forced`](9_structure/4_roots.md#9_structure/4_roots::lem::forced), [`def::agreement`](9_structure/4_roots.md#9_structure/4_roots::def::agreement), [`lem::extend`](9_structure/4_roots.md#9_structure/4_roots::lem::extend), [`prop::roots`](9_structure/4_roots.md#9_structure/4_roots::prop::roots) |
| 9·5 | [9_structure/5_propagation](9_structure/5_propagation.md) | Propagate root choices through components and handle inner adjustments. | [`lem::propagate`](9_structure/5_propagation.md#9_structure/5_propagation::lem::propagate), [`lem::inner_choice`](9_structure/5_propagation.md#9_structure/5_propagation::lem::inner_choice), [`prop::nonabelian`](9_structure/5_propagation.md#9_structure/5_propagation::prop::nonabelian) |
| 10·1 | [10_abelian/1_translations](10_abelian/1_translations.md) | Pass to a common translation quotient and retain its permutation source. | [`lem::origins`](10_abelian/1_translations.md#10_abelian/1_translations::lem::origins), [`lem::common`](10_abelian/1_translations.md#10_abelian/1_translations::lem::common), [`lem::moving_source`](10_abelian/1_translations.md#10_abelian/1_translations::lem::moving_source) |
| 10·2 | [10_abelian/2_projections](10_abelian/2_projections.md) | Choose offsets and separate an affine layer by an equivariant family. | [`def::projections`](10_abelian/2_projections.md#10_abelian/2_projections::def::projections), [`lem::separation`](10_abelian/2_projections.md#10_abelian/2_projections::lem::separation), [`lem::projected_action`](10_abelian/2_projections.md#10_abelian/2_projections::lem::projected_action), [`prop::abelian`](10_abelian/2_projections.md#10_abelian/2_projections::prop::abelian) |
| 11·1 | [11_bounds/1_local](11_bounds/1_local.md) | Count the requests made while following a single quotient chain. | [`thm::localization`](11_bounds/1_local.md#11_bounds/1_local::thm::localization), [`def::scale`](11_bounds/1_local.md#11_bounds/1_local::def::scale), [`lem::short_cost`](11_bounds/1_local.md#11_bounds/1_local::lem::short_cost) |
| 11·2 | [11_bounds/2_cyclic](11_bounds/2_cyclic.md) | Choose in a faithful irreducible linear image by fixing a tuple in stages. | [`lem::split`](11_bounds/2_cyclic.md#11_bounds/2_cyclic::lem::split), [`lem::tuple`](11_bounds/2_cyclic.md#11_bounds/2_cyclic::lem::tuple), [`prop::direct`](11_bounds/2_cyclic.md#11_bounds/2_cyclic::prop::direct) |
| 11·3 | [11_bounds/3_small](11_bounds/3_small.md) | Bound binary string lengths by the number of simple factors in one chief factor. | [`lem::chief_action`](11_bounds/3_small.md#11_bounds/3_small::lem::chief_action), [`lem::chief_nonabelian`](11_bounds/3_small.md#11_bounds/3_small::lem::chief_nonabelian), [`lem::chief_abelian`](11_bounds/3_small.md#11_bounds/3_small::lem::chief_abelian), [`thm::small_order`](11_bounds/3_small.md#11_bounds/3_small::thm::small_order) |
| 11·4 | [11_bounds/4_cuts](11_bounds/4_cuts.md) | Group terminal blocks by parent and bound the degree of each proposed call. | [`lem::cut`](11_bounds/4_cuts.md#11_bounds/4_cuts::lem::cut), [`lem::second_partition`](11_bounds/4_cuts.md#11_bounds/4_cuts::lem::second_partition), [`lem::proposals`](11_bounds/4_cuts.md#11_bounds/4_cuts::lem::proposals) |
| 11·5 | [11_bounds/5_selection](11_bounds/5_selection.md) | Bound the complete tree of visits, then choose strings and arbitrary quotient double cosets. | [`thm::faithful`](11_bounds/5_selection.md#11_bounds/5_selection::thm::faithful), [`thm::strings`](11_bounds/5_selection.md#11_bounds/5_selection::thm::strings), [`cor::quotient`](11_bounds/5_selection.md#11_bounds/5_selection::cor::quotient), [`cor::full_actions`](11_bounds/5_selection.md#11_bounds/5_selection::cor::full_actions) |
| 12·1 | [12_graph/1_main](12_graph/1_main.md) | Give a direct proof of the maximum-degree bound and recover the full automorphism group. | [`lem::extension`](12_graph/1_main.md#12_graph/1_main::lem::extension), [`prop::graph_cost`](12_graph/1_main.md#12_graph/1_main::prop::graph_cost), [`thm::main`](12_graph/1_main.md#12_graph/1_main::thm::main), [`cor::window`](12_graph/1_main.md#12_graph/1_main::cor::window) |
| 13·1 | [13_refinement/1_nonmodular](13_refinement/1_nonmodular.md) | Control the original tensor slots using nonmodular representation degrees. | [`lem::coprime_weight`](13_refinement/1_nonmodular.md#13_refinement/1_nonmodular::lem::coprime_weight), [`lem::coprime_simple`](13_refinement/1_nonmodular.md#13_refinement/1_nonmodular::lem::coprime_simple), [`prop::coprime`](13_refinement/1_nonmodular.md#13_refinement/1_nonmodular::prop::coprime) |
| 13·2 | [13_refinement/2_moments](13_refinement/2_moments.md) | Choose an invariant prime and double the incidence moments in common coordinates. | [`lem::distinguish`](13_refinement/2_moments.md#13_refinement/2_moments::lem::distinguish), [`lem::prime`](13_refinement/2_moments.md#13_refinement/2_moments::lem::prime), [`lem::doubling`](13_refinement/2_moments.md#13_refinement/2_moments::lem::doubling), [`thm::families`](13_refinement/2_moments.md#13_refinement/2_moments::thm::families) |
| 13·3 | [13_refinement/3_history](13_refinement/3_history.md) | Update the group on classes and impose adjacency once the classes are singletons. | [`def::threshold`](13_refinement/3_history.md#13_refinement/3_history::def::threshold), [`def::history`](13_refinement/3_history.md#13_refinement/3_history::def::history), [`lem::round`](13_refinement/3_history.md#13_refinement/3_history::lem::round), [`prop::rooted_history`](13_refinement/3_history.md#13_refinement/3_history::prop::rooted_history) |
| 13·4 | [13_refinement/4_parameter](13_refinement/4_parameter.md) | Complement between colors and minimize the threshold over roots of each component. | [`cor::color_degree`](13_refinement/4_parameter.md#13_refinement/4_parameter::cor::color_degree), [`lem::comparison`](13_refinement/4_parameter.md#13_refinement/4_parameter::lem::comparison), [`thm::refined`](13_refinement/4_parameter.md#13_refinement/4_parameter::thm::refined), [`prop::powers`](13_refinement/4_parameter.md#13_refinement/4_parameter::prop::powers) |

| 14·1 | [14_attachments/1_marks](14_attachments/1_marks.md) | Separate a proper subgroup by a small mark on an explicit action. | [`def::mark`](14_attachments/1_marks.md#14_attachments/1_marks::def::mark), [`lem::direction`](14_attachments/1_marks.md#14_attachments/1_marks::lem::direction), [`lem::pairs`](14_attachments/1_marks.md#14_attachments/1_marks::lem::pairs), [`thm::separate`](14_attachments/1_marks.md#14_attachments/1_marks::thm::separate) |
| 14·2 | [14_attachments/2_records](14_attachments/2_records.md) | Choose typed injections on one common domain with all overlaps and multiplicities. | [`def::records`](14_attachments/2_records.md#14_attachments/2_records::def::records), [`lem::coordinates`](14_attachments/2_records.md#14_attachments/2_records::lem::coordinates), [`lem::descent`](14_attachments/2_records.md#14_attachments/2_records::lem::descent), [`thm::bounded`](14_attachments/2_records.md#14_attachments/2_records::thm::bounded) |
| 14·3 | [14_attachments/3_orbits](14_attachments/3_orbits.md) | Reduce a strict step to two copies of a single position orbit. | [`lem::prefix`](14_attachments/3_orbits.md#14_attachments/3_orbits::lem::prefix), [`thm::orbits`](14_attachments/3_orbits.md#14_attachments/3_orbits::thm::orbits), [`cor::labelings`](14_attachments/3_orbits.md#14_attachments/3_orbits::cor::labelings) |
| 15·1 | [15_topological/1_cores](15_topological/1_cores.md) | Find the first successful threshold and one invariant cut per piece. | [`lem::structure`](15_topological/1_cores.md#15_topological/1_cores::lem::structure), [`def::rule`](15_topological/1_cores.md#15_topological/1_cores::def::rule), [`lem::forest`](15_topological/1_cores.md#15_topological/1_cores::lem::forest), [`prop::threshold`](15_topological/1_cores.md#15_topological/1_cores::prop::threshold) |
| 15·2 | [15_topological/2_closure](15_topological/2_closure.md) | Carry a family of numberings from the seeds to all singletons of a closure. | [`def::covariance`](15_topological/2_closure.md#15_topological/2_closure::def::covariance), [`lem::round`](15_topological/2_closure.md#15_topological/2_closure::lem::round), [`prop::closure`](15_topological/2_closure.md#15_topological/2_closure::prop::closure), [`prop::trials`](15_topological/2_closure.md#15_topological/2_closure::prop::trials) |
| 15·3 | [15_topological/3_assembly](15_topological/3_assembly.md) | Match all boundaries at once and recover the complete group after removing the trial bit. | [`def::attachment`](15_topological/3_assembly.md#15_topological/3_assembly::def::attachment), [`lem::extension`](15_topological/3_assembly.md#15_topological/3_assembly::lem::extension), [`lem::kernel`](15_topological/3_assembly.md#15_topological/3_assembly::lem::kernel), [`prop::piece`](15_topological/3_assembly.md#15_topological/3_assembly::prop::piece) |
| 15·4 | [15_topological/4_main](15_topological/4_main.md) | Sum the costs on the forest and prove the bound for every excluded topological minor. | [`prop::forest_cost`](15_topological/4_main.md#15_topological/4_main::prop::forest_cost), [`prop::strict`](15_topological/4_main.md#15_topological/4_main::prop::strict), [`thm::topological`](15_topological/4_main.md#15_topological/4_main::thm::topological), [`cor::degree`](15_topological/4_main.md#15_topological/4_main::cor::degree) |
| 15·5 | [15_topological/5_extensions](15_topological/5_extensions.md) | Allow long boundaries with small classes and handle explicitly listed relations of arbitrary arity. | [`thm::boundary`](15_topological/5_extensions.md#15_topological/5_extensions::thm::boundary), [`prop::example`](15_topological/5_extensions.md#15_topological/5_extensions::prop::example), [`cor::relations`](15_topological/5_extensions.md#15_topological/5_extensions::cor::relations) |

## Dependencies

Arrows point from prerequisites to results. The diagram retains the same reachability as the full set of file links. Read it from bottom to top. The [interactive graph](dependencies.html?graph=1) also shows the dependencies of individual statements.

The [reader](dependencies.html) contains 67 numbered modules, 420 mathematical entries and 31 bibliography entries. Press `/` to search by file ID, name or text. Open a statement to inspect its prerequisites or use the [file list](dependencies.html#dependencies). The proof and graph are available offline. The external papers are linked in [references](references.md).

```mermaid
flowchart BT
    m15_5["15·5  Further consequences"]
    m15_4["15·4  Excluded subdivision"]
    m15_3["15·3  Assembly"]
    m15_2["15·2  Numbering closures"]
    m15_1["15·1  Invariant cores"]
    m14_3["14·3  Position orbits"]
    m14_2["14·2  Overlapping injections"]
    m14_1["14·1  Separating marks"]
    m13_4["13·4  Smaller parameters"]
    m13_3["13·3  Refinement histories"]
    m13_2["13·2  Subset families"]
    m13_1["13·1  Coprime actions"]
    m12_1["12·1  Graph labeling"]
    m11_5["11·5  The recurrence"]
    m11_4["11·4  Two cuts"]
    m11_3["11·3  Short order"]
    m11_2["11·2  Cyclic kernels"]
    m11_1["11·1  One partition"]
    m10_2["10·2  Block projections"]
    m10_1["10·1  Translations"]
    m9_5["9·5  Propagation"]
    m9_4["9·4  Root maps"]
    m9_3["9·3  Diagonal links"]
    m9_2["9·2  Individual images"]
    m9_1["9·1  Simple factors"]
    m8_2["8·2  Quotient search"]
    m8_1["8·1  Block restrictions"]
    m7_6["7·6  Affine actions"]
    m7_5["7·5  Tensor coordinates"]
    m7_4["7·4  Heavy positions"]
    m7_3["7·3  Light positions"]
    m7_2["7·2  Alignment"]
    m7_1["7·1  Mixed positions"]
    m6_8["6·8  Summation"]
    m6_7["6·7  Two representations"]
    m6_6["6·6  Small sections"]
    m6_5["6·5  Frame tests"]
    m6_4["6·4  Batch rows"]
    m6_3["6·3  Central quotients"]
    m6_2["6·2  Dimensions"]
    m6_1["6·1  Named positions"]
    m5_9["5·9  Small domains"]
    m5_8["5·8  Radical lifting"]
    m5_7["5·7  Semisimple reduction"]
    m5_6["5·6  Root constraints"]
    m5_5["5·5  Batches"]
    m5_4["5·4  Paths"]
    m5_3["5·3  Rectangles"]
    m5_2["5·2  Simple blocks"]
    m5_1["5·1  Two unit actions"]
    m4_7["4·7  Local actions"]
    m4_6["4·6  Arbitrary rows"]
    m4_5["4·5  Chief series"]
    m4_4["4·4  Simple groups"]
    m4_3["4·3  Sparse families"]
    m4_2["4·2  Wreath products"]
    m4_1["4·1  Records"]
    m3_4["3·4  Perfect subgroups"]
    m3_3["3·3  Solvable actions"]
    m3_2["3·2  Bimodules"]
    m3_1["3·1  Algebras"]
    m2_4["2·4  Short strings"]
    m2_3["2·3  Double cosets"]
    m2_2["2·2  Quotients"]
    m2_1["2·1  Canonical images"]
    m1_2["1·2  Bit cost"]
    m1_1["1·1  Graph input"]
    mR["Sources"]
    m15_4 --> m15_5
    m14_3 --> m15_5
    m13_4 --> m15_5
    m15_3 --> m15_4
    m12_1 --> m15_4
    m15_2 --> m15_3
    m14_2 --> m15_3
    m15_1 --> m15_2
    m13_3 --> m15_1
    m14_2 --> m14_3
    m14_1 --> m14_2
    m13_2 --> m14_2
    m7_6 --> m14_1
    m12_1 --> m13_4
    m13_3 --> m13_4
    m13_2 --> m13_3
    m13_1 --> m13_2
    m11_5 --> m13_1
    m11_5 --> m12_1
    m11_4 --> m11_5
    m11_3 --> m11_4
    m11_2 --> m11_3
    m11_1 --> m11_2
    m9_5 --> m11_1
    m10_2 --> m11_1
    m10_1 --> m10_2
    m7_6 --> m10_1
    m8_2 --> m10_1
    m9_4 --> m9_5
    m9_3 --> m9_4
    m9_2 --> m9_3
    m9_1 --> m9_2
    m8_2 --> m9_1
    m4_6 --> m8_2
    m8_1 --> m8_2
    m4_1 --> m8_1
    m4_6 --> m7_6
    m7_5 --> m7_6
    m7_4 --> m7_5
    m6_8 --> m7_4
    m7_3 --> m7_4
    m3_4 --> m7_3
    m5_9 --> m7_3
    m7_2 --> m7_3
    m4_7 --> m7_2
    m7_1 --> m7_2
    m2_3 --> m7_1
    m3_2 --> m7_1
    m3_3 --> m7_1
    m6_7 --> m6_8
    m6_6 --> m6_7
    m6_5 --> m6_6
    m3_4 --> m6_5
    m6_4 --> m6_5
    m3_2 --> m6_4
    m6_3 --> m6_4
    m6_2 --> m6_3
    m6_1 --> m6_2
    m3_3 --> m6_1
    m5_8 --> m5_9
    m5_7 --> m5_8
    m5_6 --> m5_7
    m5_4 --> m5_6
    m5_5 --> m5_6
    m5_3 --> m5_5
    m5_3 --> m5_4
    m5_2 --> m5_3
    m5_1 --> m5_2
    m3_2 --> m5_1
    m4_7 --> m5_1
    m4_3 --> m4_7
    m4_5 --> m4_6
    m4_4 --> m4_5
    m4_2 --> m4_4
    m4_3 --> m4_4
    m4_1 --> m4_3
    m2_4 --> m4_2
    m4_1 --> m4_2
    m2_3 --> m4_1
    m3_1 --> m3_4
    m2_1 --> m3_3
    m2_2 --> m3_3
    m3_1 --> m3_3
    m2_1 --> m3_2
    m3_1 --> m3_2
    mR --> m3_1
    m1_2 --> m3_1
    m2_1 --> m2_4
    m2_2 --> m2_4
    m2_1 --> m2_3
    m2_2 --> m2_3
    mR --> m2_2
    m1_2 --> m2_2
    m1_1 --> m1_2
```
