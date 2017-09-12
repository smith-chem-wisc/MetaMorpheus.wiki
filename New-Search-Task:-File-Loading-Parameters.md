<p align="center">
<img src="https://user-images.githubusercontent.com/16841846/30334813-44f975f2-97a6-11e7-8a51-e329de61e1d4.png" width="600">
</p>

1. Use Provided Precursor -- Specifies that the precursor mass reported in the raw data file should be used as one of the options in the search. 
2. Deconvolute Precursors -- Look back at the isolation window for all possible precursors that could be reasonable co-fragmented. This can produce large differences in precursor mass depending on the charge state and m/z of the fragmented peak.
3. Deconvolution Intensity Ratio -- Limits acceptable ratio of averagine peak intensity versus observed peak intensity.
4. Deconvolution Max Assumed Charge State -- The default is conservatively set at 10 for bottom-up data. This value should be increased in top-down searches to some other appropriate value.
5. Deconvolution Mass Tolerance -- Sets the stringency for the spacing of isotopic peaks. Default as 5 ppm.
6. Trim MS1 Peaks -- If checked, some MS1 peaks are removed based on the rules below. The effect of peak removal is significant improvement to search speed and also fewer false positive matches to baseline noise peaks.
7. Trim MS/MS Peaks -- If checked, some MS2 peaks are removed based on the rules below. The effect of peak removal is significant improvement to search speed and also fewer false positive matches to baseline noise peaks.
8. Top N Peaks -- Maximum (upper bound) number of peaks to consider in both MS1 and MS2.
9. Minimum Ratio -- Trim all peaks whose intensity, when divided by the maximum intensity peak in the scan, is below this ratio. The default is 0.01 (1%).
X. Dispose of files when done -- When checked, the same file may be needed to loaded multiple times. This is done to limit the memory footprint and allow searching of larger datasets. There is no impact on results but the search time may be increased.