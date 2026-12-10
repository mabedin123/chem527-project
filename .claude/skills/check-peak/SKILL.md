---
name: check-peak
description: Check one GC-MS peak's height and FWHM measurement in analysis.ipynb against the raw chromatogram. Use when the student asks to check, inspect or explain a single peak (a method and a standard), such as a flagged peak, a large residual, or a value that looks implausible.
---

# Check one peak against the raw chromatogram

A peak measurement is a number from code. This skill puts it back on the raw data, so the student can decide whether the number describes the peak or the code went wrong. It is the same check as the notebook's "Check the measurements by eye" step, done for one peak in more detail.

## Inputs

- A method number (1 to 32) and a standard name, such as `13` and `iodohexane`.
- If the student gives only a reason ("the widest FWHM residual"), find the peak in the notebook's output first and say which one it is.

## Before writing anything

1. The cell needs objects the notebook makes earlier: `peaks`, `chromatograms`, `flag_columns`, `responses`, `residuals` and `CHECK_WINDOW_MIN`. Add it after the residual diagnostics, so all of them exist.
2. Say in two to four sentences what the cell will show and why, as `AGENTS.md` asks, before adding it.

## Add three cells

Add new cells only. Never edit cells the student wrote.

1. **Markdown before the code:** the purpose (which peak, and why it is being checked), the scientific choice (asymmetry at half height = trailing half-width / leading half-width, 1 for a symmetric peak and above 1 for tailing; the leading half mirrored about the apex shows the same thing as a picture), and the expected output.
2. **Code**, from the template below, with `CHECK_METHOD` and `CHECK_STANDARD` set and their reason in a comment.
3. **Markdown after the figure:** one sentence on what the figure shows, then the numbers that decide the question, and what the student decided (keep, flag or exclude the peak). Ask the student for the decision; do not make it for them.

```python
CHECK_METHOD = 13  # run to check, and why
CHECK_STANDARD = "iodohexane"  # standard to check

row = peaks[(peaks["method"] == CHECK_METHOD) & (peaks["standard"] == CHECK_STANDARD)].iloc[0]
time, intensity = chromatograms[CHECK_METHOD]  # min, counts

# asymmetry at half height: trailing half-width / leading half-width, 1 for a symmetric peak, > 1 for tailing
asymmetry = (peaks["right_time"] - peaks["apex_time"]) / (peaks["apex_time"] - peaks["left_time"])
same_standard = peaks["standard"] == CHECK_STANDARD

print(f"Method {CHECK_METHOD}, {CHECK_STANDARD}: listed at {row.retention_time:.3f} min, apex at {row.apex_time:.3f} min")
print(f"height {row.height:.3g} counts, signal-to-noise {row.height / row.noise:.0f}")
print(f"FWHM {row.fwhm:.4f} min ({60 * row.fwhm:.2f} s), {row.points_across:.1f} points across; "
      f"median FWHM of {CHECK_STANDARD} over the 32 runs {peaks.loc[same_standard, 'fwhm'].median():.4f} min")
print(f"asymmetry at half height {asymmetry[row.name]:.2f}; {CHECK_STANDARD} over the 32 runs: median "
      f"{asymmetry[same_standard].median():.2f}, range {asymmetry[same_standard].min():.2f}"
      f"-{asymmetry[same_standard].max():.2f}")
print("flags:", [name.removeprefix("flag_") for name in flag_columns if row[name]] or "none")
for response in responses:
    fit = residuals[(residuals["response"] == response) & (residuals["standard"] == CHECK_STANDARD)
                    & (residuals["method"] == CHECK_METHOD)].iloc[0]
    print(f"{response}: residual {fit['residual']:+.3f} ln units, measured / predicted {np.exp(fit['residual']):.2f}")

shown = np.abs(time - row.retention_time) <= CHECK_WINDOW_MIN
baseline_ends = ([row.baseline_t0, row.baseline_t1], [row.baseline_y0, row.baseline_y1])  # min, counts
apex_level = np.interp(row.apex_time, *baseline_ends) + row.height  # counts
half_level = apex_level - row.height / 2  # counts
leading = time[shown] <= row.apex_time

fig, ax = plt.subplots(figsize=(8, 4), layout="constrained")
ax.plot(time[shown], intensity[shown], color="black", linewidth=0.7, marker=".", markersize=3, label="TIC")
ax.plot(2 * row.apex_time - time[shown][leading], intensity[shown][leading], color="tab:blue", linestyle=":",
        linewidth=1.5, label="leading half mirrored about the apex")
ax.plot(time[shown], np.interp(time[shown], *baseline_ends), color="tab:gray", linestyle="--", linewidth=1,
        label="valley-to-valley baseline")
ax.plot([row.left_time, row.right_time], [half_level, half_level], color="tab:red", linewidth=1.5, marker="|",
        markersize=12, label=f"FWHM {60 * row.fwhm:.2f} s")
ax.plot(row.apex_time, apex_level, marker="v", color="tab:red", linestyle="none", label="apex")
ax.set_xlabel("time (min)")
ax.set_ylabel("intensity (counts)")
ax.set_title(f"Method {CHECK_METHOD}, {CHECK_STANDARD}", loc="left")
ax.legend(fontsize=8, loc="upper right")
plt.show()
```

## Reading the output

- **Measured correctly** when the dashed baseline runs along the signal at both valleys, the apex marker is on the top, and the FWHM bar meets both flanks at half height.
- **Tailing** when the trailing side lies outside the mirrored leading half and the asymmetry is above the standard's usual range. Tailing widens the peak and lowers its height at about constant area, so check that height ratio × width ratio is close to 1.
- **A neighbor merged into the peak** when a second maximum or shoulder sits inside the FWHM bar. That is a measurement problem, unlike tailing.
- Quote the numbers from the output in the caption. Never write in `judgment-log.md`.
