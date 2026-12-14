# LevineLab RGB Analyzer

A browser-based RGB analyzer for image-based chemical sensing. It supports calibration, spot measurements, concentration estimates, and blank-corrected spike recovery.

The default Amiloride–Hg(II) profile uses the R channel, a 40 × 40 pixel region in the original image, and the 0–80 µM calibration:

`R = −0.9433375 × C + 125.68075`

To reproduce measurements, select **Original image pixels** for the ROI mode and verify the RGB reading with a reference image in the browser you use. The browser is requested to decode images with `colorSpaceConversion: "none"`; results may still vary between browser implementations.

For matrix spike recovery, save the unspiked sample as a blank, then select that blank for the spiked sample. The reported recovery is `(C_spiked − C_blank) / C_added × 100%`.

**Developed by Jiawei Liu in the Levine Research Group at Ariel University.**
