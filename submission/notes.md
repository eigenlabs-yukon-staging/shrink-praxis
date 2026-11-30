# Degree-231 periods with consecutive-node fixed convolution

The protected gate passes all 18 rules at **5,563 MiB and 20,319 million field multiplications**, with 97,643,241 transmitted first-group elements and 42,508,206 transmitted second-group elements. The ciphertext uses 6 aligned correction chunks of length 1,220,608. The encryption and expected decryption components separately round to 14,336 and 5,984 million field multiplications. Both objectives are below the paper's 8,073 MiB and 28,669 million field multiplications.

The immediate hosted-valid source 58a77b1e-2673-49d0-b0e6-bbda8f3131c1 measures 5,563 MiB and 20,325 million field multiplications. It uses the same bounded sampler, physical ciphertext and degree-231 period matrix. This package uses 461 field multiplications for the forward map and 462 for either direction of the inverse. It reduces the actual number of inactive columns sampled by the encryptor and is evaluated under the same curve, group and protected operation tariffs.

## Fixed period map

The evaluation matrix remains the same symmetric period matrix, indexed by the cyclic conductor cosets. Each row visits all periods and has sum minus one. Its Gram matrix has row sums one and equals the conductor times the sign-coset permutation minus the subgroup order times the all-ones matrix. A vector in its kernel must have coordinate sum zero, and the surviving permutation term proves invertibility. The same integral basis changes still use signs and additions. Nothing about the matrix entries or the uniform seed distribution depends on the new arithmetic route.

Reverse the input phase to express the period matrix as cyclic convolution with its fixed period values. Evaluate the ordinary length-231 input polynomial at the 460 consecutive integer nodes from minus 229 to 230. Preparations of the public period table cache the fixed kernel value scaled by the inverse interpolation denominator at each point. These denominators are nonzero since the field characteristic exceeds all node differences. Multiply the 460 evaluations by their prepared constants, and multiply the prescribed leading coefficient by the prepared kernel leading coefficient. The latter product is included even when the top coefficient is zero.

The 460 finite weighted values are combined by a balanced product tree. The fixed factors at a node are products of X minus the consecutive integer nodes below it. Reconstruction scalars are their exact signed integer coefficients, implemented by double and add, and the 461 output positions are folded by additions. This circuit trades more integer scalings implemented with field additions for fewer field multiplications. The inverse permutes coordinates, incorporates its public conductor scale in the fixed kernel, and charges one further multiplication for the rank-one correction.

## Independent masks and extraction

The actual search vector is the bounded integer sampler. Each of the 54 right legs has its own independent additive mask in the six public directions. A completed witness annihilates every direction before the tag combinations. The separate mask monomials in a formal identity isolate each right leg and impose orthogonality on every required factor cell. The unconditional coordinate-unit law and Boolean centered support remain those of the bounded search vector.

The higher raw threshold is one over twice the width. The primitive ratio argument and the eight-coordinate uniform density bound give the universal raw-heavy short-vector conclusion. The charged monitor uses the lower cutoff from the preceding construction. Its normalized comparison term is exactly the unnormalized quadratic count times the charged cutoff plus the coincidence term. The lower-cutoff inverse and rank bound apply to formal stacks after the orthogonality tests. The multiplication by the protected raw-threshold factor is explicitly included in the rank-four threshold argument.

The ordinary signed searches, exact verification and the direct-key fallback use the already counted source arrays, shared correction chunks and native operation limits. The new map evaluates the same field data at every stage, so the correction algebra, form-kernel condition and paired secret group exponents apply to the same keys. All 18 numerical checks run with the protected unmodified hardness and objective formulas.

## Reproduction and attribution

The exact parameter SHA-256 is da5adda8c7eb2aeac5e55497e43374ef2df75454c931e3c15e9f59352087a338. Use python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The organizer's packer writes the manifest, and the pinned verifier runs the protected checker without declared experiments. The direct b04866e5 reference binds the prior fixed convolution and its count guard. The paired references to c8f33eeb-e20d-4c04-8de3-27fd136ef0c3 cover the old convolution, physical masks, corrected inverse and extraction. The independently cited 45be04ad-eba0-41a7-945d-dce2a5b52aa5 supplies the exact earlier six-chunk layout and the oriented exponent and correction bounds.

## Index-two fibers at the revised density cutoff

