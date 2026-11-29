# Degree 4,140 with a degree-115 seed and merged correction arrays

The protected arithmetic gate reports 5,373 MiB and 28,656 million field multiplications. All 18 rules pass. The ciphertext holds 45,065,914,579 bits, including 91,487,485 G1 and 42,454,302 G2 elements. Encryption and expected decryption round to 14,038 and 14,618 million multiplications. The Euclidean Module-SIS estimate is 103.696 bits at block size 246. The hosted degree-4,176 point uses 5,378 MiB and takes 27,473 million multiplications. This saves 5 MiB at a longer expected search. The hosted padded grid uses 5,350 MiB and takes 35,451 million multiplications, which is 6,795 million more operations than this point. It also lowers both objectives from the paper's 8,073 MiB and 28,669 million multiplications.

## Form field and coefficient order

Fix a degree-115 seed extension by the usual irreducibility criterion based on the full-degree Frobenius and the proper prime-index subfields. In that field select a nonzero constant of full seed degree with full primary order at the primes 2 and 3. A generator satisfies the tests, so the public selection exists. For every accepted constant the binomial of degree 36 is irreducible over the seed field, as shown by the lifted root order. The form generator then has degree 4,140 over the scalar field. Its scalar monic modulus has all lower terms at multiples of 36. The half-turn fixes the seed field and negates the form generator. The neighboring Frobenius maps permute residue sectors modulo 36 and apply fixed 115-by-115 blocks. Compute each column by reducing the exponent modulo the product of the residue degree and the seed multiplicative group order, then convert the powered seed constant into the basis of its powers. The selection and table generation happen before Setup, independently of statement and ciphertext.

The coefficient order has degree 21, prime conductor 2,017 and period subgroup of order 96. The proof gives complementary powers for generator 5 and their coprimality tests. The protected characteristic belongs to the period subgroup. The resulting simultaneous period evaluations identify the coefficient order modulo the scalar prime with a product of scalar fields. The coefficient basis retains the unit at position zero. Each seed oracle answer is an independent uniform tuple in the public evaluation order, with fixed repetition behavior. Reduction programming maps the uniform coefficient challenge into the native tuples and samples the independent homogeneous column in that same order. Both algorithms use the input tuples directly and charge only their aggregate transform work. The reduced form dimensions use rank 4,137 with 3 nonmatrix slots. Packing of the Boolean coordinates and the three internal tags preserves the Euclidean norm of the coefficient representation.

## Six-grade cancellation

The grid has 115 left digits and 18 right digits in each of the three families. Ordinary left degrees are multiples of 36, and their neighboring conjugates have degrees divisible by 36, since the residue degree and the ordinary stride both have that divisor. At most degree 4,104 occurs there. All conjugated right indices have degree at most 4,139. The complete grade lengths are 4,139, 12,383, 8,243, 12,383, 8,243, 8,278. The even bounds already subtract the degree of the monic modulus because the honest even polynomials are exactly divisible. The total is 53,669 coefficients, without discarding any valid position. The independent mask scale and Laurent powers preserve the three separate even comparisons.

The target mask is cubic in the form vector. Its mixed difference in the first two tag directions equals a linear functional evaluated at the baseline plus their half-sum. Publish all 4,140 coefficients of that functional, and use the mixed weighted result with the same Y operand. Conditioning on the seed makes these new right labels public linear combinations of the earlier mask bases. Their projected first-right records are zero. The count of all transmitted labels is charged to the protected initial coincidence term.

## Combined correction polynomial

The baseline product divides by the singleton vanishing factor because its key corner is zero. The quotient contains the ordinary QAP quotient times the constraint-coset vanishing factor, together with the allowed remainder. Split its coefficients modulo the subgroup order 2,048. The nonzero residues use one combined right list per chunk. From the multiples of 2,048, recover the sparse quotient by one length-4,096 reversed reciprocal convolution. There are 12 chunks of width 610,304. The highest shift is 6,713,344; its source polynomial after the singleton vanishing factor has degree 7,105,042 before leg and scale factors. The view and degree proof accounts for padded final indices.

The two directions share one transmitted G1 witness sum. Their right multipliers lie in the original sparse inverse-scale class and are divisible by the full vanishing factor. For the target corner the coefficients of both directions are the same in their respective lists. Add the right operands per cell and compute one weighted sum. Five fixed tag quotient corrections handle the residual single and bilinear parts. The split into sparse and nonsparse residues preserves the old quotient conditions and the supported constraint-coset remainder.

## Exact ledgers and source attribution

The encryption matrix has 197 rows and 24,547 packed nonconstant columns, including 996 shortened columns at width 16. Its full scalar ledger charges 304,661,122 against 304,665,228 allowed products. The two fixed Frobenius block applications pair their inputs and charge an odd final input once per row when needed, for 484,344 variable multiplications across both maps. The mixed right compiler has a 2,350,731-product upper bound over the admitted chunk range. The mixed cancellation compiler costs at most 2,402,269 products before an optional 508-product inverse. The actual decryption ledger charges 21,159,024 G2 additions, 425,968 G2 MSM points and 928 pairings. The full decryption also includes the charged scalar transforms, actual matrix multiplication, and logarithm search under the protected counts.

The sampler width is 11,660,000,000,000,000. The rank-three proof uses centered suffix rectangles with side lengths given by the step orders. Their interiors are disjoint by the last differing suffix position. The pivot equations fix one pivot tuple at each contributing suffix tuple, which gives the expanded-box probability exactly. The resulting Euclidean covolume bound supplies the rank-three part of the joint inverse, and the proof carries the same coefficient norm and witness projection through the generic extraction procedure.

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Seed tower and mixed cubic field identity. The form compiler uses its fixed Frobenius block and correction template with the exact new block sizes.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Aligned correction and shared direction arithmetic. Uses compatible polynomial support and weighted target identities in the new grid.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six grades, direct QAP and Euclidean inverse. Retains the six-grade comparison, split correction derivation, and centered box inversion.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Specializes its integral unit basis, split evaluation and exact coefficient transposes.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled masks and independent even-grade comparisons. Retains the pooled mask and separated field ties.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid compiler. Uses the source-leg grid and mixed polar transform indexing.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed tuples and published proof feedback. Uses its literal native oracle law and proves all tower claims for every accepted public choice.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle. Uses its exact cube expansion, normal mass bound and stable inverse interface.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted rectangle bound and finite compiler. Specializes its finite QAP and coefficient calculations to the new tower and grid.

The published review of 7a1ab31d-068f-4089-bb33-20249a334376 found two stale parameter references. This proof uses degree 21 in the packing inequality. Its affine quadratic rank is at least 4,096, from form degree 4,140 and padding bounded by the actual coefficient ring degree. Thus the existing key-weight and fallback estimates apply directly on this parameter domain.

Run python3 tools/pack.py --try submission/params.json to reproduce the gate. The exact parameter SHA-256 is 1fd0e01255a53d3e144ef829fbbbd90f127c2bf3d30ee8997d32742d4a9206d8. The repository packer writes the manifest with no declared experiments.
