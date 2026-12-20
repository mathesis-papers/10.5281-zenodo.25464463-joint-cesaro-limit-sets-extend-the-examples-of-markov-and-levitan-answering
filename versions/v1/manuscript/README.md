# Joint Cesàro limit sets extend the examples of Markov and Levitan answering Akhmet and Tilessov's averaging question

Haobo Ma and Wenlin Zhang, 19 December 2026. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Build

Run `tectonic note.tex` with Tectonic 0.17.0, or run `pdflatex note.tex` twice with a current TeX Live distribution. The bibliography is embedded. For a fixed PDF date use `SOURCE_DATE_EPOCH=1797638400`.

## Mathematical scope

[Akhmet and Tilessov, §3, Remark 1, p. 7](https://doi.org/10.3390/math14183391) pose the averaging question. The constructions of Markov (1947), Levitan (1947) and Keller (2021) already furnish counterexamples. Section 1 verifies the same-shift separation for these examples. The [Lean theorem result](https://github.com/the-omega-institute/trureturing/blob/3e07da9880dbcc78c87ef5633301ce58db9f8b7e/D5/S1/Dynamics/Recurrence/AlphaUnpredictableAverageRefutation.lean#L705) negates the disjunction of two universal convergence assertions, using the same smooth even function for the forward and symmetric means. The written proof classifies the joint limit sets of forward and backward averages within one translation hull and deduces the possibilities for forward and symmetric averages. It also treats bounded remainders, the nonnegative input in the source, derivatives of every positive order in the constructed family and a Fourier coefficient at a prescribed nonzero frequency.
