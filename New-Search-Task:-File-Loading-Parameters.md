<p align="center">
<img src="https://user-images.githubusercontent.com/16841846/40325927-20df6a8c-5d03-11e8-97a9-f062cff249ce.png" width="600">
</p>

1. Task Name -- You may add a custom task name, which is stored in the results directory.
2. Use Provided Precursor -- Specifies that the precursor mass reported in the raw data file should be used as one of the options in the search. 
3. Deconvolute Precursors -- Look back at the isolation window for all possible precursors that could be reasonable co-fragmented. This can produce large differences in precursor mass depending on the charge state and m/z of the fragmented peak.
4. Deconvolution Max Assumed Charge State -- The default is conservatively set at 10 for bottom-up data. This value should be increased in top-down searches to some other appropriate value.
5. Trim MS1 Peaks -- If checked, some MS1 peaks are removed based on the rules below. The effect of peak removal is significant improvement to search speed and also fewer false positive matches to baseline noise peaks.
   Trim MS2 Peaks -- If checked, some MS2 peaks are removed based on the rules below. The effect of peak removal is significant improvement to search speed and also fewer false positive matches to baseline noise peaks.
6. Top N Peaks -- Maximum (upper bound) number of peaks to consider in both MS1 and MS2.
7. Minimum Intensity Ratio -- Trim all peaks whose intensity, when divided by the maximum intensity peak in the scan, is below this ratio. The default is 0.01 (1%).