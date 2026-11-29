# Degree 4,104 with a degree-6 seed and split correction arrays

The protected arithmetic gate reports 5,332 MiB and 33,769 million field multiplications. All 18 rules pass. The ciphertext holds 44,724,461,462 bits, including 90,089,274 G1 and 42,483,776 G2 elements. Encryption and expected decryption round to 13,987 and 19,782 million multiplications. The Euclidean Module-SIS estimate is 103.690 bits at block size 246. The hosted padded-grid point uses 5,350 MiB and takes 35,451 million field multiplications. This improves it by 18 MiB and 1,682 million multiplications.

## Form field and coefficient order

Fix a degree-6 seed extension by the usual irreducibility criterion based on the full-degree Frobenius and the proper prime-index subfields. In that field select a nonzero constant of full seed degree with full primary order at the primes 2, 3 and 19. A generator satisfies the tests, so the public selection exists. For every accepted constant the binomial of degree 684 is irreducible over the seed field, as shown by the lifted root order. The form generator then has degree 4,104 over the scalar field. Its scalar monic modulus has all lower terms at multiples of 684. The half-turn fixes the seed field and negates the form generator. The neighboring Frobenius maps permute residue sectors modulo 684 and apply fixed 6-by-6 blocks. Compute each column by reducing the exponent modulo the product of the residue degree and the seed multiplicative group order, then convert the powered seed constant into the basis of its powers. The selection and table generation happen before Setup, independently of statement and ciphertext.

The coefficient order has degree 14, prime conductor 29 and period subgroup of order 2. The proof gives complementary powers for generator 2 and their coprimality tests. The protected characteristic belongs to the period subgroup. The resulting simultaneous period evaluations identify the coefficient order modulo the scalar prime with a product of scalar fields. The coefficient basis retains the unit at position zero. Each seed oracle answer is an independent uniform tuple in the public evaluation order, with fixed repetition behavior. Reduction programming maps the uniform coefficient challenge into the native tuples and samples the independent homogeneous column in that same order. Both algorithms use the input tuples directly and charge only their aggregate transform work. The reduced form dimensions use rank 4,102 with 2 nonmatrix slots. Packing of the Boolean coordinates and the three internal tags preserves the Euclidean norm of the coefficient representation.

The degree-14 order raises the unrolled rank from 4,100 in the degree-25 specialization to 4,102 here, reducing the box width under the unchanged protected hardness test. The extra packed columns are charged in full. With the same source-group size, the field gate nevertheless reports a lower total time because the smaller sampler width reduces the expected logarithm search.

## Six-grade cancellation

The grid has 114 left digits and 18 right digits in each of the three families. Ordinary left degrees are multiples of 36, and their neighboring conjugates have degrees divisible by 36, since the residue degree and the ordinary stride both have that divisor. At most degree 4,068 occurs there. All conjugated right indices have degree at most 4,103. The complete grade lengths are 4,103, 12,275, 8,171, 12,275, 8,171, 8,206. The even bounds already subtract the degree of the monic modulus because the honest even polynomials are exactly divisible. The total is 53,201 coefficients, without discarding any valid position. The independent mask scale and Laurent powers preserve the three separate even comparisons.

The target mask is cubic in the form vector. Its mixed difference in the first two tag directions equals a linear functional evaluated at the baseline plus their half-sum. Publish all 4,104 coefficients of that functional, and use the mixed weighted result with the same Y operand. Conditioning on the seed makes these new right labels public linear combinations of the earlier mask bases. Their projected first-right records are zero. The count of all transmitted labels is charged to the protected initial coincidence term.

## Separate QAP correction families

The baseline product uses 10 quotient chunks and 9 remainder chunks of width 387,072, aligned to the constraint-subgroup order 2,048. Their largest shifts are 3,483,648 and 3,096,576. After multiplying by the full and singleton vanishing factors, their largest right polynomial degrees are 7,340,562 and 3,488,274 before leg and scale factors. The proof covers all padded final positions in that bound. The left sparse and nonsparse powers retain their support and their separate inverse-scale classes.

The fixed scalar transforms compute the baseline and the two tag-direction polynomials so that the corresponding operands can be recovered from the existing left power arrays. This uses the original separate ordinary quotient and allowed remainder publication. The four ordinary tag combinations share their third tag. For each regular right list the target weights follow from the three ordinary corners and the one public mixed entry. The key-only operand retains its cell weight. No common direction array is sent, and the additional scalar and weighted operations are explicitly budgeted.

## Exact ledgers and source attribution

The encryption matrix has 293 rows and 27,982 packed nonconstant columns, including 0 shortened columns at width 14. Its full scalar ledger charges 318,236,519 against 344,358,798 allowed products. The two fixed Frobenius block applications pair their inputs and charge an odd final input once per row when needed, for 28,728 variable multiplications across both maps. The mixed right compiler has a 544,441-product upper bound over the admitted chunk range. The mixed cancellation compiler costs at most 595,392 products before an optional 508-product inverse. The actual decryption ledger charges 21,152,835 G2 additions, 533,068 G2 MSM points and 952 pairings. The full decryption also includes the charged scalar transforms, actual matrix multiplication, and logarithm search under the protected counts.

The sampler width is 19,950,000,000,000,000. The rank-three proof uses centered suffix rectangles with side lengths given by the step orders. Their interiors are disjoint by the last differing suffix position. The pivot equations fix one pivot tuple at each contributing suffix tuple, which gives the expanded-box probability exactly. The resulting Euclidean covolume bound supplies the rank-three part of the joint inverse, and the proof carries the same coefficient norm and witness projection through the generic extraction procedure.

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Seed tower and mixed cubic field identity. The form compiler uses its fixed Frobenius block and correction template with the exact new block sizes.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Aligned correction and shared direction arithmetic. Uses compatible polynomial support and weighted target identities in the new grid.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six grades, direct QAP and Euclidean inverse. Retains the six-grade comparison, split correction derivation, and centered box inversion.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Specializes its integral unit basis, split evaluation and exact coefficient transposes.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled masks and independent even-grade comparisons. Retains the pooled mask and separated field ties.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid compiler. Uses the source-leg grid and mixed polar transform indexing.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed tuples and published proof feedback. Uses its literal native oracle law and proves all tower claims for every accepted public choice.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle. Uses its exact cube expansion, normal mass bound and stable inverse interface.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted rectangle bound and finite compiler. Specializes its finite QAP and coefficient calculations to the new tower and grid.

Submission 7a1ab31d-068f-4089-bb33-20249a334376. Published dimension-scope review feedback. Uses the admitted ring degree in the packing proof and proves the quadratic-rank bound directly from the actual form dimensions.

Run python3 tools/pack.py --try submission/params.json to reproduce the gate. The exact parameter SHA-256 is e3db0b9e2d27c6ac3aca84e14e0ada2551e1249ca4f0b11dbdd6d8fcfeb66566. The repository packer writes the manifest with no declared experiments.
