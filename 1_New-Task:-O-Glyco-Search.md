O-Pair Search is a new approach to identify O-glycopeptides and localize O-glycosites. Using paired collision- and electron-based dissociation spectra, O-Pair Search identifies O-glycopeptides using an ion-indexed open modification search and localizes O-glycosites using graph theory and probability-based localization. O-Pair Search reduces search times more than 2,000-fold compared to current O-glycopeptide processing software, while defining O-glycosite localization confidence levels and generating more O-glycopeptide identifications.

# Quick Start with example test files that you can use to ensure that your installation if performing correctly.
1.	Install .NET Core 3.1 Runtime from Microsoft for Windows system. https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-3.1.2-windows-x64-installer 
2.	Download the most recent version of MetaMorpheus from https://github.com/smith-chem-wisc/MetaMorpheus/releases,  MetaMorpheusInstaller.msi. On Windows systems, double click the .msi file to install it. If you already have MetaMorpheus installed, try to update it to the newest version.
3.	Download the test files (.raw data file, .toml file for parameters setting, .fasta database file) from https://uwmadison.box.com/s/ifuuy3nag8o4ill4qmx8u29pm123f9zw. Open MetaMorpheus, drag all three files to the Main panel. Click the ‘TestGlycoSearchTaskconfig’ will lead to check/change the parameters. For this example test, there is no need to change the parameters. Everything is already correctly configured. 
4.	Click ‘Run All tasks’. The results will be in the same folder of the data files. 
The ‘glyco_psm.tsv’ contains all the glycopeptide spectrum matches; ‘single_psm.tsv’ contains all the regular peptide spectrum matches; ‘protein_glyco_localization.tsv’ contains the localized glycans based on protein sites; ‘seen_glyco_localizaiton.tsv’ contains all glycan localization information; ‘prose.txt’ contains search information; ‘results.txt’ contains searching time and result information.  
Details about the ‘glyco_psm.tsv’ information is in results table.
5.	Open the glyco_psm.tsv’ with Excel, each row is describing one GlycoPSM. Please filter the GlycoPSMs with Target to be true and filter QValue with a threshold (most commonly, we keep Target GlycoPSMs with QValue < 0.01). 
6.	To view glycopeptide spectrum matches. Open MetaMorpheus -> Data -> MetaDraw, drag one data file and the ‘glyco_psm.tsv’ file, click load button. After data is loaded, click the peptide sequence, and the peptide spectrum annotation will show up. Currently, MetaDraw can only load one MS data file at a time.
7.	If you have any problem, you can look through the wiki of the Github project or leave a message to the developers by [github](https://github.com/smith-chem-wisc/MetaMorpheus/issues) or email mm_support@chem.wisc.edu. All your questions will be answered in 24 h.

# Vignette
Bottom-up mucins: https://uwmadison.box.com/s/ifuuy3nag8o4ill4qmx8u29pm123f9zw

# Glycan Databases

Users can add their own database for special purpose.

Start MetaMorpheus -> Data -> Open Data with mods/data files -> go to folder ...\MetaMorpheus\Mods_Glycan\OGlycan, paste your own glycan database file here -> Restart MetaMorpheus -> You will see your own database.

You can follow the exist glycan database files to create the new glycan database files. 

The database file should follow the following format:

    Composition based: HexNAc(1)Hex(1)Fuc(1). This is compitable with Byonic
    Structure based: (N(H)(F)). This is compitable with pGlyco2.

The program currently support the following monosaccharides. 

{"Hex"},{"HexNAc"},{"NeuAc"},{"NeuGc"},{"Fuc"},{"Phospho"},{"Sulfo"},{"Na"},{"Ac"},{"Xylose" }

(If there are special requirement, please contact the developers)


