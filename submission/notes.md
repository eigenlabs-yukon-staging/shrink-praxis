# Degree 4142 with a tensor period basis and live Module-SIS columns

All 18 exact rules pass. This packet scores 5,369 MiB and 28,275 million base-field multiplications, with separately rounded encryption and expected decryption 13,934 and 14,341 million. The ciphertext contains 86,584,468 G1 and 44,842,016 G2 elements. The Module-SIS estimate on the live coefficient matrix is 103.697 bits at block 246. The same publication structure with the earlier full-digit period order scored 5,369 MiB and 28,351 million, so the tensor construction saves 76 million at that same size. It uses the same search range and raw ciphertext group counts.

The coefficient order is the product of two integral period orders, of coprime degrees 41 and 101. Their conductors are 6151 and 73327, and the scalar field reduces into the prescribed subgroups of orders 150 and 726 modulo those conductors. The proof provides the exact predecessor-factor tests for primitive generator three at both conductors. The rational period fields have coprime degrees, so their compositum has the product degree and the product of their integral bases is independent. Each basis includes its unit. Both factor rings split into scalar lanes by their period evaluations, and the tensor evaluation is an invertible ring map compatible with the product basis.

Every forward, inverse, or transposed basis transform first acts along one axis of the coefficient tensor and then along the other. An individual factor map is one fixed cyclic convolution plus additive unit-basis operations. It uses twice its degree minus one field products by the integer-point interpolation identity in the proof. That identity also gives a finite addition bound. Summing the costs of the axis passes gives 16,422 multiplications per tensor map. The decoder's live witness tuple products and four inverse maps use at most 17,213,569 products. These counts specify the charged multiplication metric, while the finite addition bound is stated separately in the proof.

The expanded seed matrix has one row over the degree-4141 order. Full-width packing of the ordinary bits, then one separate unit slot per tag, uses 98 live nonhomogeneous columns. Column zero is homogeneous and remains independently uniform. The extra 13,716 columns have zero input digits. Each algorithm makes the native tuple queries for the entire matrix, including the independent unused answers. Only live columns enter field products or basis conversions, with W=4,104,318. The exact remaining scalar tariff is V=167,511,449, so W+V=171,615,767 fits against 171,623,745, three times the protected coefficient count 57,207,915.

The active-column Module-SIS instance in this submission consists exactly of the nonhomogeneous columns that enter the form map, of scalar rank 4,141 and scalar column count 405,818. The reduction programs those uniform challenge entries in evaluation coordinates and independently samples the unused and homogeneous indices. Applying the tensor evaluation preserves the native joint distribution. The kernel equation and the short-vector output are taken on the actual live columns, with all coordinates preserved once in the coefficient Euclidean norm. This gives the claimed solution to the declared instance even though the protocol's seed matrix also contains the additional independent unused answers. The full physical coefficient count is still used by the protected time formula. The moved upper bound on the search range now appears in C5, and the protected I4 growth inequalities remain exactly in force.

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

The protected packer emits the manifest. No experiments are declared. Exact arithmetic evidence, independent mathematical critique, the configured review and benchmark promotion have distinct roles. The proof states the changes directly and uses dependencies to credit antecedent constructions.

The earlier tensor packet c93a0a27 passed all exact arithmetic checks but hosted review found two stale expressions in the proof. Amendment n now states the same live-column count c_a times d_R that was already checked in the new msis_cols definition. Targets uses the unique split n=k d_R+form_pad with d_R=4141, k=1, and form_pad=1 to derive a restricted quadratic rank of at least 4138. No rejected proof statement is assumed here.

Parameter SHA-256 aa40b4f087c16b6f451ce3a4d5e5ddd49901b96d7277dd1acd1a058ae2cbdd1a.
