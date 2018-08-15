## Peptide Quantification
* MetaMorpheus uses [FlashLFQ](https://github.com/smith-chem-wisc/FlashLFQ) to extract MS1 intensity and quantify peptides identified by MS2 identifications below a 0.01 Q-value. [Instructions for performing peptide and protein quantification can be found by following this link](https://github.com/smith-chem-wisc/MetaMorpheus/files/2291465/LFQ.with.FlashLFQ.in.MetaMorpheus.pdf).

* Quantification occurs after identification. All MS1 peaks around the identifying MS2 spectrum within the retention time window are checked for an expected isotopic distribution. FlashLFQ's peakfinding algorithm is used to find MS1 peaks that meet the expected isotopic distribution.
* Peptides are quantified by apex intensity, meaning that the most intense isotopic envelope that meets the quantification criteria will be reported as the intensity (rather than integrated peak intensity).

## Protein Quantification
* Protein label-free quantification is also handled by FlashLFQ. See [the FlashLFQ page](https://github.com/smith-chem-wisc/FlashLFQ) for a description of how protein quantification is handled.