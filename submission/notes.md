# Degree 4,294 with a quadratic form tower and determinant-bounded volume

The exact gate passes all 18 rules at 5,465 MiB and 21,813 million field multiplications. The ciphertext has 45,843,723,200 bits, with 89,742,608 G1 and 44,842,490 G2 elements. Encryption and expected decryption round to 14,328 and 7,485 million. The Euclidean Module-SIS calculation reports 103.723 bits at block size 246. The refined order bound saves 4 million multiplications from the previous same-size calculation.

The coefficient order has degree 27 at prime conductor 3,673. The period subgroup has order 136, and the proof gives complementary powers and the residue test for the protected prime. There are 159 matrix rows, giving unrolled rank 4,293 and one independent nonmatrix slot. Each new seed-oracle position returns a uniform tuple directly in the public simultaneous period evaluation order. Bijection with the integer coefficient basis preserves the native programming law. The packed Boolean coordinates and tags have the same Euclidean norm as before. The narrower sampler width 1,525,908,867,881,631 satisfies the checked density, trimming and Module-SIS conditions.

## Form field and exact polynomial work

Fix a degree-2,147 seed by the full Frobenius criterion with proper-prime-index exclusions at 19 and 113. Choose a full-degree nonsquare seed constant with the displayed Frobenius tests. A primitive element passes, so this selection exists. A quadratic extension defined by the square root of the chosen constant has degree 4,294 over the scalar field. The form generator has all lower polynomial-modulus coefficients in even degrees, and the half-turn fixes the seed and negates the generator. Each adjacent Frobenius conjugation preserves parity and is represented by two fixed 2,147-by-2,147 blocks. The choices and stored coefficients are independent of the witness and ciphertext.

Apply each fixed linear map using consecutive input pairs, using the shared pair term once across its output rows, and charging one product per last input and row. A map or its transpose has a 4,613,902-product bound. Evaluating both conjugation bases costs 9,227,804 products against the stated 2,149-times-degree allowance. The Frobenius images used by decryption are closed under the addition of the three Boolean tag directions, so two conjugations of each of four base form vectors supply all eight variants.

For dense even-modulus reductions, reverse the input and the monic divisor, multiply the reversed input by a precomputed inverse series, and truncate to the quotient length. Reverse back and subtract the divisor times the quotient to obtain the remainder. Both convolutions have one fixed factor and use exact power-of-two transforms. The two-pass reduction costs at most 524,288 products below degree twice the form degree and 1,114,112 below three times the form degree. Reversing the edges of the linear circuit gives its transpose with the same multiplication bound. The actual mixed cancellation compiler charges 10,723,642 and 7,213,611 products for its two fixed circuits including the optional inversion, within the checked scalar ledger.

## Grid and correction arrays

The grid uses 113 left digits and 19 right digits in each of three families. Ordinary left powers are multiples of 38 and all conjugated left exponents stay even, so they are at most 4,292. The greatest possible right degree is 4,293. The six mask lengths are 4,293, 12,879, 8,585, 12,879, 8,585 and 8,622. They total 55,843. The even ranges are the exact quotient lengths after division by the form modulus. The three distinct even Laurent grades retain the three field ties. The consecutive adjoining exponents retain the Moore spanning argument, and the quadratic key-weight rank proof uses that the double exponent has gcd two with 4,294.

The combined QAP baseline divides by the singleton vanishing factor, with the zero key corner handled by the original tag selector. Split coefficients by residue modulo 2,048. For nonzero residues publish one combined right list per chunk. Recover the sparse quotient by the fixed reversed reciprocal convolution in the subgroup variable. There are 17 chunks of width 432,128. Their largest shift is 6,914,048. Its source degree after the singleton vanishing factor is 7,305,746, before leg and scale factors, including the admitted padded positions.

The two tag directions share one G1 witness sum and occupy sparse right source classes divisible by the full vanishing polynomial. Cellwise right-operand addition reduces the number of weighted sums for the two directions. The mixed cancellation is a linear functional of the baseline and the half-sum of the tag directions. Its extra transmitted values expand into the existing mask basis after conditioning on the seed. The amended exponents retain the first-right extraction records and charge all actual labels to the coincidence estimate.

## Charged operations

The exact matrix has 159 rows and 27,261 packed nonconstant columns, with ordinary width 15 and 17,163 columns shortened to 14 positions. The total checked encryption scalar ledger is 351,103,496 products against 351,107,298 allowed. The expected decryption charges 22,334,424 G2 additions, 538,961 G2 MSM points and 996 pairings, in addition to the protected fixed multipliers and logarithm search. The full scalar computation including QAP transforms, bounded matrix conversion, dense-weight paths and mask divisions is at most 668,963,041 products, within the protected 632-million baseline plus the actual checked matrix allowance.

## Pointwise rank-three volume certificate

The admitted integer suffix-order cap of H3 gives the tighter normalized upper bound V = 1666667/10000000. The packer checks that bound against the exact H3 expression and the revised sampler. The finite interval argument below uses this cap. The maximum fiber gives disjoint boxes after centering each populated suffix tuple with widths equal to its step orders. These orders account for the lattice index in the rectangle expansion. The enlarged pivot cube contributes a positive diagonal correction to the Gram matrix, so its determinant comparison retains a subtraction term in the bound on the probability times the covolume.

Write the normalized sum of the suffix orders as u, with u at most V = 1666667/10000000. For each u, the positive determinant correction retains a lower term linear in u. Its coefficient comes from K = 10814239/10000000, whose cube is strictly smaller than the square of T times V, with T = 1349507/200000. The residual upper function is increasing because the derivative of the positive term is at least 16/3, and the derivative of the subtracted term is at most K times (4 + 3V), which is at most 16/3. Evaluating at V and comparing exact rational powers gives C3 = 107947/25000. This uses the same scalar algorithms, ciphertext slots and unit prices as the preceding construction. The recomputed narrow sampler has width 1,525,908,867,881,631.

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

Submission 1fe246b4-7aa2-47d5-8a2b-94c7acd90bef. Direct degree-4140 compiler and comparison. Adapts its merged correction, exact masks and paired Frobenius compiler to a different grid and taller seed. Supplies the smaller hosted both-improving reference.

Submission c79ce6d4-4840-4de9-b944-e2b334d48773. Hosted determinant-aware density comparison. Uses its positive Gram determinant factor and explicit rational exponential majorant with retuned constants.

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission f790f405-3a37-4808-92ec-22705fc38bfd. Hosted degree-4284 determinant implementation. Reuses its pivot-box Gram determinant argument and recomputes the rational branch bounds and compiler allocation for this field shape.

Submission b04e6982-65e4-4017-8cf6-396e6f47f214. Published hosted compiler-feedback packet. Makes both weighted row functionals explicit and substitutes them into the counted right-factor compiler. The earlier packet was rejected.

Submission e85f7719-9bbb-4c5a-b649-3a19a56e3645. Hosted explicit packed mask compiler. Uses its row-function pullback and expanded right exponent identities with this packet’s field, ring and ledger constants.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is efec7a5450dd9ade288287ea30945f7bcfd9385d44fd691f67925d2520c7a6ab. The packer writes the bound manifest with no declared experiments.
