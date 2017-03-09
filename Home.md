Welcome to the MetaMorpheus wiki!



## Minor differences

### Custom Modifications
In addition to the small set of UniProt modifications, MetaMorpheus allows using an expanded set of arbitrary user-defined modifications throughout.

### Chain and Signal peptides
Some proteins are present in biological samples as subsequences of the complete sequence specified in the database. Since they are common, and Uniprot lists these protein fragments, we expanded the search functionality to look for those as well.

### Histogram Peak Analysis
The modification discovery component is enhanced by the automated peak analysis heuristic. Every database search result is analyzed, and for every freqeuntly occuring mass shift (determined by a peak-finding algorithm), an analysis is conducted. The results of the analysis are written in a separate file, and they include the total number of unique peptides associated with the mass shift, the fraction of decoys, mass match with any known entry in the unimod or uniport database, mass match to an amino acid addition/removal combination, mass match to a combination of higher frequency peaks, fraction of localizable targets, localization residues and/or termini, and presence of any modifications in the matched peptides. All of this data can then be used to determine the nature of the peak, and the characteristics of the corresponding modificaiton. 

### Protein Parsimony
Checking the "Aggregate Proteins" button in the MetaMorpheus "Add Search Task" window constructs the most concise possible list of proteins that could account for all observed peptides ("maximum parsimony"). Peptides are assigned to proteins by the following rules:
* All peptides that could be assigned to a decoy protein are removed from any target protein associations (i.e., they are only assigned to decoy protein(s)).
* A peptide that can only be assigned to one protein is a "unique" peptide; this protein is added and all peptides that could be assigned to that protein are assigned to that protein.
* The remaining unaccounted-for peptides are assigned by the "greedy algorithm", which iteratively chooses a protein by how many peptides it can account for. For instance, if a protein can account for 4 unaccounted-for peptides, this is superior to a protein that would only account for 2 peptides.  If two proteins have the same number of unaccounted-for peptides in the given iteration, the protein with the most total peptides is added. The loop continues until all peptides are accounted for.
* Any protein that is indistinguishable (i.e., has the same set of peptides) from a protein in the resulting parsimonious list is added to that protein's group.
* Protein groups are scored by summing the scores of all peptides below 1% FDR belonging to that group (ignoring duplicate base sequences and PTMs). Peptides below 1% FDR are not displayed in the protein groups list.

### G-PTM-D

Indistinguishable peptides, i.e. peptides that have ambuguous protein assignments, are not assigned localizeable modifications by the G-PTM-D procedure. 