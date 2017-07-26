In general scoring is done as in Morpheus: Number of fragments matching + fraction of intensity matching.

## Neutral Loss Scoring
Scoring peptides with modifications that have one or more possible neutral losses is done as follows: All fragment masses for all possible combinations of neutral losses on modifications are computed, and those fragments are then matched to the spectrum. As an example, mass-spec analyis of peptides glycosylated with HexNAc yield fragments with a loss of 203.0793. MS2 fragments are scored with and without the 203Da mass shift depending on localization.  

## Reporter Ions
Reporter ions are not currently used in scoring.