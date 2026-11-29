# Degree 3,888 with two folded right-mask inputs

The protected arithmetic checker gives 5,187 MiB and 98,153 million field multiplications, with all 18 rules passing. The exact ciphertext has 43,511,708,738 bits, including 85,323,406 G1 and 42,488,744 G2 elements. Encryption and expected decryption round to 13,703 and 84,451 million multiplications. The Euclidean Module-SIS estimate is 103.650 bits at block size 246. The hosted single-input fold uses the same 5,187 MiB and 98,168 million multiplications. The new schedule saves 15 million at that rounded size.

The coefficient order has degree 13 at prime conductor 1,327. The form field has degree 3,888, and there are 108 left digits and 18 right digits in each field family. The external Boolean witness and three internal Boolean tags use the same packed norm and group factor arrays. The 12 quotient and 11 remainder chunks have width 321,536 aligned to the 2,048-point subgroup. The maximum shifts are 3,536,896 and 3,215,360. The corresponding right-source polynomial degrees before the leg and scale factors are 7,393,810 and 3,607,058. The proof distinguishes the honest support from the padded positions permitted in the formal comparison.

## Fold both terms of the right mask

Use one independent nonzero mask scale and its zeroth, second and fourth epsilon multiples, giving six cancellation grades. The three honest even grades are divisible by the form modulus. The six transmitted lists include the exact quotients of those grades along with the ordinary three signed coefficient arrays. The corresponding even G2 bases carry the form-modulus factor, so the weighted pairing evaluations perform the same cancellation.

At each E or O leg the fixed conjugated monomial acts on both inputs in the weighted right form. Fold each resulting term of degree at least 3,888 plus 2,644 by reducing its exponent by 3,888 and multiplying the coefficient by the binomial constant. The difference is a multiple of the form modulus for each input. The conjugated and ordinary left digits have degree at most 3,852. The folded right product has degree at most 6,531. The six lengths are 3,887, 10,384, 6,496, 10,384, 6,496 and 7,774, totaling 45,421 coefficients. Taking the three even Laurent coefficients in the formal exponent comparison yields the same three field identities. The first-right extractor records, all new label counts, degree bounds and scalar comparison rules use the explicit publication.

## Exact placement for two different coefficient maps

The two folded operands use different Frobenius maps. A source degree j contributes to the half-turn term at j and to the other term at 1,153j modulo 3,888. Membership is computed separately for the two destinations. There are eight active intervals beginning at 2,762, with increases of 145 up to 3,777 and final endpoint 3,888. Each degree is classified by the set of active intervals reached by its two destinations. This gives singleton or double classes, plus 1,961 degrees which contribute to neither active interval.

The proof provides a table of all class sizes and an explicit finite allocation of the double classes to 15 mixed blocks. Every block contains two consecutive thirteen-coordinate matrix rows. Each proof-table entry specifies 26 coordinates by class, using the least unused degree of the given class. The remaining singleton classes occupy 60 pure blocks. The empty class fills the remaining positions and the last row. The mixed blocks meet 39 intervals in total, and the pure blocks meet 60, counting each occurrence in a separate block. All 3,887 nonzero degrees appear exactly once. The independent homogeneous value stays at degree zero. This is a public coordinate permutation, so coefficient Euclidean norms and the matrix-kernel reduction are unchanged.

In the two main mask rows keep the scaled coefficients before adding the contributions to the second output. Route those existing coefficients to the actual destination intervals, including both terms when their destinations lie in the same interval. There are exactly 99 block and interval incidences. At each incidence the two pulled-back row vectors and the cached column-only pair product yield one exact interval contribution per column. The explicit schedule uses both source assignments, including mixed blocks that meet three different intervals. The final suffix sums and the column transposes produce the eight updated leg operands with their fixed folded scales.

## Charged encryption and decryption

The packed matrix has 299 rows and 32,811 nonconstant columns, with ordinary width 13 and 17,400 columns shortened to 11 positions. The full scalar ledger charges 382,619,397 products against 382,620,732 allowed. The 99 incidences use the charged pair products, and their two row maps per incidence need at most 4,950 products within the 14,950 allowance. The eight final transforms per column include the fixed leg scaling in their coefficient kernels. The fixed scaling and inverse setup use at most 868 products within the 2,000 allowance.

Each of the two decryption inputs uses the matching folded tail against both weighted leg polynomials. The signs move the appropriate terms into the grade-two and grade-four quotients and the grade-one and grade-three ordinary polynomials. Each input costs at most 1,357,818 scalar products for the tail updates. The complete finite scalar ledger is at most 689,124,435 products and fits the protected scalar charge plus the actual matrix allowance. The unchanged pairing schedule uses at most 968 pairings. The bounded search and direct-key fallback retain the same exact centered sampler and security proof.

## Attribution and reproduction

Submission 6bc7f9fc-c596-4b5a-abdb-c46a76cb1366. Published single-input folded predecessor. Supplies the original degree-3,888 form and coefficient arithmetic, the first folded operand, and the accepted split correction and bounded search proof. This packet changes the fold and coefficient placement.

Submission 50ebe981-bc91-455e-8d4a-94c2aede5bae. Published direct period construction and search. Retains its degree-13 coefficient order, centered anchor, and calibrated Euclidean inverse conditions.

Submission 5a8b1c95-06fb-43d4-91e8-cbbec5c1ddf6. Independent even-grade separation. Retains the shared mask scale and six-grade comparison structure.

Submission 4687a996-2803-4a17-af9a-8b6f6b5c125d. Published right-source degree feedback. Uses the corrected zero-based quotient and remainder shifts, keeping the formal padded comparisons explicit.

Submission dbbe9a25-1da0-4637-b4d9-31be468a173d. Earlier two-input folded packet. Uses its exact suffix geometry and both-source proof, with a tighter finite block allocation and corresponding scalar ledger.

Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The parameter SHA-256 is 57b86846b2346eb322f0c92171904d309d09c818ab56a632990026e6093b3806. The repository packer generates the manifest with no declared experiments. Configured review and manual promotion are separate from this arithmetic result.
