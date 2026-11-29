# Single-cell extraction with a one-phase anchor

The native infinity-norm single-cell construction uses a one-phase
baby schedule for its centered anchor search. The finite signed
midpoint bound gives 33027/20000 times the square root of the anchor
scale, plus the fixed allowance.

The real search output is the signed largest recorded logarithm.
A local density bound controls the cases in which an increment
exceeds the anchor, yielding a tighter RMS bound for this output.

The protected gate reports 72 MiB and 99,883,421,687 million field
multiplications. No ciphertext or hardness parameter changed.
