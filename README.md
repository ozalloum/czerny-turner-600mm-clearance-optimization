# Clearance-aware optimization of a 600-mm Czerny–Turner spectrometer

Research materials for **“Clearance-aware optimization and literature-informed benchmarking of a 600-mm spherical-mirror Czerny–Turner spectrometer”** by **Othman H. Y. Zalloum** ([ORCID: 0000-0001-7282-1332](https://orcid.org/0000-0001-7282-1332)), Applied Mathematics and Physics Department, College of Applied Sciences, Palestine Polytechnic University, Hebron, Palestine.

The study examines the tradeoff between geometric image quality and optical-path clearance in a two-spherical-mirror Czerny–Turner spectrometer over 1500–1600 nm. It includes repeated optimization, active-surface clearance screening, literature-informed comparisons, and component-error studies. The designs are numerical models; the resolution estimates are engineering proxies, not measured instrumental resolving powers.

## Supplement 1

- [Supplement 1 (PDF)](supplement/ANUJR_A632_Supplement_1.pdf): geometry, validation, comparative optimization, and component-error definitions.

The article was **published online on 7 December 2026** in *An-Najah University Journal for Research – A (Natural Sciences)* (Online First), DOI: [10.35552/anujr.a.a2962](https://doi.org/10.35552/anujr.a.a2962). The journal originally accepted manuscript **ANUJR A-632** on 27 November 2026.

## Computational package

[Download the computational archive (rc5, licensing revision 6 December 2026, ZIP, 32.3 MiB)](computational/ANUJR_A632_Computational_Archive_rc5_CC-BY-NC-4.0.zip).

The rc5 source code, numerical results, figures, and historical source files are unchanged. This distribution updates licensing notices, citation metadata, documentation, and checksums; its `docs/LICENSE_HISTORY.md` records the changes and earlier permissions. It contains the recovered reference model, historical source and provenance, and revision computations covering optimization, optical-path clearance, component errors, and Austin-derived comparisons.

Extract the ZIP and start with `czerny-turner-spectrometer/README.md`, which documents the Python 3.12 environment and checks of the stored results. Full calculation and reproduction instructions are in `czerny-turner-spectrometer/docs/REPRODUCE.txt`; the run inventory is in `czerny-turner-spectrometer/docs/RUN_MANIFEST.json`.

## File integrity

[SHA256SUMS](SHA256SUMS) records the SHA-256 checksums of the uploaded research files. From the repository root, verify them with:

```sh
sha256sum -c SHA256SUMS
```

## Citation and rights

**Published article:** Zalloum, O. H. Y. (2026). Clearance-aware optimization and literature-informed benchmarking of a 600-mm spherical-mirror Czerny–Turner spectrometer. *An-Najah University Journal for Research - A (Natural Sciences).* Advance online publication. https://doi.org/10.35552/anujr.a.a2962. Volume, issue, and page numbers have not yet been assigned.

The article's Open Access statement specifies **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**. The author's original materials in the current distribution, including Supplement 1, repository documentation, computational code, figures, and derived numerical datasets and tables, are offered under the same license unless otherwise indicated.

CC BY-NC 4.0 permits noncommercial reuse subject to its terms, including attribution, a license link, and an indication of changes. **Earlier MIT and CC BY 4.0 permissions remain valid for the material they cover.** The archive's `historical_source/` directory and third-party materials retain their existing notices. This revision cannot make previously licensed material exclusively noncommercial.

See [LICENSE.md](LICENSE.md) for scope, exceptions, earlier grants, and the [full CC BY-NC 4.0 text](LICENSES/CC-BY-NC-4.0.txt).

Correspondence: [ozalloum@ppu.edu](mailto:ozalloum@ppu.edu).
