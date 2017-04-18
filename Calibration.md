## Creating a New Calibrate Task
- Load .raw or .mzML data files
- Load database(s)
- Select "New Calibrate Task" tab
- Search Parameters: Make the appropriate adjustments to the settings. Try to use standard search tolerance (10-20ppm for high resolution orbitrap data)
- Modifications: Use standard modifications (e.g. fixed carbamidomethylation, variable oxidation and localize all modifications checked if using .xml database)
- Calibration Parameters: Maximum Parallel Calibrations = -1 allows all computer cores to be used; check Non-Linear Calibration
- Select "Add the Calibration Task"
- Run all tasks!
## What should I expect?
The calibration task can take several minutes. It consists of multiple searches wherein confident peptide identifications are made and used to calibrate the MS1 and MS2 spectra in the vicinity of that scan. The "vicinity" of the scan changes depending on the density of identifications. The calibration function considers retention time, m/z and charge state.

An initial search is performed. Then two text files are generated with the names rawfilename_beforesc1.ms1dptsv rawfilename_beforesc1.ms2dptsv. These two text files contain the list of points that are used for calibration. After calibration, another search is performed to determine if the number of identified PSMs has increased. The calibration processed is iterated until the number of new PSMs stops increasing. Then, a final search is performed. 

A results file is generated that specifies the average mass difference and standard deviation for PSM delta mass before and after calibration.

A portion of a typical results file is shown below. You see that the number of training points increased and that the average and standard deviations decreased.

		Round 1
			Training points: 221658
			Ms1meanSd: (0.000234038175863234, 0.0013489157941418)
			Ms1MassChargeSeen: 181325
			Ms1MassChargeSeenAndIgnoredBecause too many: 13
			Ms2meanSd: (-0.000148699789786606, 0.00210416405789904)
			Ms2MassChargeSeen: 616249
			Ms2MassChargeSeenAndIgnoredBecause too many: 136
			Ms1Calibration function: Linear numFeatures: 4 transform num outputs: 4
			Ms2Calibration function: Linear numFeatures: 4 transform num outputs: 4
		Round 2
			Training points: 238437
			Ms1meanSd: (0.000205594830258984, 0.00103156932990676)
			Ms1MassChargeSeen: 271525
			Ms1MassChargeSeenAndIgnoredBecause too many: 26
			Ms2meanSd: (-2.66108016580029E-05, 0.00198002723725214)
			Ms2MassChargeSeen: 617566
			Ms2MassChargeSeenAndIgnoredBecause too many: 145
			Ms1Calibration function: Linear numFeatures: 3 transform num outputs: 3
			Ms2Calibration function: Linear numFeatures: 3 transform num outputs: 3
