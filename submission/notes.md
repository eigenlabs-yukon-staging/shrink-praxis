# Degree 3,944 with a degree-17 seed and split QAP correction families

The protected gate reports 5,235 MiB and 70,163 million field multiplications. All 18 rules pass. The ciphertext has 43,912,593,202 bits, including 91,590,558 G1 and 40,150,386 G2 elements. Encryption and expected decryption round to 13,684 and 56,480 million multiplications. The Euclidean Module-SIS estimate is 103.660 bits at block size 246. The hosted degree-3,960 point uses 5,248 MiB and 71,220 million multiplications. This uses 13 MiB less space and saves 1,057 million multiplications.

## Degree and coefficient construction

The scalar form field is the degree-232 binomial extension of a degree-17 seed field, with total degree 3,944. Fix the seed field by the prime-degree irreducibility test based on the seventeenth scalar Frobenius and the exclusion of linear factors. In the seed field a generator passes the concrete selection tests: it is outside the scalar subfield and has the full primary order parts for the primes 2 and 29 of the desired binomial degree. Each accepted constant gives the required degree by the exact root order and the binomial valuation identity. Composing its minimal polynomial with the 232nd power gives the monic modulus whose lower terms have exponents divisible by 232. The half-turn fixes the seed field and negates the form generator. The other two needed conjugates preserve residues modulo 232 and use one fixed square block of side 17 within each residue. The tables come from exponent reduction and exact change of basis in the seed field, independent of the statement and dynamic ciphertext coins.

The degree-27 Gaussian-period coefficient order uses conductor 3,673 and generator 5. The full subgroup defining a period has 136 elements. Trial division and three order residues establish the public setup. The scalar characteristic lies in that subgroup, so the period evaluations are scalar and split the coefficient order modulo the protected prime. The native seed oracle returns uniform implementation tuples in the exact split evaluation order. The reduction programs the challenge entries as literal evaluation tuples and samples native column zero independently. Both algorithms consume this representation directly before their charged aggregate conversions. An unrolled rank of 3,942 uses 146 coefficient rows, and two additional form slots place the homogeneous coordinate and one zero. Packing uses width 16 and preserves the Euclidean input norm.

## Complete six-grade cancellation

There are 116 left indices and 17 right digits in each of the even, odd and half-turn families. Ordinary left exponents are at multiples of 34, and the two conjugated left families stay at even degrees because the seed residue degree 232 is even. The maximum conjugated left degree is therefore 3,942. The even grade polynomials are multiples of the form modulus and their quotient coefficient arrays have the exact bound in the proof. The six lengths are 3,943, 11,829, 7,885, 11,829, 7,885 and 7,918. Their sum is 51,289. Each grade retains all of its bound positions. The target mask is a cubic function of the field form; the mixed difference in two tag directions evaluates a linear functional on the baseline with half the sum of those directions added. Sending its 3,944 coefficients supplies the additional target MSM. Conditioning on the seed fixes the extra mixed and cancellation weights, so the new linear combinations have zero projected first-right records. Their actual published labels contribute to the initial coincidence ledger.

## Separate QAP correction families

For the baseline product use separate quotient and remainder arrays, with 12 quotient chunks and 11 remainder chunks. Both widths are 321,536, aligned to the 2,048-point subgroup. The largest shifts are 3,536,896 and 3,215,360. After the respective full and singleton vanishing factors their right source degrees are 7,393,810 and 3,607,058 before scale and leg factors. Padded final chunk positions are included in the formal product comparison. The quotient and remainder use their original polynomial support classes.

The two tag-direction polynomials are assembled from the existing source power arrays and the checked scalar transforms. Five fixed quotient terms give the residual single and mixed contributions. The target regular operands use the weighted sums of the three ordinary corners and one public mixed correction per right list. The key cell keeps its particular weight. No additional G1 array is needed for a common direction, so the direct QAP uses the extra scalar transforms and group MSMs reflected in the protected operation schedule.

## Scalar counts and inverse

The 146-row matrix uses 24,776 nonconstant packed columns with ordinary width 16 and 4,660 columns shortened to 15 positions. The exact guarded encryption ledger is 293,007,328 field multiplications against 293,012,802 allowed. Pairing the 16 input entries in each odd block and charging the last entry once per row uses 74,704 products across the two conjugates, below 19 times the form degree. The mixed list compiler is bounded by 713,551 products throughout the admitted range of widths. The mask compiler needs 760,746 products before an optional 508-product inverse. The actual decryption bounds are 19,977,693 G2 additions, 583,764 G2 MSM points, and 920 pairings. The finite QAP and mask scalar ledger is bounded with the actual degree and odd tower sparsity, within the protected scalar allowance.

The box width is 239,048,777,770,996,093. To bound the rank-three inverse, center a rectangle on each admissible suffix tuple with the step order as its side length. The last differing coordinate proves disjoint interiors. Each tuple determines the pivot assignment and the expanded uniform box supplies the exact volume ratio. The Gram inequality in the proof bounds mass times Euclidean covolume, and the remaining low-rank cases use that conclusion in the regularization and lifting procedures. The reduction preserves the original external witness relation and the protected Euclidean hardness test.

## Attribution and reproduction

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Hosted degree-3960 tower and cubic mask proof. Uses its extension design, fixed Frobenius blocks and mixed cubic transposition in the new degree.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Shared merged QAP and target weighting. Shares its weighted correction schedule and scalar compiler, with support specialized to the current packet.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six-grade direct construction and Euclidean inverse. Reuses the aligned split correction and finite-width inverse proof structure.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Adapts unit-containing period basis, split evaluation and transposes to conductor 3673.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled mask scales and even-grade separation. Retains the shared scale and the independent three even comparisons.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid implementation. Adapts its grid and polarity circuits to 116 left and 17 right indices.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed programming and hosted proof feedback. Uses its literal split tuples and proves field selection algebraically for every accepted constant.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle proof. Reuses the centered suffix geometry and rank-three inverse bound.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted degree-4212 centered rectangle and finite compiler. Reuses its centered-rectangle realization and finite compiler proof in the smaller form degree.

The published review of 7a1ab31d-068f-4089-bb33-20249a334376 found two stale parameter references. This proof uses degree 27 in the packing inequality. Its affine quadratic rank is at least 3,888, from form degree 3,944 and padding bounded by the actual coefficient ring degree. Thus the existing key-weight and fallback estimates apply directly on this parameter domain.

Submission 30372537-36f0-457a-ac47-f1c36c63e3c9 is the direct earlier packet with the same grid, coefficient order, and correction layout. Its hosted review accepted the local inverse obligations and identified those same two incompatible numerical references. The present proof gives the actual ring degree 27 and form degree 3,944 in the dependent arguments. The numerical P1 illustration now uses width 321,536 and the exact split source shifts and degrees. The smaller sampler width lowers the time score by six million field multiplications at the same ciphertext size.

Run python3 tools/pack.py --try submission/params.json to reproduce the exact arithmetic. The parameter SHA-256 is 5602fb241f0f149ef2880acce3d1b117e93a2650ba6c9996fe483fab17134fcf. The packer writes the manifest with no declared experiments.
