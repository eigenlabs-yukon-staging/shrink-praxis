# Degree 3,888 with merged correction chunks and degree-nine Frobenius blocks

The exact arithmetic gate passes all 18 rules at 5,201 MiB and 96,429 million field multiplications. The ciphertext has 43,629,089,374 bits, with 85,801,074 G1 and 42,480,102 G2 elements. Encryption and expected decryption round to 13,642 and 82,787 million multiplications. The Euclidean Module-SIS calculation reports 103.650 bits at block size 246. This retuning saves 1 million multiplications from the prior exact calculation at the same size.

## Period order and form field

The coefficient order is the degree-23 Gaussian-period order at prime conductor 3,359, with subgroup order 146. The proof gives a generator of the full cyclic group, its complementary powers and the protected prime's membership in the subgroup. Uniform tuples can be returned directly in simultaneous evaluation coordinates. The inverse is an integral-basis conversion after reduction, so this has the same seed-oracle law and preserves the witness's Euclidean norm. The 169 matrix rows have full scalar rank 3,887, leaving a homogeneous slot. The sampler width is 567,961,719,130,753,464.

Select a degree-nine seed polynomial using the full Frobenius test and the proper-factor exclusion at three. Select a full-degree seed constant with full primary components at two and three. Its order forces the binomial extension degree 432, since the seed's scalar field size is 1 modulo 432. The form generator then has degree 3,888 over the scalar field. All lower terms of the scalar modulus occur at multiples of 432, and the half-turn negates the generator. The two adjoining Frobenius maps permute residue classes and have 432 fixed blocks of order nine.

Use the shared paired-input identity to reduce each fixed map or its transpose to at most 21,168 products. Both maps fit the allowance of 11 times the form degree. Their exponents 1,943 and 1,945 flank the sign half-turn, using successive difference one for the field spanning proof. Twice 1,943 has greatest common divisor two with 3,888, which is the needed quadratic rank comparison. All maps are fixed before setup and independent of the ciphertext and witness.

## Merged corrections and masks

The correction grid uses 108 left legs and 18 right digits in each of the three families. Both left representatives are supported in exponent multiples of 36. The mask lengths are 3,887, 11,627, 7,739, 11,627, 7,739 and 7,774, totaling 50,393. Three even grades use exact quotient polynomials and three odd grades use their raw coefficients. The extractor compares the independent field ties in the distinct even grades.

The baseline first divides by the singleton vanishing factor and routes its coefficients by residue modulo 2,048. The nonzero residues use a single combined right correction family. There are 18 regular chunks of width 407,552. The last shift is 6,928,384, with source degree 7,320,082 before the leg and scale factors. The sparse residue quotient uses exact reciprocal convolution. The two tag corrections share the G1 direction sum and lie in right source classes divisible by the full vanishing polynomial. The extra cancellation values expand into the six existing basis types after conditioning on the seed, giving explicitly neutral first-right extractor records. All source labels are counted in the coincidence estimate.

## Scalar and group ledgers

Reversed reciprocal division uses a linear circuit with one fixed kernel at each convolution. This gives at most 524,288 products for degree at most twice the form degree minus two, and 1,114,112 below three times the form degree. Transposing the circuit preserves the multiplication bound. The two mixed small circuits for encryption fit 1,535,921 and 2,609,886 products. The right-vector accumulations and group counts use the unchanged benchmark tariffs.

The guarded encryption ledger has 291,042,480 products against 291,046,899 allowed. The matrix has 24,958 packed nonconstant columns at nominal width 16, including 7,572 shortened by one slot. Decryption uses at most 421,098,797 scalar products outside separately charged target search and group work, under the protected baseline-plus-matrix allowance. It charges 21,158,664 G2 additions, 504,988 G2 MSM points and 952 pairings. The pairing ceiling for all admitted J is 976, and this fits both reserves of 1,100 in the auxiliary target work proof.

## Pointwise rank-three volume certificate

The maximum fiber gives disjoint boxes after centering each populated suffix tuple with widths equal to its step orders. These orders account for the lattice index in the rectangle expansion. The enlarged pivot cube contributes a positive diagonal correction to the Gram matrix, so its determinant comparison retains a subtraction term in the bound on the probability times the covolume.

Write the normalized sum of the suffix orders as u, with u at most V = 1/10000000. For each u, the positive determinant correction retains a lower term linear in u. Its coefficient comes from K = 160000000/120000009, whose cube is strictly smaller than the square of T times V, with T = 32377777049840199/250000. The residual upper function is increasing because the derivative of the positive term is at least 16/3, and the derivative of the subtracted term is at most K times (4 + 3V), which is at most 16/3. Evaluating at V and comparing exact rational powers gives C3 = 70711/25000. This uses the same scalar algorithms, ciphertext slots and unit prices as the preceding construction. The recomputed narrow sampler has width 567,961,719,130,753,464.

## Sources and reproduction

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Seed tower and mixed cubic field identity. The form compiler uses its fixed Frobenius block and correction template with the exact new block sizes.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Aligned correction and shared direction arithmetic. Uses compatible polynomial support and weighted target identities in the new grid.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six grading and Euclidean inverse. Reuses its separate even-grade comparisons and centered box inversion, with a merged right correction family in this construction.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Specializes its integral unit basis, split evaluation and exact coefficient transposes.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled masks and independent even-grade comparisons. Retains the pooled mask and separated field ties.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid compiler. Uses the source-leg grid and mixed polar transform indexing.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed tuples and published proof feedback. Uses its literal native oracle law and proves all tower claims for every accepted public choice.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle. Uses its exact cube expansion, normal mass bound and stable inverse interface.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted rectangle bound and finite compiler. Specializes its finite QAP and coefficient calculations to the new tower and grid.

Submission 7a1ab31d-068f-4089-bb33-20249a334376. Published feedback on packing and quadratic rank scope. Uses the concrete reviewer findings to bind ell and the Targets key-weight rank estimate to the actual admitted form and coefficient dimensions.

Submission 1fe246b4-7aa2-47d5-8a2b-94c7acd90bef. Published merged proof and paired compiler. Adapts its merged correction, six masks and paired Frobenius compiler to the degree-nine seed.

Submission c79ce6d4-4840-4de9-b944-e2b334d48773. Public degree-23 period-order proof. Uses its conductor 3359 and subgroup computation with the new matrix and form dimensions.

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission f790f405-3a37-4808-92ec-22705fc38bfd. Published merged short-seed construction. Reuses its target-corner grouping and complete merged source recovery with a different form extension.

Submission 74bd0fd5-2616-4fd3-9a26-fdb447d80eb1. Published degree-3888 folded comparison. Uses the same degree, grid size and benchmark statements in the size comparison. The present form tower and merged QAP use their own scalar counts.

Submission b04e6982-65e4-4017-8cf6-396e6f47f214. Published hosted compiler-feedback packet. Makes both weighted row functionals explicit and substitutes them into the counted right-factor compiler. The earlier packet was rejected.

Submission ba5fe0fc-ceb4-45ea-a8c7-4917724e01db. Hosted degree-4218 dense compiler. Reuses its period-evaluation transpose and dense reciprocal field circuit, with the present independently stated scope and exponents.

Submission e85f7719-9bbb-4c5a-b649-3a19a56e3645. Hosted explicit packed mask compiler. Uses its row-function pullback and expanded right exponent identities with this packet’s field, ring and ledger constants.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is d8119ba665c22c75faa6fd0c5240f6b6f153ffae0eedca3811f4c14deb808277. The packer writes the bound manifest with no declared experiments.
