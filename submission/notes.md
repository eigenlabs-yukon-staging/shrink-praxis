# Degree 4,032 with a degree-2 seed and split correction arrays

The protected arithmetic gate reports 5,284 MiB and 44,449 million field multiplications. All 18 rules pass. The ciphertext holds 44,323,308,506 bits, including 88,522,486 G1 and 42,480,608 G2 elements. Encryption and expected decryption round to 13,827 and 30,622 million multiplications. The Euclidean Module-SIS estimate is 103.677 bits at block size 246. The hosted degree-3,960 construction has 5,248 MiB and takes 71,220 million multiplications. This point costs 36 extra MiB and saves 26,771 million multiplications. The hosted degree-4,068 construction at 5,307 MiB takes 38,372 million multiplications. This uses 23 fewer MiB with a longer expected search.

## Form field and coefficient order

Fix a degree-2 seed extension by the usual irreducibility criterion based on the full-degree Frobenius and the proper prime-index subfields. In that field select a nonzero constant of full seed degree with full primary order at the primes 2, 3 and 7. A generator satisfies the tests, so the public selection exists. For every accepted constant the binomial of degree 2016 is irreducible over the seed field, as shown by the lifted root order. The form generator then has degree 4,032 over the scalar field. Its scalar monic modulus has all lower terms at multiples of 2016. The half-turn fixes the seed field and negates the form generator. The neighboring Frobenius maps permute residue sectors modulo 2016 and apply fixed 2-by-2 blocks. Compute each column by reducing the exponent modulo the product of the residue degree and the seed multiplicative group order, then convert the powered seed constant into the basis of its powers. The selection and table generation happen before Setup, independently of statement and ciphertext.

The coefficient order has degree 29, prime conductor 5,743 and period subgroup of order 198. The proof gives complementary powers for generator 10 and their coprimality tests. The protected characteristic belongs to the period subgroup. The resulting simultaneous period evaluations identify the coefficient order modulo the scalar prime with a product of scalar fields. The coefficient basis retains the unit at position zero. Each seed oracle answer is an independent uniform tuple in the public evaluation order, with fixed repetition behavior. Reduction programming maps the uniform coefficient challenge into the native tuples and samples the independent homogeneous column in that same order. Both algorithms use the input tuples directly and charge only their aggregate transform work. The reduced form dimensions use rank 4,031 with one nonmatrix slot. Packing of the Boolean coordinates and the three internal tags preserves the Euclidean norm of the coefficient representation.

The degree-29 coefficient order gives 4,031 unrolled dimensions and one homogeneous form slot. It raises the matrix rank by one compared with the degree-31 specialization at the same form degree. The protected hardness checker therefore admits the shorter box width used here. Complete matrix and scalar work remain charged at their realized sizes.

## Six-grade cancellation

The grid has 112 left digits and 18 right digits in each of the three families. Ordinary left degrees are multiples of 36, and their neighboring conjugates have degrees divisible by 36, since the residue degree and the ordinary stride both have that divisor. At most degree 3,996 occurs there. All conjugated right indices have degree at most 4,031. The complete grade lengths are 4,031, 12,059, 8,027, 12,059, 8,027, 8,062. The even bounds already subtract the degree of the monic modulus because the honest even polynomials are exactly divisible. The total is 52,265 coefficients, without discarding any valid position. The independent mask scale and Laurent powers preserve the three separate even comparisons.

The target mask is cubic in the form vector. Its mixed difference in the first two tag directions equals a linear functional evaluated at the baseline plus their half-sum. Publish all 4,032 coefficients of that functional, and use the mixed weighted result with the same Y operand. Conditioning on the seed makes these new right labels public linear combinations of the earlier mask bases. Their projected first-right records are zero. The count of all transmitted labels is charged to the protected initial coincidence term.

## Separate QAP correction families

The baseline product uses 10 quotient chunks and 9 remainder chunks of width 387,072, aligned to the constraint-subgroup order 2,048. Their largest shifts are 3,483,648 and 3,096,576. After multiplying by the full and singleton vanishing factors, their largest right polynomial degrees are 7,340,562 and 3,488,274 before leg and scale factors. The proof covers all padded final positions in that bound. The left sparse and nonsparse powers retain their support and their separate inverse-scale classes.

