---
namespace: 13_refinement/3_history
imports:
  - ../1_model/1_target.md
  - ../1_model/2_machine.md
  - ../2_groups/2_quotients.md
  - ../11_bounds/5_selection.md
  - 2_moments.md
---

# A history of refinement and splitting

Splitting a color class introduces singleton classes. It does not supply a canonical order on them. We keep the permutations of the new singletons until further data constrain them.

<a id="13_refinement/3_history::def::threshold"></a>`def::threshold` << [1_model/1_target::def::instance](../1_model/1_target.md#1_model/1_target::def::instance)

**Definition (A rooted refinement process).**
Give a nonempty graph $B$ on $b$ vertices fixed ordered vertex colors, distinguish one vertex $r$ by a separate mark and fix an integer $0\le t\le b$. Start with the partition by color and mark. Perform the following operations.

1. **Refinement.** In one round replace each class by its partition according to all neighbor counts into the old classes. Repeat to stability. A partition is stable if no class is split in such a round.
2. **Splitting.** At stability replace every class of size at most $t$ simultaneously by its individual singletons. Each singleton retains its parent. Classes of size greater than $t$ are unchanged. Return to refinement if the partition changed.

Stop with success as soon as all classes are singletons. Stop with failure if a stable nondiscrete partition is unchanged by splitting. Thus $t=0$ allows refinement alone. This is the rooted version of the procedure of [Neuen](../references.md#references::ref::Neuen), with the threshold-zero convention specified here. There are at most $b-1$ changes. Write $t(B,r)$ for the least successful threshold, which exists since $t=b$ succeeds.

---

<a id="13_refinement/3_history::def::history"></a>`def::history` << [def::threshold](#13_refinement/3_history::def::threshold)

**Definition (A layered structure on the successive classes).**
Store one layer for the initial classes and one for each round or simultaneous split that changes the partition. Include a child even for an unchanged class. Each layer records the sizes of its nodes, and the first layer records the original colors and the root mark. Each new layer records the operation and a surjection from its nodes to their parents in the preceding layer. For a refinement round record also, for each child $C$, the counts

$$
               a_C(j)=|N_B(v)\cap j|,\qquad v\in C ,
$$

for every old node $j$. A splitting step adds no counts. A history isomorphism consists of bijections at every layer preserving all this information, transporting the count coordinates along the preceding bijection. The parent maps are surjective, so any automorphism is determined by its action on the last layer.

Our state consists of a canonical numbered history, an isomorphism from the actual history onto it and its full automorphism group $K$ given on the last layer. For the local costs, rank the distinct colors occurring in $B$ in their prescribed order, using at most $b$ ranks in $[b]$. The caller keeps the dictionary of original names and accounts separately for conversion and restoration. Use compressed generating lists on at most $b$ nodes, and number zero for the singleton containing the root at each layer. A history need not determine the edges of $B$.

---

<a id="13_refinement/3_history::lem::round"></a>`lem::round` << [def::threshold](#13_refinement/3_history::def::threshold), [def::history](#13_refinement/3_history::def::history), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Lemma (One refinement round under the previous group).**
Fix $d=\max\{5,t\}$ and write $I$ for the current numbered last layer. If $K\in\widehat\Gamma_d$, a proper refinement round updates the state with a group in the same class in $(Q_d(b+2))^{O(1)}$ bit operations for local color ranks in $[b]$.

**Proof.**

For each new class $C$ with parent $i_C$ form the subset

$$
              \{(0,i_C),(1,|C|)\}
               \ \cup\ \{(2,j,a_C(j)):j\in I\}.
$$

The three tags specify disjoint domains. Sizes range from one to $b$ and counts from zero to $b$. The action of $K$ moves just the layer names $i_C,j$. There are $O((b+2)^2)$ domain points. Two children of one parent have different profiles, so the subsets are distinct.

The current identification with the numbered history can vary only by $K$. It carries the whole family into one orbit under the specified action. Use [families](2_moments.md#13_refinement/2_moments::thm::families) on these subsets and apply the witness to the old identification, lifting to earlier layers by the parent maps. Sort the resulting records, putting the root first. This gives the new numbered layer and the image of each actual child.

Every member of the family stabilizer in $K$ extends uniquely to the children, by distinctness. Conversely every history automorphism restricts to this stabilizer. Its action on the new layer is faithful by the parent surjection. Thus the new group is isomorphic to a subgroup of $K$ and lies in the stated class by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure). Compress the generators by [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). There are at most $b$ children and all arrays have polynomial length, giving the bound. $\blacksquare$

---

<a id="13_refinement/3_history::lem::children"></a>`lem::children` << [def::threshold](#13_refinement/3_history::def::threshold), [def::history](#13_refinement/3_history::def::history), [2_groups/2_quotients::def::factors](../2_groups/2_quotients.md#2_groups/2_quotients::def::factors)

**Lemma (One simultaneous split).**
A splitting step updates the state in polynomial time. For $d=\max\{5,t\}$ it preserves membership in $\widehat\Gamma_d$.

**Proof.**

Write $c_i$ for the size of parent $i$ in the last layer $I$. Give it $c_i$ singleton children if $c_i\le t$ and one child otherwise. Use the parent order followed by local serial numbers, with the root first. Number the actual children of each split class by any bijection to its serial numbers. The resulting numbered structure is fixed because the new layer records only sizes and parentage.

Every element of $K$ preserves parent sizes and extends by preserving local numbers. An automorphism fixing the old layer may permute the children independently at each split parent. Therefore the full new group is

$$
                   \left(\prod_{i\in I:\ c_i\le t} S_{c_i}\right)
                                \rtimes K .
$$

The action on children is faithful. Changing any temporary numbering is absorbed by the indicated product. Use adjacent transpositions and the lifted generators of $K$, followed by compression using [presentation](../2_groups/2_quotients.md#2_groups/2_quotients::lem::presentation). The group remains in the class by [closure](../2_groups/2_quotients.md#2_groups/2_quotients::lem::closure), without enumerating the product. $\blacksquare$

---

<a id="13_refinement/3_history::prop::rooted_history"></a>`prop::rooted_history` << [def::threshold](#13_refinement/3_history::def::threshold), [def::history](#13_refinement/3_history::def::history), [1_model/1_target::def::labeling](../1_model/1_target.md#1_model/1_target::def::labeling), [1_model/2_machine::def::size](../1_model/2_machine.md#1_model/2_machine::def::size)

**Proposition (Canonical labeling from a successful history).**
Fix a successful threshold $t$. Supply the local ranks of the colors in $[b]$ in their prescribed order and retain the original dictionary at the caller. For this fixed $t$, a deterministic algorithm returns a canonical labeled copy with root zero, a witnessing labeling and generators of the full root- and color-preserving automorphism group in $(Q_d(b+2))^{O(1)}$ bit operations, where $d=\max\{5,t\}$.

**Proof.**

Sort the initial classes by color and mark, putting the root first. The starting group is trivial because all initial class names differ. Apply [round](#13_refinement/3_history::lem::round) and [children](#13_refinement/3_history::lem::children) through the proper changes. Omitting a round that changes nothing is invariant under isomorphism. The success condition gives a last layer of singleton nodes, hence a bijection from the vertices to the numbered layer.

Every isomorphism of the input rooted colored graphs induces a history isomorphism, as follows by induction from preservation of counts and class sizes. Transported by the two final identifications, it therefore acts in the same last-layer group $K$. Choose the actual adjacency string on ordered vertex pairs under $K$ using [strings](../11_bounds/5_selection.md#11_bounds/5_selection::thm::strings). Compose the vertex labeling with the returned element. Root and vertex colors are determined by the history. Isomorphic inputs thus give the same labeled graph, and the result is reached by the specified map.

Every member of the target stabilizer preserves the colors, root and adjacency. Conversely every rooted colored automorphism of the chosen copy pulls back to a rooted colored automorphism of the input graph and therefore preserves the chosen history. It belongs to that stabilizer. Pull the generators back to the input and compress them. There are at most $b-1$ changes and each new call uses a permutation group on at most $b$ nodes with a compressed generating list. All other data have polynomial length in $b+2$, giving the claimed bound. $\blacksquare$

---

<a id="13_refinement/3_history::rem::cycle"></a>`rem::cycle` << [def::threshold](#13_refinement/3_history::def::threshold), [def::history](#13_refinement/3_history::def::history)

**Remark (Why the final string matters).**
In a five-cycle with one marked root and uniform vertex color, refinement gives two pairs at distances one and two. At threshold two, splitting both pairs gives a discrete last layer with history group $S_2\times S_2$. The edges between the pairs are a matching. Preserving that matching allows just the identity and the simultaneous exchange. Thus [rooted_history](#13_refinement/3_history::prop::rooted_history) must retain the final adjacency test even for a discrete history.
