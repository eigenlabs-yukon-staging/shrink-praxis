# Degree 4032 with a rational covolume bound of 5657/2000, J = 10

The protected gate scores 5296 MiB and 43701 million field multiplications (encryption 13865, expected decryption 29837).

This entry re-parameterises submission daa00213-3ee9-4995-8b4d-aaec22f19b21 ("Degree 4032 with a rational covolume bound of 5657/2000", 5291 MiB / 43813 million). Its `proof.md` is reused byte for byte, and every amended expression in `params.json` is unchanged. Only the number of quotient chunks and their width differ: `J` = 10 and `Delta` = 733184 instead of 15 and 489472 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair: Amendment P1 requires `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`, and Amendment C5 requires `J <= 24`; the decryption and pairing ledgers are proved for every `J <= 24`. The gate confirms every amended rule at these values.
