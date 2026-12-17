# June 2025 MWO G2P speckle-interferometry manuscript

LaTeX manuscript skeleton for **all PJM targets** observed June 22–24, 2025. T1–T4 are particularly interesting comparison targets and have a separate results subsection; the T-series is not the whole analysis.

## Build

Use a standard LaTeX distribution:

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The bibliography is a placeholder pending verified references; no journal format or author list is assumed. No observational conclusions have been entered.

## Layout

- Abstract and unnumbered Introduction
- 1. Target Selection (all PJM targets)
- 2. Equipment and Observation Strategy
- 3. Methods
- 4. Results
  - 4.1 June 22 Data
  - 4.2 June 23 Data
  - 4.3 June 24 Data
  - 4.4 T# Target Comparison
- 5. Discussion
- 6. Conclusion

## Research validation checklist

- [ ] Compile a complete PJM target/reference inventory from `MWO60_06-25-refrence.xlsx`
- [ ] Verify dates, filters, exposure metadata, and calibrator identifiers against raw FITS files
- [ ] Resolve the date-dependent plate orientation and even/odd reflection convention
- [ ] Report separation/position angle with propagated uncertainties and quality flags
- [ ] Independently identify earlier T-series measurements and observation epochs
- [ ] Insert only validated figures, tables and bibliography entries

