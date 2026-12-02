# Degree 4104 with one degree-4103 coefficient row, J = 12

The protected gate scores 5355 MiB and 31758 million field multiplications (encryption 13863, expected decryption 17896).

This entry re-parameterises submission 81f92c3f-4e75-4f5b-a47d-4bf838b058f0 ("Degree 4104 with one degree-4103 coefficient row", 5354 MiB / 31784 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 12 and `Delta` = 610304 instead of 14 and 524288, and `unused_cols` = 13496 instead of 13491 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
