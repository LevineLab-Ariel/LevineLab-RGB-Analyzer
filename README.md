# LevineLab RGB Analyzer

Estimate analyte concentrations from photographs of paper-based chemical sensors. The default **Synthetic demo** profile uses the red channel to illustrate blank-corrected spike recovery. The preset coefficients and concentrations are fictitious.

**[Open the analyzer](https://levinelab-ariel.github.io/LevineLab-RGB-Analyzer/)** · [Research group](https://github.com/LevineLab-Ariel) · [Report an issue](https://github.com/LevineLab-Ariel/LevineLab-RGB-Analyzer/issues)

## Try the example

Download the original [blank PNG](assets/demo-blank.png) and [spike PNG](assets/demo-spike.png) using the download icon on each image page. Use one capture per image for this digital check.

1. Open the analyzer. Choose **Synthetic demo** and **R channel** in **Calibration Model**. Open **ROI settings** and confirm **Original image pixels** and an ROI side of **40 px**. Check the coefficients below.
2. In **Recovery settings**, choose **Blank-corrected**, then select **Unspiked blank** in the sample controls. Enter `Demo blank` as the **Sample ID**. Upload the blank PNG, click **Fit**, then **Capture** and **Store**.
3. Select **Spiked sample**. Enter `Demo spike` as the **Sample ID** and `30` in **Added C (µM)**, then choose `Demo blank` under **Saved blank group**.
4. Upload the spike PNG, click **Fit**, then **Capture**. Check the displayed result and select **Store**. For both images, keep the entire square region of interest (ROI) inside the central disk.

| Digital input | Mean R, G, B | Expected apparent C |
| --- | --- | --- |
| Unspiked | 120, 169, 244 | 30.000 µM |
| Spiked | 92, 139, 217 | 58.000 µM |

The preset equation predicts a blank-corrected concentration of **28.000 µM** and a recovery of **93.3%**. These synthetic inputs check pixel sampling and arithmetic. They do not establish experimental recovery or agreement across camera color profiles.

## Measurement settings

| Setting | Synthetic demo default |
| --- | --- |
| Signal | Mean red channel value, R |
| ROI | 40 × 40 pixels in the original image |
| Prefilled equation | `R = 150 − C` |
| Concentration range | 0–100 µM |

**Original image pixels** keeps the ROI size fixed as you zoom. The analyzer requests `colorSpaceConversion: "none"` during image decoding. RGB values can still vary across browsers. Check a known ROI in a reference photograph and use the same imaging and analysis settings for standards and samples.

## Analyze experimental samples

Select **Custom / general**, enter a validated calibration and click **Activate**, or fit measured standards. Select your sampling settings and choose **Blank-corrected** under **Recovery settings**. For each sample, measure three independent unspiked strips and store them as a blank group. Select that group for the corresponding spiked replicates. Use the mean apparent concentrations of the two groups in the same units as the added concentration.

`Spike recovery (%) = 100 × (C_spiked − C_unspiked) / C_added`

The analyzer flags extrapolations and retains negative apparent blank values for correction. These values do not imply negative analyte concentrations.

Download the Excel report or copy the TSV. If the Excel library is unavailable, the download defaults to TSV. **Export session** saves settings and measurements as JSON.

Previous browser sessions are kept separately. Under **Session backup and restore**, download an available backup with **Download previous demo session (.json)** or **Download older local session (.json)**, then use **Import session (.json)** to restore it. Only import your own saved files and check the calibration before measuring.

## Credits

Developed by **Jiawei Liu** in the Levine Research Group at Ariel University.
