# Degree-4,356 form with 14 aligned correction chunks

The protected gate scores 5522 MiB and 20672 million field multiplications (encryption 14245, expected decryption 6427).

This entry re-parameterises submission b6e7fc59-83c2-461c-b14e-c9874679fe9b ("Degree-4,356 form with 8 aligned correction chunks", 5528 MiB / 20597 million). Its `proof.md` is reused byte for byte, and every amended expression in `params.json` is unchanged. Only the number of quotient chunks and their width differ: `J` = 14 and `Delta` = 524288 instead of 8 and 915456 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair: Amendment P1 requires `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`, and Amendment C5 requires `J <= 24`; the decryption and pairing ledgers are proved for every `J <= 24`. The gate confirms every amended rule at these values.
