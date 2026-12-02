# Convex anisotropic bound with 12 aligned correction chunks

The protected gate scores 5469 MiB and 21199 million field multiplications (encryption 14160, expected decryption 7040).

This entry is a re-parameterisation of submission 1b9671bd-09d1-4e91-9b20-d36c2e33c9fb ("Convex anisotropic bound with 6 aligned correction chunks", 5485 MiB / 21124), whose `proof.md` is reused byte for byte. The only changes are the number of quotient chunks and their width: `J` = 12 and `Delta` = 610304 (instead of 6 and 1220608), and the title. The proof states every chunk-dependent fact for an arbitrary admitted pair: Amendment P1 requires `Delta <= D`, `J = ceil(U*/Delta)` with `U* = (D-1) + nu*nc`, `J' = 1`, `nu | Delta`, `n <= D`; Amendment C5 requires `J <= 24`; the decryption-work and pairing ledgers (C5, C7, dec_pairings) are proved for all `J <= 24`. The same proof text was already used unchanged by the J = 22 entry 7fa4c8dc and the J = 6 entry 1b9671bd. With 610304 = 298 * 2048 and ceil(7322715 / 610304) = 12, every one of these premises holds, and the gate confirms all amended rules.

Effect: fewer G1 quotient powers (Delta - Delta/nu shrinks), so a smaller ciphertext than J = 6, at the price of more G2 correction bases and multi-scalar-multiplication points, so a little more time. The point (5469, 21199) is not dominated by any valid entry listed when it was prepared.
