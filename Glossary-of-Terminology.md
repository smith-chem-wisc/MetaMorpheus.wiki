**All Scores**  -- The scores of all the theoretical peptides that were searched against the spectrum. This is only reported if e-Value calculations are specified in the search task.

**Ambiguity Level** -- Ambiguity level as defined by [Smith et al](https://www.nature.com/articles/s41592-019-0573-x). This classification was originally designed for proteoform identifications, but is equally effective at communicating ambiguity in peptide identifications. See its [Wiki page](https://github.com/smith-chem-wisc/MetaMorpheus/wiki/Ambiguity#ambiguity-level) for details.

**Base Sequence** -- The peptide amino acid sequence without modifications.

**Base Sequences Mapped** -- The base sequence of the protein that was matched with the fragments in the experiment.

**Best Peptide Notch QValue** -- The **QValue Notch** for the peptide in the protein group with the highest scoring peptide spectrum match.

**Best Peptide Score** -- The MetaMorpheus **Score** of the peptide in the protein group with the highest scoring peptide spectrum match.

**Contaminant** -- Specifies if the peptide's parent protein is from a contaminant database, "Y", or not "N". 

**Cumulative Decoy** -- The target/decoy approach for determination of **FDR** yields lists of peptides and proteins matching either target or decoy. These commingled lists are sorted by score. The top scoring decoy match is labeled as 1. Each additional match to decoy is incremented by one. The total count of decoy matches scoring at or above a particular score at any point in the list is reported as **Cumulative Decoy**. **Cumulative Decoy** divided by **Cumulative Target** is the **FDR**.

**Cumulative Decoy Notch** -- The cumulative number of decoys specific to the specified notch.

**Cumulative Target** -- The target/decoy approach for determination of **FDR** yields lists of peptides and proteins matching either target or decoy. These commingled lists are sorted by score. The top scoring target match is labeled as 1. Each additional match to target is incremented by one. The total count of target matches scoring at or above a particular score at any point in the list is reported as **Cumulative Target**. **Cumulative Decoy** divided by **Cumulative Target** is the **FDR**.

**Cumulative Target Notch** -- The cumulative number of targets specific to the specified notch.

**Decoy** -- Specifies if the peptide is a decoy peptide "Y", or not "N".

**Decoy/Contaminant/Target** -- Each peptide spectral match, unique peptide and protein is assigned as decoy (D)/contaminant (C)/or target (T). The preference in assignment is D>C>T.

**Delta Score** -- The MetaMorpheus score difference between the reported peptide and the next highest scoring peptide. If the next highest scoring peptide has the same score, both peptides are reported in the same row (ambiguity) and the next highest scoring peptide is used for the delta score. Thus, a delta score of 0 is not possible.

**Detection_“filename”** -- When simultaneously searching multiple raw files, MetaMorpheus outputs the detection type of the given peak across all files with each file having its own column, named Detection_”filename”. The column named “Detection_X” corresponds to the detection method for the peak obtained from file X. 

**Different Peak Matches**

**eScore** -- An expectation score for the PSM (high is good). This is only reported if e-Value calculations are specified in the search task.

**Essential Sequence** -- The full sequence containing only database-defined modifications and absent of fixed/variable modifications.

**eValue** - The expectation value for the PSM (low is good). This is only reported if e-Value calculations are specified in the search task.

**File Name** -- The filename and path that contained the scan used in the identification.

**Fragment Sequence Coverage** -- Fraction of the protein that can be matched with the fragment sequence.

**Full Sequence** -- The complete peptide sequence containing all variable and localized modifications.

**Full Sequences Mapped** -- The full sequence of the protein that was matched with the fragments in the experiment.

**Gene** -- The gene name associated with the protein.

**Gene Name** -- The gene name associated with the identified peptide's parent protein.

**Identified Sequence Variations** -- If the search was conducted using a database containing annotated sequence variants, this column displays the sequence variant that is identified by the PSM or peptide. To be considered as identified, the variant must satisfy one of two conditions. The first condition being that the peptide and variant must intersect creating a base sequence different than that which would be observed by digestion of the canonical, non-variant containing protein. The second condition is that the variant creates a proteolytic cleavage site which results in a peptide sequence that would not exist in the non-variant protein.

**Improvement Possible** -- The increase in the MetaMorpheus score produced by localization of the modification to the position specified in the Full Sequence.

**Intensity_“filename”** -- When simultaneously searching multiple raw files, MetaMorpheus outputs the quantified intensity of the given peak across all files with each file having its own column, named Intensity_”filename”. The column named “Intensity_X” corresponds to the peak intensity obtained from file X. 

**Localized Scores** -- If there is no ambiguity (only one peptide was assigned), then there is an attempt to localize the mass difference between the experimental and theoretical precursor masses. This mass difference is "placed" on each possible amino acid, and the resulting peptide score is calculated and reported in this column. Each reported score represents an amino acid (N-to-C) that the mass difference was "localized" to.

**Mass Diff (Da)** -- The absolute mass difference between the observed and theoretical precursor mass. (Calculated as observed-theoretical).

**MassDiff (ppm)** -- The ppm mass difference between the observed and theoretical precursor mass. (Calculated as observed-theoretical).

**Matched Ion Counts** -- The number of product ions found for each series.

**Matched Ion Series** -- The found product ions and their respective charges.

**Matched Ion Mass Diff (Da)** -- The absolute mass differences between the observed and theoretical product ion masses. (Calculated as observed-theoretical). Order can be found in **Matched Ion Series** 

**Matched Ion Mass Diff (Ppm)** -- The ppm mass differences between the observed and theoretical product ion masses. (Calculated as observed-theoretical). Order can be found in **Matched Ion Series** 

**Matched Ion Mass-To-Charge Ratios** -- The theoretical m/zs that were matched to the observed spectrum. 

**Matched Ion Intensities** -- The observed intensities for the matched product ions.

**MBR Score** -- The measurement to evaluate the MBR identification, calculated by getting the geometric mean four factors (ex. The distribution similarity between the anchor and donor peptide on their retention time, mass error, matched scan and intensity). The score from 1 to 100, higher scores are better.

**Missed Cleavages** -- Digestion of proteins into peptides by proteases (e.g. trypsin) is occasionally incomplete. Users may specify the number of allowed missed cleavages to compensate for incomplete digestion of proteins. This expands the search space. Commonly, two missed cleavages are allowed. However, observation of missed cleavages should be expected as a rare event. For non-specific digestions, the number of missed cleavages is often reported as (the peptide length - 1).

**Modification Info List**

**Mods** -- The name(s) of the modification(s) on the peptide.

**Mods Chemical Formulas** -- The chemical formula(s) of the identified modification(s).

**Mods Combined Chemical Formula** -- The aggregated chemical formula of all identified modification.

**MS2 Retention Time** -- The retention time (min) at which the MS2 scan for a given peak was initiated/obtained.

**Next Amino Acid** -- Amino acid in the protein that is next in line on the C-terminal end.

**Normalized Spectral Angle** -- Normalized Spectral Angle is used to measure the similarity between two spectra. Two identical spectra will have a spectral angle of 1, whereas two completely different spectra will have a spectral angle of 0. 
$Spectral Angle = 1 + 2\frac{cos^{-1}(\hat{V}\_{library} \cdot \hat{V}_{experiment})}{\pi}$

**Notch** -- A narrow mass window in which the is an allowed mass difference between the experimentally observed peptide and the best matching theoretical peptide. This is an arbitrary number that signifies the notch's category.

**Num Charge States Observed** -- The number of unique charge states a precursor peptide was found to exist as. Only MS1 evidence is required for an observation.

**Num Experimental Peaks** -- The number of experimental peaks (post-peak trimming) in the MS2 scan.

**Num Variable Mods** -- The number of variable modifications matched to a peptide.

**Number of Peptides** -- (Protein Groups Output) -- Number of unique+shared peptides observed that match to the specified protein group.

**Number of Proteins in Group** -- (Protein Groups Output) -- The number of proteins in the protein group. Multiple proteins are associated with a peptide identification when parsimony cannot distinguish between the options.

**Number of Unique Peptides** -- (Protein Groups Output) -- Number of distinct peptides listed under **Unique Peptides** for the protein group. mzIdentML output's MS:1001097 (distinct peptide sequences) carries the same number.

**Organism**

**Organism Name** -- The database specified organism that the peptide's parent protein originated from.

**Peak Apex Mass Error (ppm)** -- The difference between the theoretical mass and the precursor monoisotopic mass.

**Peak Charge**

**Peak Detection Type** -- Describes how a peak was detected for quantification. Typically, MSMS and MBR (match between runs).

**Peak intensity** -- Intensity of the MS1 peak. The sum of intensity from each peak of the apex isotopic envelope.

**Peak MZ** -- The measured MS1 m/z for the peak.

**Peak RT Apex** -- The retention time (min) at which a peak is most intense.

**Peak RT End** -- The retention time (min) at which a peak is last detected.

**Peak RT Start** -- The retention time (min) at which a peak is first detected.

**Peak Split Valley RT** -- The retention time of the valley separating the current peak from the next closest peak.

**PEP** -- Posterior Error Probabilities are calculated by a percolator-like gradient-boosted binary decision tree [ref](https://doi.org/10.1021/acs.jproteome.0c00838). This value represents the probability that a given spectral match is incorrect.

**PEP Q-Value** -- A traditional Q-Value calculation with results ranked by ascending PEP, as opposed to the Q-Value column which is ranked by descending MetaMorpheus score. This value represents the probability that a given result is wrong, in the set containing all matches with a PEP value less than or equal to the given result. 

**Peptide Description** -- A brief statement regarding the peptide's digestion.

**Peptide Monoisotopic Mass** -- The mass of the peptide calculated from atoms in their most abundant isotopic form (12C, 16O, 14N, etc.). This is the uncharged (neutral) mass.

**Precursor Charge** -- The charge of the isolated precursor peptide.

**Precursor Mass** -- The neutral (uncharged) mass of the peptide.

**Precursor MZ** -- The mass to charge of the isolated precursor peptide. This is not necessarily the selected MZ for isolation. 

**Precursor Scan Number** -- The scan number of the most recent MS1 scan.

**Previous Amino Acid** -- The amino acid in the protein preceding the specified peptide.

**Protein Accession** -- The accession number of the protein as specified in the protein database.

**Protein Cumulative Decoy** -- The protein group of all decoy proteins matching below the given Q-Value.

**Protein Cumulative Target** -- The protein group of all target proteins matching below the given Q-Value.

**Protein Decoy/Contaminant/Target**

**Protein Full Name** -- The full name of the protein as specified in the protein database.

**Protein Group**

**Protein Name** -- The full name of the peptide's parent protein.

**Protein QValue** -- The possibility that we get a decoy protein from a given protein set.

**Protein Unmodified Mass**

**PSM Count** -- (Protein Groups Output) -- The number of peptide spectral matches below with a Q-Value <0.01 observed for all peptides assigned to the protein group.

**PSMs Mapped** -- Number of MS2 PSMs that mapped to the precursor peptide. This correlates to the number of peptide fragmentation events seen for the given precursor.

**QValue** -- The q-value for the identification, calculated as the number of cumulative decoys (false positives) divided by the number of cumulative targets (true positives).

**QValue Notch** -- The notch specific q-value for the identification, calculated as the number of cumulative notch decoys (false positives) divided by the number of cumulative notch targets (true positives).

**Scan Number** -- The scan number is specified in the header of each scan. The scan number reported usually contains the MS2 data used in the peptide spectral match. It is possible for multiple co-isolated peptides to be matched to the same scan number.

**Scan Retention Time** -- The experimental time (in minutes) that the scan was acquired.

**Score** -- MetaMorpheus score is incremented by one for each matching b- and y-ion. c- and z.-ions are used for ETD. The number after the decimal is the fraction of total peak intensity from the MS2 scan that can be assigned to the particular peptide spectral match.

**Sequence Coverage** -- (Protein Groups Output) -- Displays amino acids in the protein observed in any peptide spectral match with a Q value <0.01 for each protein in the group, with the "|" character as the delimiter. Lowercase residues were not observed. Uppercase residues were observed.

**Sequence Coverage %** -- (Protein Groups Output) -- The fraction of amino acids in the protein observed in any peptide spectral match with a Q value <0.01.

**Sequence Coverage with Mods**

**Sequence Variations** -- Sequence variants identified.

**Shared Peptides** -- (Protein Groups Output) -- Peptides of this protein group that another protein group of the search also contains.

**Splice Sites** -- If the search was conducted using a database that contains annotated splice sites, this column contains splice sites which the PSM or peptide crossed.

**Start and End Residues In Protein** -- The one-based amino acid positions of the peptide in the parent protein(s).

**Theoretical MZ** -- Mass obtained from the precursor monoisotopic mass divided by its deconvoluted charge.

**Theoreticals Searched** -- The number of theoretical peptides searched against the spectrum. This is only reported if e-Value calculations are specified in the search task.

**Total Ion Current** -- The total ion current of the MS2 spectrum. This is the sum of intensities from every MS2 peak. These intensities can come from fragmentation of multiple precursors depending on the selectivity for fragmentation (aka isolation width) and crowdedness of the MS1 spectrum.

**Unique Peptides** -- (Protein Groups Output) -- Peptides that no other protein group of the search contains. A peptide that several database proteins share is unique to the group when those proteins are all in this one group (e.g. calmodulin, P0DP23|P0DP24|P0DP25), or when protein parsimony did not need the others. Judged among every protein group the search keeps, whatever its q-value, and per protease, so with several proteases one sequence can be unique to a group for each protease; quantification keys a peptide on its sequence alone, so it treats such a sequence as shared. Label-free and isobaric protein quantification use the same meaning when "Use shared peptides for protein quantification" is off. Protein parsimony itself still chooses proteins from database-level uniqueness. From MetaMorpheus 1.1.13 on; earlier versions listed only peptides that one database protein alone can produce, so a group of more than one protein always had none.

**Write Excel Compatible TSVs** -- Microsoft Excel only allows 32000 characters in a single cell. If the cell contains more than 32000 characters, the cell wraps to the next line, which can result in "garbled"-looking output. You can make MetaMorpheus write Excel-compatible output by going to Settings -> Close MetaMorpheus and open global settings file -> change "WriteExcelCompatibleTSVs" from "false" to "true". Note that by enabling this setting, if the line is too long for Excel, "Too long for Excel" will be written instead of the expected output.