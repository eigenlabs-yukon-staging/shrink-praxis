# Degree 4,142 with a quadratic form tower over a degree-2,071 seed

The exact arithmetic gate gives 5,369 MiB and 28,506 million field multiplications, with all 18 rules passing. The ciphertext contains 45,038,154,812 bits, including 86,584,468 G1 and 44,842,016 G2 elements. Encryption and expected decryption round to 14,108 and 14,399 million multiplications. The Euclidean Module-SIS estimate is 103.697 bits at block size 246. This is 2,704 MiB and 163 million multiplications below the paper's two scores. Compared with hosted degree 4,140 at 5,373 MiB and 28,656 million multiplications, this saves 4 MiB and 150 million multiplications.

The coefficient order has degree 41 at prime conductor 6,151. The period subgroup has order 150, and the proof gives complementary powers and the residue test for the protected prime. There are 101 matrix rows, giving unrolled rank 4,141 and one independent nonmatrix slot. Each new seed-oracle position returns a uniform tuple directly in the public simultaneous period evaluation order. Bijection with the integer coefficient basis preserves the native programming law. The packed Boolean coordinates and tags have the same Euclidean norm as before. The narrower sampler width 10,967,394,256,591,796 satisfies the checked density, trimming and Module-SIS conditions.

## Form field and exact polynomial work

Fix a degree-2,071 seed by the full Frobenius criterion with proper-prime-index exclusions at 19 and 109. Choose a full-degree nonsquare seed constant with the displayed Frobenius tests. A primitive element passes, so this selection exists. A quadratic extension defined by the square root of the chosen constant has degree 4,142 over the scalar field. The form generator has all lower polynomial-modulus coefficients in even degrees, and the half-turn fixes the seed and negates the generator. Each adjacent Frobenius conjugation preserves parity and is represented by two fixed 2,071-by-2,071 blocks. The choices and stored coefficients are independent of the witness and ciphertext.

Apply each fixed linear map using consecutive input pairs, using the shared pair term once across its output rows, and charging one product per last input and row. A map or its transpose has a 4,293,182-product bound. Evaluating both conjugation bases costs 8,586,364 products against the stated 2,073-times-degree allowance. The Frobenius images used by decryption are closed under the addition of the three Boolean tag directions, so two conjugations of each of four base form vectors supply all eight variants.

For dense even-modulus reductions, reverse the input and the monic divisor, multiply the reversed input by a precomputed inverse series, and truncate to the quotient length. Reverse back and subtract the divisor times the quotient to obtain the remainder. Both convolutions have one fixed factor and use exact power-of-two transforms. The two-pass reduction costs at most 524,288 products below degree twice the form degree and 1,114,112 below three times the form degree. Reversing the edges of the linear circuit gives its transpose with the same multiplication bound. The actual mixed cancellation compiler charges 10,081,482 and 6,888,783 products for its two fixed circuits including the optional inversion, within the checked scalar ledger.

## Grid and correction arrays

The grid uses 109 left digits and 19 right digits in each of three families. Ordinary left powers are multiples of 38 and all conjugated left exponents stay even, so they are at most 4,140. The greatest possible right degree is 4,141. The six mask lengths are 4,141, 12,423, 8,281, 12,423, 8,281 and 8,318. They total 53,867. The even ranges are the exact quotient lengths after division by the form modulus. The three distinct even Laurent grades retain the three field ties. The consecutive adjoining exponents retain the Moore spanning argument, and the quadratic key-weight rank proof uses that the double exponent has gcd two with 4,142.

The combined QAP baseline divides by the singleton vanishing factor, with the zero key corner handled by the original tag selector. Split coefficients by residue modulo 2,048. For nonzero residues publish one combined right list per chunk. Recover the sparse quotient by the fixed reversed reciprocal convolution in the subgroup variable. There are 18 chunks of width 407,552. Their largest shift is 6,928,384. Its source degree after the singleton vanishing factor is 7,320,082, before leg and scale factors, including the admitted padded positions.

The two tag directions share one G1 witness sum and occupy sparse right source classes divisible by the full vanishing polynomial. Cellwise right-operand addition reduces the number of weighted sums for the two directions. The mixed cancellation is a linear functional of the baseline and the half-sum of the tag directions. Its extra transmitted values expand into the existing mask basis after conditioning on the seed. The amended exponents retain the first-right extraction records and charge all actual labels to the coincidence estimate.

## Charged operations

The exact matrix has 101 rows and 27,784 packed nonconstant columns, with ordinary width 15 and 25,008 columns shortened to 14 positions. The total checked encryption scalar ledger is 345,172,719 products against 345,173,055 allowed. The expected decryption charges 22,334,199 G2 additions, 538,524 G2 MSM points and 1000 pairings, in addition to the protected fixed multipliers and logarithm search. The full scalar computation including QAP transforms, bounded matrix conversion, dense-weight paths and mask divisions is at most 651,232,239 products, within the protected 632-million baseline plus the actual checked matrix allowance.

## Pairing ledger correction

The earlier packet's hosted review accepted the amended arithmetic binding and the construction's correctness and extraction arguments. It rejected the auxiliary-work ledger because the claimed pairing ceiling was 976. At K2 = 19 and J = 18 the expression evaluates to 1,000, and it reaches 1,024 at the admitted J = 24. Each pairing demands at most one accumulator product and basis conversion. The corrected upper bound fits both reservations of 1,100, and the existing total reserve calculation remains 2,399,016 base-field multiplications, below 2,400,000. This resubmission keeps the same exact parameters and changes the proof of the operation bound.

## Mask compiler correction

The second hosted review checked the corrected pairing ceiling and found a separate missing algebraic link in the compiler. The revised proof defines the two row functionals as fixed linear combinations of the three conjugate evaluation rows, with pairwise eta products computed once. It shows how the transpose of evaluation and the row products give their values on each input form. The difference cancels the shared half-turn contribution. Finally it substitutes those values into the E/O and V right coordinates, keeping the same number of field products and proving they give the original published exponents. The arithmetic parameters and scores are unchanged.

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

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission b04e6982-65e4-4017-8cf6-396e6f47f214. Published hosted compiler-feedback packet. Makes both weighted row functionals explicit and substitutes them into the counted right-factor compiler. The earlier packet was rejected.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is 0084343b3982980adcd95b1481a56b94b7526a7c4bc7055855fea1c2b5a06495. The packer writes the bound manifest with no declared experiments.
