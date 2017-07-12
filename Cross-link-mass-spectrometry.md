MetaMorpheus now have the new function to enable search chemical cross-linked peptides. 
It works for both cleavable and non-cleavable cross-linkers such as DSS, DSSO, BS3, DSP, DTSSP etc. And user could also define their specific cross-linkers.
## Workflow 
There are two search algorithms. 
* The first one use modern search to find TOP n possible matches (n is user defined, suggest larger 200), then find the possible cross-linked peptide alpha and beta from n peptides. This algorithm is used by Kojak and ECL. 
* The second one use modern search to find alpha peptides first from TOP m possible matches (m is user defined, suggest less than 50), then find the possible beta peptides from all possible peptides with a beta peptide precursor ms by classic search. 
## Score of cross-linked peptides
## Validation function
###  Quantification of cross-linked peptides
* Quantification with isotope-labeled cross-linkers.
* Quantification with isotope-labeled peptides.
The two different quantification methods are not enabled yet. 
