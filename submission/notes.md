# Degree 2,210 with an exact rank-two radius

All 18 protected rules pass at **3,917 MiB and 13,797,639,530 million field multiplications**. The direct hosted-valid source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a scores 4,013 MiB and 4,003,038,831 million products at degree 2,324. This point lowers the ciphertext size and trades additional expected search work. The paper parameters are 8,073 MiB and 28,669 million products.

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

## Reproduction and direct source

Run python3 tools/pack.py --try submission/params.json to obtain the exact arithmetic. Parameter SHA-256 is b44750041043bf802e891d2ab090c6c3cab3604c48ad24fee7d75e69350bb3cb. The protected packer generates the manifest with one arithmetic check and zero declared experiments. The pinned intake and actual credential-free verifier run bind the parameter, proof, note and manifest files.

The direct source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a provides the complete parity field, mixed correction, scalar pricing, rank-two inverse, shifted sampler and signed native search. The paired citations show those exact proof intervals and the lower-degree and width guards in this package. The source's hosted result provides the comparison point.
