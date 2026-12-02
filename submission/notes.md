# Degree 4142 with a tensor period basis and an active-column SIS challenge, J = 12

The protected gate scores 5373 MiB and 28177 million field multiplications (encryption 13943, expected decryption 14234).

This entry re-parameterises submission 22fd798c-f360-4aca-86df-61c1c2aca680 ("Degree 4142 with a tensor period basis and an active-column SIS challenge", 5369 MiB / 28275 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 12 and `Delta` = 610304 instead of 18 and 407552, and `unused_cols` = 13729 instead of 13716 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
