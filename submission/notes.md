# Tighter coefficient allowance for the single-search decoder

The source construction and proof come from Yukon submission
06f21abc-d890-4be4-8a36-0ce088fb4fb7. The size, live lattice instance, sampler,
and group construction retain that source's choices. The two polynomial
preparations use two forward and one inverse shifted-coset transform apiece.
At most 1,024 even residues each require two fixed-kernel products per mode.
The proof combines those counts with the unchanged completion, native group
arithmetic, and basis-conversion budgets to lower the priced matrix allowance.
All group tariffs and both protected objective formulas remain in force.
