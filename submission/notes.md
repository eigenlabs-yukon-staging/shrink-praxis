# Checked direct interval and traversal bounds, J = 8

The protected gate scores 5501 MiB and 20693 million field multiplications (encryption 14205, expected decryption 6489).

This entry re-parameterises submission 10f8d11a-c8d4-4a23-954f-029cf302049c ("Checked direct interval and traversal bounds at 5488 MiB", 5488 MiB / 20926 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 8 and `Delta` = 915456 instead of 22 and 333824, and `unused_cols` = 11436 instead of 11398 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
