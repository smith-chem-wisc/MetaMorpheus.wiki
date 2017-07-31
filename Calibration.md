## Creating a New Calibrate Task
- Load .raw or .mzML data files
- Load database(s)
- Select "New Calibrate Task" tab
- Search Parameters: Make the appropriate adjustments to the settings. Try to use standard search tolerance (10-20ppm for high resolution orbitrap data)
- Modifications: Use standard modifications (e.g. fixed carbamidomethylation, variable oxidation and localize all modifications checked if using .xml database)
- Calibration Parameters: MaxDegreeOfParallelism limits the numbers of files analyzed simultaneously. Calibrating several large data files simultaneously can really slow down performance and [precautions should be taken](https://github.com/smith-chem-wisc/MetaMorpheus/wiki/Strategies-for-searching-large-datasets)
- check Non-Linear Calibration checkbox
- Select "Add the Calibration Task"
- Run all tasks!
## What should I expect?
The calibration task can take several minutes. It consists of multiple searches wherein confident peptide identifications are made and used to calibrate the MS1 and MS2 spectra in the vicinity of that scan. The "vicinity" of the scan changes depending on the density of identifications. The calibration function considers retention time, m/z and charge state. 

A results file is generated that specifies the average mass difference and standard deviation for PSM delta mass before and after calibration.

A calibrated .mzML file is produced for each input file with the text "-Calibrated" appended to the filename. File format for each .mzML file is version [1.1.O](http://www.psidev.info/mzml_1_0_0%20)

## Troubleshooting
Input files are occasionally so badly calibrated that no training points are found. This causes a failure to calibrate. A good remedy to this problem is to increase the parent mass tolerance somewhat. In practice, we often do a standard search of the uncalibrated data using a liberal parent mass tolerance. Then we create a histogram with ppm mass error on the x-axis to see the range of identifications. Then we set the calibration tolerance accordingly.