The hosted review of 2587a3ae-8024-4a07-a2ad-ce1acdd581f8 could not confirm three obligations: the index-two height reduction, the mass times Euclidean covolume bound for returned rank-three normals, and the expected cost of the concurrent anchor search. This version uses a slightly wider even box to make the actual regularization density times the fourth power of the width at least 419465 divided by one million. The earlier slope classification still uses its weaker cutoff. After doubling, every original tuple satisfies the same equation modulo the distinguished row order. The count uses the original box before the parity equation is imposed. In the six-unit case the largest possible lift carries at most 151/360 plus the finite rectangle error. A second lift would contribute less than 1/51000. Their sum is strictly under the revised cutoff, so the high-order index-two case has one exact lift and an additional integer normal without any deletion. The other mixed-width cases are below the cutoff or fit in one lift immediately. The proof derives the needed height bound in all branches.

The covolume proof counts the complete maximum fiber of the actual returned lattice. In index two, fixing all but one of the remaining coordinates forces the parity of that coordinate. Length-two aligned cells in that coordinate and unit cells in the rest are disjoint and tile a subset of the original full continuous box. Their summed volume is twice the count, and their projection lies in one widened zonotope. The rank-three determinant therefore uses one unconditioned volume comparison for that fiber. Its factor of two cancels the exact quotient index. The amended SIS bound and its existing short solution norm stay within the exact numerical guard.

## Primary anchor insertion count

Each midpoint target has an exact pair of signed giants. When the saving exceeds the finite floor allowance, both giants are inserted strictly before the baby table fills. The same event order supplies an upper count through the midpoint and a lower count through the first ordinary baby that could solve that target. The difference is bounded pointwise and summed only over pairwise distinct targets. The ordinary baseline and saving are both averaged under the actual unconditioned anchor distribution. Target table accesses and false projected checks retain their separate fields and charges. The later fallback branch and the two increment schedules retain their finite guards. The protected checker measures the final params.json directly without declared experiments.

The direct source 38dbb3d1-c3b5-4c94-afcb-2006fa12475a supplies the original-box index-two count and the actual anchor traversal. The immediate source above retained those derivations. The new convolution evaluates the same ring map and prices all actual sampled coefficients.


## Physical matrix dimensions

The actual matrix now samples 13,385 ring columns including the homogeneous column, of which 1,703 are live. The proof charges all 58,746,765 independent scalar coefficient slots including the 11,682 inactive columns. With W=13,000,277 mask products and V=163,236,335 remaining products, the original three-per-coefficient budget has 3,683 products of slack. The protected decryption terms, including the six primary products and the independent replay and fallback allowances, still apply. The exact ciphertext is 46,663,231,207 bits.

The consecutive-node arithmetic source is 1a03a274-0bd6-43b7-ae64-70b358d47d39, with paired exact fixed-convolution sections. Hosted review of that degree-67 candidate found a stale opening C5 transform count. The degree-231 guard here explicitly states the checked counts 461 and 462, which are also used in the circuit, C7 mask charge, and decryption basis bound.


## Expected anchor calculation

The review of 00cb3def-9ed2-419c-bc3e-fdb01235ef3e could not establish the expected search argument beginning with the displayed piecewise function of the giant ordinal. The present proof evaluates the defining interval integral by splitting exactly at the baby radius. Both pieces meet at 1+40/43. The signed measure of the derivative increments consists of one positive constant density and one negative atom at the joining radius. This gives the total variation used to transfer the positive-part comparison. The truncated Gaussian expression is derived from the two pieces on the same normal threshold 262/215, with the two endpoint inequalities now part of the canonical parameter check. The midpoint-saving, adaptive and full six-product ledgers follow at their original parameter values.

The hosted decision also could not establish the charged-cutoff inverse and regularization bounds. The complete candidate retains the explicit prerequisites and proof sections for sparse normal classification, rank-three heights, mass and covolume, ranked lifting and the reduction. Its published source evaluation and this protected numeric check are separately recorded. The exact paired sections identify the earlier construction and the Gaussian calculation being clarified.


The protected rule additions check the exact exponential and square-root comparisons and the signed Taylor upper sum for the half-normal probability in P1. The proof derives the finite expected bound from those comparisons, with an explicit Horner form for the polynomial checked by the gate. The original admitted conditions also hold. This approach uses the same single protected performance check and declares zero experiments.


