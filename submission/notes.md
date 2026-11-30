# Degree 2,296 with an exact rank-two radius

All 18 protected rules pass at **3,989 MiB and 5,330,785,019 million field multiplications**. The direct hosted-valid source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a scores 4,013 MiB and 4,003,038,831 million products at degree 2,324. This point lowers the ciphertext size and trades additional expected search work. The paper parameters are 8,073 MiB and 28,669 million products.

## Shape, field and coefficient instance

The form field has scalar degree 2,296 and uses an even modulus. In the degree-half subfield extension the half-turn has a negative eigenspace the size of the fixed field. The proper subfields other than the fixed field have degrees at most one third of the total degree. Their union cannot cover the negative eigenspace. A full-degree element in this eigenspace has its Frobenius conjugates paired by sign. Its monic minimal polynomial is even, and the public modulus is selected by the factor-degree tests stated in C6. Frobenius commutes with the half-turn and preserves the even and odd monomial spaces.

A fixed extended witness gives an affine form whose 2,295 free scalar coefficients are uniform. The ordinary coefficient matrix has 391,696 nonhomogeneous columns, including the three separate Boolean tags. The homogeneous column is independent. The reduction packs into the same integer coordinates used by the actual challenge and its Euclidean norm. The group construction uses left and right grid sizes 82 and 14. The six cancellation lists are formed from the source's parity maps, using the specified signed adjacent accumulations.

## Quantities in the protected ledger

The 29 quotient and remainder chunks have width 258,048, a multiple of 2,048. Their number is the sum of the two necessary ceilings. The last chunk geometry follows the source's quotient and remainder division. The scored encryption product bound consists of 1,348,615,065 products for the paired mask schedules and 124,278,091 for the rest of the scalar computation. The matrix has 898,944,615 priced coefficients. Three products per coefficient therefore cover both charges. The displayed decryption scalar allowance includes the two QAP inputs, the direction computation, the quotient and remainder, the eight key weights, four masks, and the normalization and fallback. Its 1,021,348,396-product bound fits 632,000,000 plus every allowed matrix count.

The C5 bound leaves 1,223,940,689 products of margin. Every nonhomogeneous matrix column has an actual Boolean coefficient in the external or tagged witness. The matrix price also covers the independent homogeneous column. Each tag variant is formed using that same uniform coefficient challenge.

At this layout the ciphertext has 33,461,675,671 bits, comprising 64,891,705 first-source points and 33,035,718 second-source points plus the specified fixed overhead. Encryption and expected decryption round separately to 13,194 and 5,330,771,825 million products. The protected combined score rounds their exact sum.

## Inverse bounds and the sampler

The centered box width is 2,492,645,489,796,184,018,544,485,446. The density guard and the integer short-vector test follow the source rank-two lattice argument. The strict prefix step clips the adjacent lattice image to a square, with the diagonal index accounted for by the two pivot uniforms. The rank-two covolume bound and the planar shortest-vector inequality supply the exact squared-radius guard. The rank-one reserve is 220,251. The scalar radius 80,849,934,045,244,552,904,791,316,440,555,062,296,575 and the chosen width satisfy these bounds and the original exact hardness floor. The protected Euclidean Module-SIS estimate is 103.538 log-two at block size 247.

The signed candidate schedule uses the twelve-term reciprocal recurrence to emit a projected trace in exactly six products. The 104-bit seed and 104-bit masked word supply the public projection point. Conditional on the coefficient array and non-oracle coins, both are independent uniform words. A false trace pair can coincide at at most eleven projection points. A returned logarithm is checked against the full group element. The selected width lies inside the source search guard. Its full logical candidate lists satisfy the source projection bound and exact verification work. Centering and the independent diamond keep the recovered integer unique and control its root mean square. The adaptive traversal and its fixed initialization enter the existing product allowance.

## Reproduction and direct source

Run python3 tools/pack.py --try submission/params.json to obtain the exact arithmetic. Parameter SHA-256 is 65f10c38ddc57a7ac5a65a63e78d09188c457fa312805af180d8f2b8305e8059. The protected packer generates the manifest with one arithmetic check and zero declared experiments. The pinned intake and actual credential-free verifier run bind the parameter, proof, note and manifest files.

The direct source 9d1d28a6-57e3-44ef-b586-aba3017e8c2a provides the complete parity field, mixed correction, scalar pricing, rank-two inverse, shifted sampler and signed native search. The paired citations show those exact proof intervals and the lower-degree and width guards in this package. The source's hosted result provides the comparison point.
