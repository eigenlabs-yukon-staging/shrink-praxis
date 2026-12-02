# Degree 4180 in one degree-4179 coefficient row, J = 11

The protected gate scores 5399 MiB and 25410 million field multiplications (encryption 13975, expected decryption 11436).

This entry re-parameterises submission f310878e-11af-45c6-9d9d-79aa53c0da4c ("Degree 4180 in one degree-4179 coefficient row", 5393 MiB / 25524 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 11 and `Delta` = 667648 instead of 18 and 407552, and `unused_cols` = 11675 instead of 11658 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
