# 005: To perform the analysis and reconfirm data and conclusion

- **Status:** done
- **Created:** 2026-11-23
- **Updated:** 2026-12-09
- **Due:** 2026-12-09

## Goal

To check the analysis once again and find if the conclusions fit the data, if there are any more anomalies. The final end result will look like when re-run the flagged-peak check and the early and late comparison, and done is when each conclusion in the notebook cites the number that supports it.

## Progress log

### 2026-11-23: Worked on forming the detailed analysis with Claude

I found the overall conclusions such as that the settings definitely affects the height and width of the peak as for example from the analysis with B, F ,G changed peak width for all 11 standards.

### 2026-12-08: baseline of runs 11, 15, 19 and 23 (mentor feedback on the draft)

- Draft feedback: the notebook did not address the different baseline of runs 11, 15, 19 and 23.
- Added a baseline step after the raw chromatograms. Starting signal (first 0.10 min): these four runs 7.6 to 8.2 × 10⁸ counts, the other 28 runs at most 1.7 × 10⁷ (gap ×44, the runs split at the largest gap, not at a chosen cutoff). 5th-percentile baseline 7.3 × 10⁶ to 1.3 × 10⁷ counts against a median of 2.4 × 10⁶.
- The four runs are exactly the runs with A low, B high and G high (thick film). Runs 31, 3 and 7 have the same A and B with the thin film and start 44 times lower, so the film thickness is what raises the starting signal.
- The valley-to-valley baseline subtracts the falling baseline under each early peak, so no measurement changes.

### 2026-12-09: widest unexplained peak, visual summary, final result

- Wrote the skill `.claude/skills/check-peak/SKILL.md` and used it on the largest FWHM residual, iodohexane in Method 13 (+0.325 ln units, 1.38 × predicted). Asymmetry at half height 1.47 against a median of 1.05 for iodohexane (range 0.79–1.48), no flags, signal-to-noise 302. Height 0.68 × predicted, so area 0.68 × 1.38 = 0.94. Decision: a real tailing peak, kept; the upper tail of the FWHM residuals is tailing, not a measurement error.
- Added the visual summary cell; it writes `visual-summary.pdf` (one letter page, two figures).
- Added the main result with its uncertainty to the conclusions: width effects ±3 %, height ±12 % (median Lenth ME as a ratio, α = 0.05), plus what the data cannot answer, and the data and code availability statement to the first cell.
- Notebook runs top to bottom from a clean start.

## Outcome

Each conclusion in the notebook now cites the number that supports it, and the two anomalies left after the draft are explained. The high baseline of runs 11, 15, 19 and 23 comes from the thick film combined with A low and B high, and the measurements handle it. The widest FWHM residual is a real tailing peak, and it is kept. The final result: B, F and G change width for all 11 standards (×0.77, ×0.64, ×1.17, ±3 %), B dominates height (×9.9 ± 12 %), C and E have no detectable effect, and split ratio and ramp rate act more strongly on late standards.
