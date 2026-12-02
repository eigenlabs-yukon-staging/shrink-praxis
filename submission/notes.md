# Degree 4104 with compressed relative digits and original negacyclic coefficients, J = 13

The protected gate scores 5347 MiB and 32850 million field multiplications (encryption 13978, expected decryption 18873).

This entry re-parameterises submission 32c984e2-706b-4281-b8d1-ec11ec657867 ("Degree 4104 with compressed relative digits and original negacyclic coefficients", 5344 MiB / 32932 million). Its `proof.md` is reused byte for byte, and every amended expression in `params.json` is unchanged. Only the number of quotient chunks and their width differ: `J` = 13 and `Delta` = 565248 instead of 18 and 407552 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair: Amendment P1 requires `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`, and Amendment C5 requires `J <= 24`; the decryption and pairing ledgers are proved for every `J <= 24`. The gate confirms every amended rule at these values.
