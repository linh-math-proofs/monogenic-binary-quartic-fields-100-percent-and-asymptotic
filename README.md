# Binary and Monogenic Quartic Fields Ordered by Discriminant: Density Zero, the X^{5/6} and X^{3/4} Laws, and Integral Points on Elliptic Curves

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.25541027](https://doi.org/10.5281/zenodo.25541027)  
**Source Problem:** [arXiv:2107.05514](https://arxiv.org/abs/2107.05514)  
**Read:** [Overview](OVERVIEW.pdf) · [Research Note](RESEARCH_NOTE.pdf)

## Quick Idea (Overview)

[![Research Overview (page 1)](OVERVIEW-1.png)](OVERVIEW.pdf)
[![Research Overview (page 2)](OVERVIEW-2.png)](OVERVIEW.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/monogenic-binary-quartic-fields-100-percent-and-asymptotic/raw/main/OVERVIEW.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/monogenic-binary-quartic-fields-100-percent-and-asymptotic/raw/main/RESEARCH_NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.25541027)

Alpöge, Bhargava and Shnidman conjecture that 100% of quartic fields ordered by discriminant are not binary, and in particular not monogenic. Assuming four results from the 2026 release of Alpöge, Anonymous and Claude—rational abc, discriminant multiplicity, a uniform bound on integral points of Weierstrass curves, and the difference-height inequality underlying the sharp Mordell bounds—together with the unconditional cusp count of Chan and Koymans, we prove this for each real signature r with explicit asymptotics: binary quartic fields with |Disc L| ≤ X number c_bin,4^(r) X^{5/6} + O_ε(X^{14/17+ε}), and monogenic quartic fields number c_mon,4^(r) X^{3/4} + O(X^{3/4−δ_r}) with c_mon,4^(0) = c_mon,4^(4) = Γ(1/4)^4/(12π^3), c_mon,4^(2) = 2√2 c_mon,4^(0), and every δ_0 < 1/28, δ_2 = δ_4 < 1/140; this confirms the exponent conjectured by Bhargava, Shankar and Wang. Every monogenizer becomes an integral point on the curve Y_E^2 = X_E^3 − 432 I X_E − 1728 J, so a uniform integral-point bound makes all (I, J)-fibres bounded. The same model shows (assuming the difference-height inequality) that at most O(X^{3/4}) curves y^2 = x^3 + Ax + B with |A| ≤ X^{1/3}, |B| ≤ X^{1/2} have an integral point, which is sharp; only the lower bound ≫ X^{3/4} is unconditional.

## Repository layout

| path | what |
|---|---|
| [`OVERVIEW.pdf`](OVERVIEW.pdf) / [`OVERVIEW.tex`](OVERVIEW.tex) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) / [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Notes

- **AI assistance.** The proof search, computational verification, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_monogenic_binary_quartic_fields_100_percent_and_asymptotic,
  author       = {Linh V. H. Le},
  title        = {Binary and Monogenic Quartic Fields Ordered by Discriminant: Density Zero, the X^(5/6) and X^(3/4) Laws, and Integral Points on Elliptic Curves},
  year         = {2026},
  doi          = {10.5281/zenodo.25541027},
  url          = {https://doi.org/10.5281/zenodo.25541027}
}
```
