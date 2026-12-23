# LevineLab RGB Analyzer

A browser-based RGB analysis tool for paper-based chemical sensors, supporting linear calibration, analyte quantification, and spike recovery calculations.

The default Amiloride–Hg(II) profile enables quantitative analysis of fluorescent paper strips and blank-corrected spike recovery calculations for water samples.

**[Open the analyzer](https://levinelab-ariel.github.io/LevineLab-RGB-Analyzer/)** · [Research group](https://github.com/LevineLab-Ariel) · [Report an issue](https://github.com/LevineLab-Ariel/LevineLab-RGB-Analyzer/issues)

## Application preview

<p align="center">
  <img src="assets/hg-measurement.png" width="320" alt="Smartphone-based RGB measurement of amiloride-loaded paper strips">
  <img src="assets/hg-results.png" width="320" alt="Blank-corrected spike recovery analysis">
</p>

*Representative smartphone screenshots showing RGB extraction and blank-corrected spike recovery analysis.*

## Features

- Extraction of mean RGB values and standard deviations from a selected region of interest (ROI).
- Selection of Average RGB, R, G, B, or luminance as the analytical signal.
- Multiple sensor profiles and customizable calibration parameters.
- Linear calibration using an existing equation or measured standards.
- Adjustable ROI dimensions and original-image-pixel measurements.
- Replicate measurements and statistical analysis, including SD and RSD.
- Direct and blank-corrected recovery calculations.
- Data export in Excel or TSV format.
- Session backup and restoration using JSON files.

## How to use

1. Open the analyzer in a web browser.
2. Select the appropriate sensor profile and verify the
   analytical signal, calibration equation, concentration
   range, and ROI settings.
3. Upload the original photograph and position the sensing
   spot within the ROI.
4. For blank-corrected spike recovery, select **Unspiked blank**
   and capture the replicate measurements of the unspiked sample.
5. Select **Store** to save the blank group.
6. Select **Spiked sample**, choose the corresponding
   **Saved blank group**, and enter the added analyte
   concentration in **Added C**.
7. Capture the replicate measurements and select **Store**
   to save the spiked sample group.
8. Review the calculated concentrations, SD, RSD, and recovery.
9. Copy or download the analytical report.

## Measurement settings

### Amiloride–Hg(II) profile

| Parameter | Default setting |
| --- | --- |
| Analytical signal | R channel |
| Region of interest | 40 × 40 original image pixels |
| Calibration equation | R = −0.9433375 × C + 125.68075 |
| Calibration range | 0–80 µM |
| Recovery method | Blank-corrected spike recovery |

The prefilled calibration parameters correspond to the amiloride-based Hg(II) sensing application. Users should verify the calibration equation, concentration units, and working range for their specific experimental conditions.

## Recovery calculations

### Direct recovery

`Recovery (%) = (C_measured / C_reference) × 100`

### Blank-corrected spike recovery

`Recovery (%) = [(C_spiked − C_unspiked) / C_added] × 100`

For blank-corrected spike recovery, measure and store the unspiked sample as an **Unspiked matrix blank**. Select the corresponding saved blank group when analyzing the spiked sample.

The analyzer retains negative apparent concentrations for background correction and flags estimates outside the active calibration range.

## Image measurement and reproducibility

The **Original image pixels** mode maintains a fixed ROI size in the original photograph regardless of the display magnification.

The analyzer requests image decoding with `colorSpaceConversion: "none"` to minimize browser-dependent color conversion. RGB values may still vary between browser implementations.

Users should verify RGB measurements using a reference image and maintain consistent imaging and analysis conditions for standards and samples.

## Software dependencies

The analyzer is implemented using HTML, CSS, and JavaScript
and runs directly in a modern web browser.

Excel export is supported by
[SheetJS Community Edition](https://sheetjs.com/) (version 0.20.3),
loaded from the official SheetJS CDN.

If the Excel library is unavailable, the report can be
exported in TSV format.

## Research application

The default amiloride–Hg(II) profile was developed for the
analysis of fluorescent paper-based sensors for Hg(II)
detection in water samples.

The analyzer supports the determination of RGB-derived
analytical signals, concentration estimation using linear
calibration equations, and blank-corrected spike recovery
calculations.

Custom calibration parameters and analytical signals can
also be configured for other chemical sensing applications.

## Related software

[Smart Fe-RGB Analyzer](https://github.com/LevineLab-Ariel/Smart-Fe-RGB-Analyzer) was developed for the analysis of fluorescent paper strips used in Fe(III) sensing.

## Credits

Developed by **Jiawei Liu** in the Levine Research Group, Department of Chemical Sciences, Ariel University, Israel.
