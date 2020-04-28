1.	Install .NET Core 3.1 Runtime from Microsoft for Windows system. https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-3.1.2-windows-x64-installer 
2.	Download the certain version of MetaMorpheus from https://github.com/smith-chem-wisc/MetaMorpheus/releases,  MetaMorpheusInstaller.msi. Double click the .msi file to install it. 
3.	Click the ‘Glyco Search’ will lead to start an O-glycopeptide search task. For quick start, one could also drag an existing .toml file to the Main panel to start a task. 
Parameters can be set in the task. Detailed parameter description is in the following parameter table.
4.	Then ‘Add the Glyco Search’ task to the Tasks panel of the main window.
5.	Drag your Database and Data files to MetaMorpheus and ‘Run All tasks’. The results will be in the same folder of the data files. 
The ‘glycol_psm.tsv’ contains all the glycopeptide spectrum matches; ‘single_psm.tsv’ contains all the regular peptide spectrum matches; ‘protein_glyco_localization.tsv’ contains the localized glycans based on protein sites; ‘seen_glyco_localizaiton.tsv’ contains all glycan localization information; ‘prose.txt’ contains search information; ‘results.txt’ contains searching time and result information.  
Details about the ‘glycol_psm.tsv’ information is in results table.
6.	To view glycopeptide spectrum match. Open MetaMorpheus -> Data -> MetaDraw, drag one data file and the  ‘glycol_psm.tsv’ file, click load button. After data is loaded, click the peptide sequence, and the peptide spectrum annotation will show up. Currently, MetaDraw can only load one MS data file each time.
7.	If you have any problem, you can look through the wiki of the Github project or leave a message to the developers.


	Default	Comments
GlycoSearch Parameters
∆	GlycanDatabasefile 	 "OGlycan.gdb"	Glycan Database
∆	IsOGlycoSearch 	 true	Otherwise, N-glyco search
	OxoniumIonFilt 	 true	Filtered by Oxonium Ion 204
	GlycoSearchTopNum 	50	Number of peptide candidate
∆	MaximumOGlycanAllowed 	4	Maximum O-glycan per peptide allowed
CommonParameters
	MaxThreadsToUsePerFile 	-	For parallel the search. The larger the better. Equal or small than the number of cores of the computer.
	ListOfModsFixed 	Carbamidomethyl on C	
	ListOfModsVariable 	Oxidation on M	
	DoPrecursorDeconvolution 	 true	
	UseProvidedPrecursorInfo 	 true	
∆	TotalPartitions 	1	Partition a large database to limit the RAM usage 
	ProductMassTolerance 	 "±20.0000 PPM"	
	PrecursorMassTolerance 	 "±10.0000 PPM"	
	ScoreCutoff 	3	least score of a matched peptide
	NumberOfPeaksToKeepPerWindow 	1000	
	MinimumAllowedIntensityRatioToBasePeak 	0.01	
	TrimMs1Peaks 	 false	
	TrimMsMsPeaks 	 false	
∆	DissociationType 	 "HCD"	The fragmentation type of first fragmented scan of a selected precursor
∆	MS2ChildScanDissociationType 	 "EThcD"	The fragmentation type of second fragmented scan of a selected precursor
Digestion Parameters
∆	MaxMissedCleavages 	3	
	InitiatorMethionineBehavior 	 "Variable"	
	MinPeptideLength 	5	
	MaxPeptideLength 	60	
	MaxModificationIsoforms 	1024	
	MaxModsForPeptide 	2	
∆	Protease 	 "StcE-trypsin"	


