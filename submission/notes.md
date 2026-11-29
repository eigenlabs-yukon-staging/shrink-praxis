# Degree 4,218 with a degree-six form tower over a degree-703 seed

The exact arithmetic gate gives 5,417 MiB and 23,800 million field multiplications, with all 18 rules passing. The ciphertext contains 45,439,456,248 bits, including 88,151,256 G1 and 44,845,474 G2 elements. Encryption and expected decryption round to 14,186 and 9,614 million multiplications. The Euclidean Module-SIS estimate is 103.710 bits at block size 246. Both values improve the paper's scores by 2,656 MiB and 4,869 million multiplications respectively. The hosted degree-4,212 reference used 5,416 MiB and 24,085 million multiplications. This point uses 1 extra MiB and saves 285 million multiplications.

The coefficient order has degree 31 at prime conductor 23,623. The period subgroup has order 762, and the proof gives complementary powers and the residue test for the protected prime. There are 136 matrix rows, giving unrolled rank 4,216, the homogeneous slot and one zero pad. Each new seed-oracle position returns a uniform tuple directly in the public simultaneous period evaluation order. Bijection with the integer coefficient basis preserves the native programming law. The packed Boolean coordinates and tags have the same Euclidean norm as before. The narrower sampler width 3,519,252,418,769,567 satisfies the checked density, trimming and Module-SIS conditions.

## Form field and exact polynomial work

Fix a degree-703 seed by the full Frobenius criterion with proper-prime-index exclusions at 19 and 37. Choose a full-degree seed constant with full primary order at 2 and 3 with the displayed Frobenius tests. A primitive element passes, so this selection exists. The degree-six binomial extension defined by the chosen constant has degree 4,218 over the scalar field. The form generator has all lower polynomial-modulus coefficients at multiples of six, and the half-turn fixes the seed and negates the generator. Each adjacent Frobenius conjugation preserves residues modulo six and uses six fixed 703-by-703 blocks. The choices and stored coefficients are independent of the witness and ciphertext.

Apply each fixed linear map using consecutive input pairs, using the shared pair term once across its output rows, and charging one product per last input and row. A map or its transpose has a 1,486,842-product bound. Evaluating both conjugation bases costs 2,973,684 products against the stated 705-times-degree allowance. The Frobenius images used by decryption are closed under the addition of the three Boolean tag directions, so two conjugations of each of four base form vectors supply all eight variants.

For dense even-modulus reductions, reverse the input and the monic divisor, multiply the reversed input by a precomputed inverse series, and truncate to the quotient length. Reverse back and subtract the divisor times the quotient to obtain the remainder. Both convolutions have one fixed factor and use exact power-of-two transforms. The two-pass reduction costs at most 524,288 products below degree twice the form degree and 1,114,112 below three times the form degree. Reversing the edges of the linear circuit gives its transpose with the same multiplication bound. The actual mixed cancellation compiler charges 4,469,146 and 4,084,497 products for its two fixed circuits including the optional inversion, within the checked scalar ledger.

## Grid and correction arrays

The grid uses 111 left digits and 19 right digits in each of three families. Ordinary left powers are multiples of 38 and all conjugated left exponents stay even, so they are at most 4,216. The greatest possible right degree is 4,217. The six mask lengths are 4,217, 12,651, 8,433, 12,651, 8,433 and 8,470. They total 54,855. The even ranges are the exact quotient lengths after division by the form modulus. The three distinct even Laurent grades retain the three field ties. The consecutive adjoining exponents retain the Moore spanning argument, and the quadratic key-weight rank proof uses that the double exponent has gcd two with 4,218.

The combined QAP baseline divides by the singleton vanishing factor, with the zero key corner handled by the original tag selector. Split coefficients by residue modulo 2,048. For nonzero residues publish one combined right list per chunk. Recover the sparse quotient by the fixed reversed reciprocal convolution in the subgroup variable. There are 18 chunks of width 407,552. Their largest shift is 6,928,384. Its source degree after the singleton vanishing factor is 7,320,082, before leg and scale factors, including the admitted padded positions.

The two tag directions share one G1 witness sum and occupy sparse right source classes divisible by the full vanishing polynomial. Cellwise right-operand addition reduces the number of weighted sums for the two directions. The mixed cancellation is a linear functional of the baseline and the half-sum of the tag directions. Its extra transmitted values expand into the existing mask basis after conditioning on the seed. The amended exponents retain the first-right extraction records and charge all actual labels to the coincidence estimate.

## Charged operations

The exact matrix has 136 rows and 25,001 packed nonconstant columns, with ordinary width 16 and 8,260 columns shortened to 15 positions. The total checked encryption scalar ledger is 316,224,099 products against 316,225,296 allowed. The expected decryption charges 22,334,313 G2 additions, 548,404 G2 MSM points and 1000 pairings, in addition to the protected fixed multipliers and logarithm search. The full scalar computation including QAP transforms, bounded matrix conversion, dense-weight paths and mask divisions is at most 503,036,890 products, within the protected 632-million baseline plus the actual checked matrix allowance.

## Rank-three density certificate

For a rank-three lattice fiber, center a box whose widths are the suffix step orders at every populated suffix tuple. Interiors are disjoint since the latest differing coordinate separates two centers by a multiple of its order. Every tuple fixes the three pivot coordinates, so the box volumes keep the product of the orders exactly. When a step is large, integrate the expanded pivot cube and retain the positive Gram determinant correction. The comparison uses monotonicity of the Gram matrix under addition of a positive semidefinite diagonal term. For small steps, bound the whole fiber with the untouched widths and the exact expanded support. The two branch inequalities are certified by the rational cutoffs C3 = 143829/50000, H3/g at most 52657/10000000, and mu g^4 at least 190911649/1000000. The Euclidean Module-SIS rule and the rank-one and rank-two reductions use the same conditions as in the companion field construction.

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

Submission c79ce6d4-4840-4de9-b944-e2b334d48773. Positive determinant bound for rank-three fibers. Retunes both rational branch inequalities to this narrower cutoff and coefficient order.

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission f790f405-3a37-4808-92ec-22705fc38bfd. Hosted degree-4284 determinant implementation. Reuses its pivot-box Gram determinant argument and recomputes the rational branch bounds and compiler allocation for this field shape.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is 530d0ff5415b2e144b5df6e2e652fc455d36a57a512d1b95906249f073e83aea. The packer writes the bound manifest with no declared experiments.
