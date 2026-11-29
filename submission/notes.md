# Degree 4,218 with a degree-six form tower over a degree-703 seed

The exact arithmetic gate passes all 18 rules at 5,404 MiB and 25,308 million field multiplications. The ciphertext has 45,331,115,516 bits, with 87,739,092 G1 and 44,839,148 G2 elements. Encryption and expected decryption round to 14,156 and 11,152 million multiplications. The Euclidean Module-SIS calculation reports 103.710 bits at block size 246. This retuning saves 4 million multiplications from the prior exact calculation at the same size.

The coefficient order has degree 31 at prime conductor 23,623. The period subgroup has order 762, and the proof gives complementary powers and the residue test for the protected prime. There are 136 matrix rows, giving unrolled rank 4,216, the homogeneous slot and one zero pad. Each new seed-oracle position returns a uniform tuple directly in the public simultaneous period evaluation order. Bijection with the integer coefficient basis preserves the native programming law. The packed Boolean coordinates and tags have the same Euclidean norm as before. The narrower sampler width 3,514,977,264,912,307 satisfies the checked density, trimming and Module-SIS conditions.

## Form field and exact polynomial work

Fix a degree-703 seed by the full Frobenius criterion with proper-prime-index exclusions at 19 and 37. Choose a full-degree seed constant with full primary order at 2 and 3 with the displayed Frobenius tests. A primitive element passes, so this selection exists. The degree-six binomial extension defined by the chosen constant has degree 4,218 over the scalar field. The form generator has all lower polynomial-modulus coefficients at multiples of six, and the half-turn fixes the seed and negates the generator. Each adjacent Frobenius conjugation preserves residues modulo six and uses six fixed 703-by-703 blocks. The choices and stored coefficients are independent of the witness and ciphertext.

Apply each fixed linear map using consecutive input pairs, using the shared pair term once across its output rows, and charging one product per last input and row. A map or its transpose has a 1,486,842-product bound. Evaluating both conjugation bases costs 2,973,684 products against the stated 705-times-degree allowance. The Frobenius images used by decryption are closed under the addition of the three Boolean tag directions, so two conjugations of each of four base form vectors supply all eight variants.

For dense even-modulus reductions, reverse the input and the monic divisor, multiply the reversed input by a precomputed inverse series, and truncate to the quotient length. Reverse back and subtract the divisor times the quotient to obtain the remainder. Both convolutions have one fixed factor and use exact power-of-two transforms. The two-pass reduction costs at most 524,288 products below degree twice the form degree and 1,114,112 below three times the form degree. Reversing the edges of the linear circuit gives its transpose with the same multiplication bound. The actual mixed cancellation compiler charges 4,469,146 and 4,084,497 products for its two fixed circuits including the optional inversion, within the checked scalar ledger.

## Grid and correction arrays

The grid uses 111 left digits and 19 right digits in each of three families. Ordinary left powers are multiples of 38 and all conjugated left exponents stay even, so they are at most 4,216. The greatest possible right degree is 4,217. The six mask lengths are 4,217, 12,651, 8,433, 12,651, 8,433 and 8,470. They total 54,855. The even ranges are the exact quotient lengths after division by the form modulus. The three distinct even Laurent grades retain the three field ties. The consecutive adjoining exponents retain the Moore spanning argument, and the quadratic key-weight rank proof uses that the double exponent has gcd two with 4,218.

The split QAP keeps separate quotient and remainder ciphertext classes. It uses 10 quotient chunks and 9 remainder chunks, each of width 387,072. The last respective shifts are 3,483,648 and 3,096,576. The quotient degree before leg and scale factors is bounded by 7,340,562. The corresponding remainder source degree is bounded by 3,488,274, including the covered padding. The proof gives the scalar identity used for each direction and shows how the verifier's marked right records retain the original field ties.

For mask construction, separate the ordinary monomial arrays from the conjugate arrays. A fixed linear map assembles each conjugate array from the leg weights. Group the left-only conjugations by right label and even left residue modulo six, and group the right-only conjugations by left label and right residue. For the products of both conjugates, group by the sum of the two residue representatives and precompute those coefficient tables. Sharing the input-pair product across rows charges 2,287,211, 1,718,835 and 2,972,982 products for the three kinds of arrays. Exact FFTs and the three dense even quotient divisions then give at most 12,598,740 products per mask combination. At most three full combinations are used. All coefficient tables depend only on public parameters.

