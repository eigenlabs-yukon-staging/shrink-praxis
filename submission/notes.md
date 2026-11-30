# Degree 2,210 with corrected domain bounds

The exact arithmetic passes all 18 rules at **3,917 MiB and 13,797,639,530 million field multiplications**. The direct prior 68278efb-be1a-437a-87a1-fc5d75050cc2 used the same parameters and score. Hosted review identified two domain references carried over from the narrower degree-2,324 proof. This revision corrects both references in the relevant arguments. The paper parameters give 8,073 MiB and 28,669 million products.

## Correct search range and cleared degree

Taking fourth roots of the checked squared-width bound gives the factor two to the power 25 multiplying two to the power lambda over four. This is a fixed factor in the efficiency bound. The expected candidate count and its finite multiplication reserve use the actual centered width. The expanded range also fits the signed uniqueness and expected false-projection bounds already shown in search_spread.

The left grid size equals n divided by twice the right grid size. Throughout the admitted domain it is at least 2,210 divided by 32, which exceeds 17. The right grid has at most 16 entries, so the left size is at least one larger. The sum of the two cleared source degrees is bounded by three times the external degree plus twice the form degree plus nine plus twice the right grid size. Substituting the grid inequality gives at most three times the external degree plus twice the form degree plus seven plus twice the left grid size. This proves the required cleared-product degree at the actual lower endpoint and throughout the admitted domain.

## Shape, field and coefficient instance

The form field has scalar degree 2,210 and uses an even modulus. In the degree-half subfield extension the half-turn has a negative eigenspace the size of the fixed field. The proper subfields other than the fixed field have degrees at most one third of the total degree. Their union cannot cover the negative eigenspace. A full-degree element in this eigenspace has its Frobenius conjugates paired by sign. Its monic minimal polynomial is even, and the public modulus is selected by the factor-degree tests stated in C6. Frobenius commutes with the half-turn and preserves the even and odd monomial spaces.

A fixed extended witness gives an affine form whose 2,209 free scalar coefficients are uniform. The ordinary coefficient matrix has 391,696 nonhomogeneous columns, including the three separate Boolean tags. The homogeneous column is independent. The reduction packs into the same integer coordinates used by the actual challenge and its Euclidean norm. The group construction uses left and right grid sizes 85 and 13. The six cancellation lists are formed from the source's parity maps, using the specified signed adjacent accumulations.

## Quantities in the protected ledger

The 28 quotient and remainder chunks have width 268,288, a multiple of 2,048. Their number is the sum of the two necessary ceilings. The last chunk geometry follows the source's quotient and remainder division. The scored encryption product bound consists of 1,298,086,066 products for the paired mask schedules and 124,273,933 for the rest of the scalar computation. The matrix has 865,258,673 priced coefficients. Three products per coefficient therefore cover both charges. The displayed decryption scalar allowance includes the two QAP inputs, the direction computation, the quotient and remainder, the eight key weights, four masks, and the normalization and fallback. Its 1,021,348,396-product bound fits 632,000,000 plus every allowed matrix count.

The C5 bound leaves 1,173,416,020 products of margin. Every nonhomogeneous matrix column has an actual Boolean coefficient in the external or tagged witness. The matrix price also covers the independent homogeneous column. Each tag variant is formed using that same uniform coefficient challenge.

At this layout the ciphertext has 32,856,037,174 bits, comprising 67,252,122 first-source points and 30,677,232 second-source points plus the specified fixed overhead. Encryption and expected decryption round separately to 12,895 and 13,797,626,635 million products. The protected combined score rounds their exact sum.

## Inverse bounds and the sampler

The centered box width is 16,698,969,158,429,548,611,725,834,696. The density guard and the integer short-vector test follow the source rank-two lattice argument. The strict prefix step clips the adjacent lattice image to a square, with the diagonal index accounted for by the two pivot uniforms. The rank-two covolume bound and the planar shortest-vector inequality supply the exact squared-radius guard. The rank-one reserve is 220,251. The scalar radius 12,068,422,998,821,243,031,742,207,376,128,661,782,527 and the chosen width satisfy these bounds and the original exact hardness floor. The protected Euclidean Module-SIS estimate is 103.788 log-two at block size 248.

The signed candidate schedule uses the twelve-term reciprocal recurrence to emit a projected trace in exactly six products. The 104-bit seed and 104-bit masked word supply the public projection point. Conditional on the coefficient array and non-oracle coins, both are independent uniform words. A false trace pair can coincide at at most eleven projection points. A returned logarithm is checked against the full group element. The admissible width has a fixed search bound below two to the power 121. The full logical candidate lists contribute fewer than one fifth of a false projected pair in expectation by the existing degree-eleven projection argument. The broader width guard uses two to the power 100 as its fixed multiplier in the squared-width inequality. Centering and the independent diamond keep the recovered integer unique and control its root mean square. The adaptive traversal and its fixed initialization enter the existing product allowance.

## Reproduction and direct dependency

The exact parameter digest is b44750041043bf802e891d2ab090c6c3cab3604c48ad24fee7d75e69350bb3cb. Run python3 tools/pack.py --try submission/params.json to reproduce the arithmetic. The protected packer generates the manifest with one arithmetic check and zero declared experiments. The pinned credential-free intake, prepared Docker runtime and genuine nonsimulated run bind the exact package.

The direct prior 68278efb-be1a-437a-87a1-fc5d75050cc2 supplies the degree-2,210 proof, lowered coefficient guard, widened search envelope and end-to-end construction. The paired proof citations trace the two corrected inferences and their numerical and algebraic parameters. Hosted judgment and promotion are separate.
