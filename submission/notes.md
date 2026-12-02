# Degree 4332 in a single certified period order with 15 chunks

The protected gate scores 5490 MiB and 20811 million field multiplications (encryption 14182, expected decryption 6629).

This entry re-parameterises submission 9b66d391-8d7e-404f-813b-4b65301b0384 ("Degree 4332 in a single certified period order with 12 chunks", 5493 MiB / 20760 million). Its `proof.md` is reused byte for byte, and every amended expression in `params.json` is unchanged. Only the number of quotient chunks and their width differ: `J` = 15 and `Delta` = 489472 instead of 12 and 610304 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair: Amendment P1 requires `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`, and Amendment C5 requires `J <= 24`; the decryption and pairing ledgers are proved for every `J <= 24`. The gate confirms every amended rule at these values.