The total checked encryption ledger is 315,372,586 products against 315,377,880 allowed. The matrix uses 24,934 nonconstant columns at nominal width 16, with 7,188 shortened by one position. The separate QAP baseline, tag directions and residue divisions cost at most 667,331,223 products in decryption. With weights, mask combinations, the shifted mixed vector, matrix conversion and two inversions, the full scalar bound is 732,786,159 products. The checked matrix floor of 102 million gives an allowance of 734 million against that bound. The expected decryption reports 1000 pairings under the protected group-operation tariff.

## Pointwise rank-three volume certificate

The maximum fiber gives disjoint boxes after centering each populated suffix tuple with widths equal to its step orders. These orders account for the lattice index in the rectangle expansion. The enlarged pivot cube contributes a positive diagonal correction to the Gram matrix, so its determinant comparison retains a subtraction term in the bound on the probability times the covolume.

Write the normalized sum of the suffix orders as u, with u at most V = 10583/2000000. For each u, the positive determinant correction retains a lower term linear in u. Its coefficient comes from K = 10035363/10000000, whose cube is strictly smaller than the square of T times V, with T = 47496417/250000. The residual upper function is increasing because the derivative of the positive term is at least 16/3, and the derivative of the subtracted term is at most K times (4 + 3V), which is at most 16/3. Evaluating at V and comparing exact rational powers gives C3 = 286611/100000. This uses the same scalar algorithms, ciphertext slots and unit prices as the preceding construction. The recomputed narrow sampler has width 3,514,977,264,912,307.

## Sources and reproduction

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Seed tower and mixed cubic field identity. The form compiler uses its fixed Frobenius block and correction template with the exact new block sizes.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Aligned correction and shared direction arithmetic. Uses compatible polynomial support and weighted target identities in the new grid.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six grades, direct QAP and Euclidean inverse. Retains the six-grade comparison, split correction derivation, and centered box inversion.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Specializes its integral unit basis, split evaluation and exact coefficient transposes.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled masks and independent even-grade comparisons. Retains the pooled mask and separated field ties.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid compiler. Uses the source-leg grid and mixed polar transform indexing.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed tuples and published proof feedback. Uses its literal native oracle law and proves all tower claims for every accepted public choice.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle. Uses its exact cube expansion, normal mass bound and stable inverse interface.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted rectangle bound and finite compiler. Specializes its finite QAP and coefficient calculations to the new tower and grid.

Submission 7a1ab31d-068f-4089-bb33-20249a334376. Published feedback on packing and quadratic rank scope. Uses the concrete reviewer findings to bind ell and the Targets key-weight rank estimate to the actual admitted form and coefficient dimensions.

Submission 1fe246b4-7aa2-47d5-8a2b-94c7acd90bef. Direct degree-4140 compiler and comparison. Reuses its exact mask accounting and paired Frobenius compiler with a different form field. Supplies the smaller hosted both-improving reference.

Submission d9054c52-61f6-4180-a71a-808ff24e326f. Published degree-4218 split comparison. Retains separate quotient and remainder classes and compares the new field and scalar implementation to its measured point.

Submission c79ce6d4-4840-4de9-b944-e2b334d48773. Positive determinant bound for rank-three fibers. Retunes both rational branch inequalities to this narrower cutoff and coefficient order.

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission f790f405-3a37-4808-92ec-22705fc38bfd. Hosted degree-4284 determinant implementation. Reuses its pivot-box Gram determinant argument and recomputes the rational branch bounds and compiler allocation for this field shape.

Submission b04e6982-65e4-4017-8cf6-396e6f47f214. Published hosted compiler-feedback packet. Makes both weighted row functionals explicit and substitutes them into the counted right-factor compiler. The earlier packet was rejected.

Submission ba5fe0fc-ceb4-45ea-a8c7-4917724e01db. Hosted degree-4218 dense compiler. Reuses its period-evaluation transpose and dense reciprocal field circuit, with the present independently stated scope and exponents.

Submission e85f7719-9bbb-4c5a-b649-3a19a56e3645. Hosted explicit packed mask compiler. Uses its row-function pullback and expanded right exponent identities with this packet’s field, ring and ledger constants.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is b624f6f5d090332b729dc0395f19769a2548b4efd2595a27a0620d9bd90e9905. The packer writes the bound manifest with no declared experiments.
