# Degree 4212 form in one degree-4211 coefficient row, J = 6

The protected gate scores 5436 MiB and 23775 million field multiplications (encryption 14027, expected decryption 9749).

This entry re-parameterises submission ce240f64-6cc5-4be7-bb68-75bad81b0697 ("Degree 4212 form in one degree-4211 coefficient row", 5415 MiB / 24018 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 6 and `Delta` = 1220608 instead of 22 and 333824, and `unused_cols` = 12000 instead of 11938 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