The fixed scalar transforms compute the baseline and the two tag-direction polynomials so that the corresponding operands can be recovered from the existing left power arrays. This uses the original separate ordinary quotient and allowed remainder publication. The four ordinary tag combinations share their third tag. For each regular right list the target weights follow from the three ordinary corners and the one public mixed entry. The key-only operand retains its cell weight. No common direction array is sent, and the additional scalar and weighted operations are explicitly budgeted.

## Exact ledgers and source attribution

The encryption matrix has 139 rows and 24,099 packed nonconstant columns, with ordinary width 17 and 17,923 columns shortened to 16 positions. Its full scalar ledger charges 291,436,759 against 291,441,300 allowed products. Each of the two fixed Frobenius block applications pairs its inputs, for 12,096 variable multiplications together. The mixed right compiler has a 478,117-product upper bound over the admitted chunk range. The mixed cancellation compiler costs at most 527,206 products before an optional 508-product inverse. The actual decryption ledger charges 21,152,835 G2 additions, 523,708 G2 MSM points and 952 pairings. The full decryption also includes the charged scalar transforms, actual matrix multiplication, and logarithm search under the protected counts.

The sampler width is 59,678,814,697,265,625. The rank-three proof uses centered suffix rectangles with side lengths given by the step orders. Their interiors are disjoint by the last differing suffix position. The pivot equations fix one pivot tuple at each contributing suffix tuple, which gives the expanded-box probability exactly. The resulting Euclidean covolume bound supplies the rank-three part of the joint inverse, and the proof carries the same coefficient norm and witness projection through the generic extraction procedure.

Submission b2178ae2-f8d5-4507-b856-cb821c37bad0. Seed tower and mixed cubic field identity. The form compiler uses its fixed Frobenius block and correction template with the exact new block sizes.

Submission 2979b7a8-5a7c-4f87-99a2-93db793d9f80. Aligned correction and shared direction arithmetic. Uses compatible polynomial support and weighted target identities in the new grid.

Submission 52033d42-19c5-4d5c-adf2-36729b63f0fb. Six grades, direct QAP and Euclidean inverse. Retains the six-grade comparison, split correction derivation, and centered box inversion.

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Prime-period coefficient order. Specializes its integral unit basis, split evaluation and exact coefficient transposes.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Pooled masks and independent even-grade comparisons. Retains the pooled mask and separated field ties.

Submission aca34913-faf5-4dda-a689-824b9e94e0b1. Ordinary-grid compiler. Uses the source-leg grid and mixed polar transform indexing.

Submission 5c985330-5eeb-4f64-aca0-d8a270ae704a. Native seed tuples and published proof feedback. Uses its literal native oracle law and proves all tower claims for every accepted public choice.

Submission c72be5f8-a52c-4e5b-9f7b-18333c555358. Hosted centered suffix rectangle. Uses its exact cube expansion, normal mass bound and stable inverse interface.

Submission 170eea45-fca2-4219-8a67-0c7cea023671. Hosted rectangle bound and finite compiler. Specializes its finite QAP and coefficient calculations to the new tower and grid.

Submission 7a1ab31d-068f-4089-bb33-20249a334376. Published dimension-scope review feedback. Uses the actual degree-29 packing bound and the restricted quadratic rank computed for form degree 4032.

Submission 1fe246b4-7aa2-47d5-8a2b-94c7acd90bef. Hosted aligned merged widths. Adapts the aligned correction-width search and exact guard accounting at the new dimensions.

The hosted degree-3,996 packet uses 5,260 MiB and takes 52,702 million field multiplications. This candidate uses 24 additional MiB and saves 8,253 million multiplications on that comparison.

Submission e629b8d2-48e4-4e28-96db-99625e556151. Hosted degree-3996 scalar and split correction compiler. Adapts the paired Frobenius and aligned correction implementation from the shared degree-3996 compiler, with a degree-29 coefficient order and different scalar bounds.

Run python3 tools/pack.py --try submission/params.json to reproduce the gate. The exact parameter SHA-256 is 82abf3738aa526a683403f3aa29a3990dfd8fc5f92e189b8691020fa8d7c0fbb. The repository packer writes the manifest with no declared experiments.