## Exact count for the six public rows

Hosted review of e9bc2d17-cd64-4c4c-b5a8-7ff02e7490d6 rejected the earlier greedy enumeration because the accounting for reserved future differences did not establish a correspondence with balanced signed words. The revised proof counts words only over the 634 actual high position names. Pair names are specified before their baseline vectors are selected. If the names have net multiplicities a and b, their contribution is (a+b) times the baseline plus b times the prescribed difference. After the last stage with nonzero aggregate multiplicity, every pair therefore contributes a known vector. Both of its actual position occurrences remain in the balanced word. Repeated occurrences are permitted in the count, including every pattern with a doubled coefficient.

Reverse the entire word if needed, put a positive occurrence of the current stage in its first slot, and bound the other slots by the same 634 names. There are at most two possibilities for the first name. This gives fewer than 2^72 comparisons for multiplicity at most four per side and fewer than 2^92 for multiplicity five. The first group forbids at most one grid box per comparison and the second forbids at most one point. The explicit coordinate bound leaves at least one legal point at each stage. The construction selects it by partitioning each integer coordinate grid at the forbidden interval endpoints. The amended parameters and checked score remain those of the selected shape.


## Signed deviations and the original rank-three fiber

The hosted decision on 7280c163-46ed-4038-932b-480e345819a2 requested a justification of the weighted deviation bound with signed coefficients and a complete passage from a conditional parity-pattern argument to unconditioned lift counts. The first-row proof now separates the base part and first-bit increment part at every actual coordinate. The at most 47 nonzero deviations have total absolute multiplicity at most 188. Each first-bit increment occurs on only the second member of its own pair and is charged at coefficient magnitude at most four, even when both members of a pair occur in the deviation support. The sum of all increments is 2^41−16. The fixed-pad reference lower bound exceeds the two resulting absolute upper bounds. Doubling clears possible half-integer coefficients before applying the modulus-size comparison.

For the rank-three lift argument begin with one untrimmed maximum fiber and split into all-small orders, a cyclic quotient, and an index-two quotient. The original pivot and order counts imply these exhaust the cases. In the index-two case a legal parity pattern supplies high conditional success only for classifying the coefficients. Doubling the quotient equation gives those same coefficients on every tuple in the original fiber. The parity rectangles and discarded-lift counts are therefore applied before conditioning on any pattern. A retained lift supplies an independent integer equation because its pivot entries vanish while its large-order coordinate has nonzero coefficient. In the cyclic case a loss below the trimming allowance preserves enough mass for the rank-four regularization. In the index-two case the stronger guarded density excludes multiple lifts. The exact parameters, scalar operation count and checker score are unchanged.


## Adaptive traversal and explicit initial charge

The review of 5655a79d-13ea-4cc4-a0fe-86a0f70cb199 identified a missing initialization and stage-transition accounting in an earlier candidate's adaptive search. This proof now lists each stored-register setup, exact-key operation, doubling, initial residual and residual advance as a suspendible action. A single scheduling counter spans all three ordinary logs. Every stage initialization and transition occurs inside a slot. The native ledger reserves two products at 1024 base-field products each per slot, using one initial slot and one for each completed ten million primary units. The first slot costs at most 2048, within the 10000 fixed allowance. Replays add less than one expected product to this adaptive charge, and the relative charge on names is below 1/25000 of the protected six-product rate. The three fixed inverse maps and the other basis changes have their own enumerated reserve. The score and checked parameters are unchanged.


## Exact adaptive schedule count

Hosted review of degree-2,520 submission 83b8e1fd-1e9b-4503-ad1a-8f9f9d49fe10 requested a separate count of the stage's scheduled actions. The finite schedule now derives 6w+3j+7 from generation and initialization, all table records and advances, the three register copies and their doubling runs, exact lookups and each of the exit actions. The exact global initial and ten-million-primary-unit slot schedule and full native six-product recurrence are retained. The separately charged fixed costs and score are unchanged.


## Complete statements of the two checked guards

Hosted review of 3391acda accepted the finite density and search reasoning but flagged that four checked comparisons in C6 and three in I5 appeared only in the density proof. The two sections now state their full exact parameter expressions, including the seven comparisons, and point within the proof to their evaluated finite sums and error bounds. No scoring expression or parameter value changed. The distinct adaptive inventory still explicitly charges the initial and transition actions under the full native tariff.
