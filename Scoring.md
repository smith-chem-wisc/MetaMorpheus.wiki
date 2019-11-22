The MetaMorpheus score can be calculated as follows: Number of fragments matching + fraction of intensity matching.

## Neutral Loss Scoring
All fragment masses for all possible combinations of neutral losses on modifications are computed, and those fragments are then matched to the spectrum. As an example, mass-spec analyis of peptides glycosylated with HexNAc yield fragments with a loss of 203.0793. MS2 fragments are scored with and without the 203Da mass shift depending on localization.  

## Diagnostic Ions
Fragments masses which correspond to diagnostic ions of are computed and subsequently matched to the spectrum. These matched ions contribute to the score of the modified peptide.