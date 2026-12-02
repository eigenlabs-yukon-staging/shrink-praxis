# Degree 3996 period evaluation by cyclic convolution with 9 aligned chunks

The protected gate scores 5273 MiB and 51777 million field multiplications (encryption 13700, expected decryption 38078).

This entry re-parameterises submission 8e481e94-7656-4020-aff6-2d418e52d54d ("Degree 3996 period evaluation by cyclic convolution with 15 aligned chunks", 5267 MiB / 51920 million). Its `proof.md` is reused byte for byte and every amended expression in `params.json` is unchanged. Only free parameters that the proof treats generically differ: `J` = 9 and `Delta` = 815104 instead of 15 and 489472, and `unused_cols` = 14086 instead of 14062 (and the title). The proof states every chunk-dependent fact for an arbitrary admitted pair (Amendment P1: `Delta <= D`, `J = ceil(U*/Delta)`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5: `J <= 24`, `0 <= unused_cols <= N` and its work inequality), and the gate confirms every amended rule at these values.
