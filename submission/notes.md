# Degree 4,180 with split correction chunks and a degree-418 form tower

The exact arithmetic gate passes all 18 rules at 5,380 MiB and 27,236 million field multiplications. The ciphertext has 45,130,401,822 bits, with 86,955,698 G1 and 44,837,296 G2 elements. Encryption and expected decryption round to 14,085 and 13,152 million multiplications. The Euclidean Module-SIS calculation reports 103.703 bits at block size 246. This retuning saves 2 million multiplications from the prior exact calculation at the same size.

The coefficient order comes from Gaussian periods of degree 21 at conductor 2,017. The generator 5 and order-96 subgroup admit direct simultaneous scalar evaluation at the protected prime. The proof gives the primitive-root tests and the interpolation that recovers the integral coefficients. With 199 rows the unrolled matrix rank is 4,179. This leaves the homogeneous slot in the form field and retains the Boolean packing's Euclidean norm. The short-column schedule uses 23,726 nonconstant columns, nominal width 17, and 11,582 shortened columns. The exact sampler width is 6,142,947,653,861,041.

## Form field and Frobenius blocks

Select a degree-10 seed via its full Frobenius relation and proper-divisor exclusions at 2 and 5. Let Q be the size of its scalar field. Choose a degree-10 seed constant with the full primary order components at 2, 11 and 19. The order test holds for a primitive element, so this choice exists. Since Q is 1 modulo 418, the proof derives the binomial extension degree 418 from the order valuations. The total field degree is 4,180. Powers of the form generator are reduced in its public scalar minimal polynomial, whose lower terms sit at multiples of 418. The field half-turn acts by signs on this basis.

The adjacent Frobenius maps permute residue classes modulo 418 and have fixed blocks of order ten. Paired input products can be shared across the output rows, and the fixed coefficients of those pairs are part of the public tables. This costs 22,990 products for one map and 45,980 for both. The Frobenius exponents 2,089, 2,090 and 2,091 have successive difference one. The first two fixed fields intersect in the scalar field, and twice the first exponent has greatest common divisor two with 4,180. These identities support the proof's field ties and key-weight rank calculations.

## Split QAP and graded masks

The grid uses 110 left indices and 19 right indices in each of the three families. The left exponent residue lies in the multiples of 38 before and after conjugation. The six mask lengths are 4,179, 12,501, 8,321, 12,501, 8,321 and 8,358, totaling 54,181. For the honest weights the even grades divide by the monic form modulus, and the remaining grades are used in the same Laurent coefficient relation tested by extraction.

The split QAP keeps separate quotient and remainder lists. It uses 10 quotient chunks and 9 remainder chunks of width 387,072. The last shifts are 3,483,648 and 3,096,576. The upper degrees before leg and scale factors are 7,340,562 and 3,488,274, respectively. The proof includes the padded positions allowed by the amended right view, exact scalar lift for each tag direction, and assignment of first-right extractor records.

The decryption mask groups left-conjugate arrays by right label and left residue. There are at most 627 groups since the left representatives occupy only 11 of the 418 residue classes. Right-conjugate arrays use at most 4,180 groups by the left label and the 38 right U labels. The products of both conjugates use at most 835 groups by sum of residue representatives. Group tables depend on the public field and grid, and share fixed input pair terms. The three maps cost at most 37,620, 43,890 and 49,733 products. With the FFT and even divisions this gives a per-mask upper bound of 5,750,955 products.

## Operation ledger

Reverse and divide by the precomputed inverse series of the reversed modulus, then subtract the divisor times the quotient. This costs at most 524,288 products on inputs of degree at most twice the form degree minus two, and 1,114,112 below three times the form degree. Reversing the edges of the linear circuit gives the transpose with the same bound. The mixed correction circuits fit the fixed encryption limits of 1,541,111 and 2,619,618. The guarded encryption ledger totals 297,460,579 products against 297,465,399 allowed. Decryption's direct QAP, weight arrays, three masks, conversion and inversions together use at most 699,629,921 scalar products against a protected allowance of at least 700 million. The actual expected pairing count is 1000. Across the admitted family the ceiling is 1,020 and remains within the two reserves of 1,100 in the search ledger.

## Pointwise rank-three volume certificate

The maximum fiber gives disjoint boxes after centering each populated suffix tuple with widths equal to its step orders. These orders account for the lattice index in the rectangle expansion. The enlarged pivot cube contributes a positive diagonal correction to the Gram matrix, so its determinant comparison retains a subtraction term in the bound on the probability times the covolume.

Write the normalized sum of the suffix orders as u, with u at most V = 2823/5000000. For each u, the positive determinant correction retains a lower term linear in u. Its coefficient comes from K = 5002141/5000000, whose cube is strictly smaller than the square of T times V, with T = 1772303183/1000000. The residual upper function is increasing because the derivative of the positive term is at least 16/3, and the derivative of the subtracted term is at most K times (4 + 3V), which is at most 16/3. Evaluating at V and comparing exact rational powers gives C3 = 70811/25000. This uses the same scalar algorithms, ciphertext slots and unit prices as the preceding construction. The recomputed narrow sampler has width 6,142,947,653,861,041.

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

Submission 0e926558-0e55-40a0-8618-4b6b8e2b2c64. Public earlier field construction and hosted pairing-ledger feedback. Reuses its independently derived dense compiler and corrects the pairing bound of the admitted family from the published review. The earlier packet was rejected.

Submission f790f405-3a37-4808-92ec-22705fc38bfd. Published pivot-Gram determinant bound. Keeps its rectangle and Euclidean normalization and replaces the cut-case bound with a pointwise inequality.

Submission b04e6982-65e4-4017-8cf6-396e6f47f214. Published hosted compiler-feedback packet. Makes both weighted row functionals explicit and substitutes them into the counted right-factor compiler. The earlier packet was rejected.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The exact parameter SHA-256 is 624ca7933a9ee0b8499257c5d817ffec0a0fbd3030323e8bfa93995403e2030b. The packer writes the bound manifest with no declared experiments.
