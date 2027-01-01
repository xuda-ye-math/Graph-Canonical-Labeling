---
namespace: 1_model/2_machine
imports:
  - 1_target.md
---

# Bit costs and calls to other procedures

At several points a subroutine is used before its cost has been bounded. We distinguish what the caller computes from the requests it sends to that subroutine.

<a id="1_model/2_machine::def::size"></a>`def::size` << [1_model/1_target::def::uniform](1_target.md#1_model/1_target::def::uniform)

**Definition (Size, degree parameter and local costs).**
The size $N$ is at least $16$. It counts the bit lengths of the explicit inputs, the degrees of all permutation covers, the sizes of explicitly acted-on sets, the dimensions of all displayed spaces, and the values of the parameters in the bound. Include the characteristic $p$ at value for calculations over a finite field, and its absolute degree. It suffices to add these quantities. Orders of groups given by generators are written in binary. A separately listed family of groups is charged by the sum of its list lengths.

For group problems with parameter $d\ge5$ put

$$
       r_d=\lceil\log(d+2)\rceil,\qquad Q_d=2^{r_d^2}.
$$

Take $N\ge d+2$ on these inputs. The group calculation in a graph algorithm uses the measured value $D$ from [padding](1_target.md#1_model/1_target::lem::padding). A local cost polynomial in $Q_dN$ means a bound $c(Q_dN)^a$ with absolute positive integers $c,a$. Bounds in other parameter regimes will be stated explicitly.

Arrays, tuples, finite sets and subspaces have ordered coordinates. Use length-prefixed binary encodings internally, lexicographic order on words, the sorted list without repetitions for a finite set and the reduced row echelon basis for a subspace. Arithmetic in a given field uses its fixed prime-field coordinates. Multiplication tables, repeated squaring and linear systems give bit costs polynomial in the explicit field and matrix sizes. All algorithms and all tie-breaking rules are deterministic.

---

<a id="1_model/2_machine::def::request"></a>`def::request` << [def::size](#1_model/2_machine::def::size)

**Definition (Calling another procedure).**
A request names the fixed problem data and the moving input. A procedure for canonical images must use one rule on all calls with the same fixed data. The selected image is invariant on each orbit. A valid answer can include additional information, such as an arbitrary transporter to that image. The caller must remain correct for every choice of that information.

Record the local work $w$, number $b$ of calls and maximum request size $h$ on every execution, including repeated calls. Charge the caller for forming the requests, using the replies and returning its own answer. Charge each callee for writing its reply. Count each occurrence separately, even if later calls depend on earlier replies.

---

<a id="1_model/2_machine::lem::accounts"></a>`lem::accounts` << [def::size](#1_model/2_machine::def::size), [def::request](#1_model/2_machine::def::request)

**Lemma (Substitution and size control).**
If each call is replaced by a routine of local cost at most $w'$ and at most $b'$ further requests of size at most $h'$, the new bounds are

$$
                        w+bw',\qquad bb',\qquad h'.
$$

A fixed number of substitutions preserves polynomial local cost in $Q_dN$ provided all intermediate inputs have size polynomial in $Q_dN$. A polynomial bound on the number of further requests in a smaller parameter requires the corresponding count bounds in that parameter.

**Proof.**

Fix the installed canonical rules and follow the first execution, inserting the actual computation at each call. Its answer is valid for the continuation that is reached. Summing the inserted costs and concatenating their lists of calls gives the claimed expressions. For a final solver of cost $T$, add $\sum_i T(q_i)$ on the actual questions $q_i$.

A fixed composition of polynomial bounds is polynomial with absolute exponent. Before a repeated substitution one may encode a new instance using its own explicit coordinates and retain the changes of coordinates in the caller. For example, three lists of at most $(s+1)^2$ permutations on $s$ points and one further permutation occupy $O((s+2)^3\log(s+2))$ bits. If these data and a parameter suffice, neither the previous cover nor a program for reconstructing its elements is part of the next request. $\blacksquare$

---

<a id="1_model/2_machine::lem::paths"></a>`lem::paths`

**Lemma (Bounding the size of a computation tree).**
In a finite rooted tree of height $h$, split a unit weight at the root among the children at each vertex in positive proportions summing to one. If every path from root to leaf has $\sum\log(1/q)\le B$ over its successive proportions $q$, there are at most $2^B$ leaves and at most $(h+1)2^B$ vertices.

**Proof.**

A leaf has weight equal to the product of its proportions, hence at least $2^{-B}$. The sum of leaf weights is one, by applying the splitting identity at successive levels. Each vertex occurs on a root-to-leaf path. Count it once for each such path to get the upper bound. Equal shares at a split into $k$ children cost $\log k$ on a path. $\blacksquare$

---

<a id="1_model/2_machine::lem::execution"></a>`lem::execution` << [1_model/1_target::def::uniform](1_target.md#1_model/1_target::def::uniform), [def::size](#1_model/2_machine::def::size), [def::request](#1_model/2_machine::def::request)

**Lemma (Realization by one bit machine).**
A closed deterministic computation specified by a finite list of these algorithms, using explicit bit strings, finite tables, stacks and subroutine frames, can be implemented with polynomial overhead in its total bit budget $B$ including data movement.

**Proof.**

Give every frame and table a serial number in order of allocation. Keep a stack of return addresses in the finite program and of the numbers for the live frames. An elementary step that creates, copies or scans a word pays for its bits. There are at most $O(B+1)$ occupied bit entries and allocation records over the computation, apart from fixed program data. Even a linear search in the list of address-value pairs on stacks, comparing the encoded frame numbers and addresses bit by bit and interpreting missing entries as zero, costs a fixed polynomial in $B+1$.

Apply this simulation once to the closed execution. A fixed power of $Q_d^a N^b$ changes only its absolute exponents. In the cost proofs we therefore sum actual local work through the recursion before applying a machine simulation. $\blacksquare$
