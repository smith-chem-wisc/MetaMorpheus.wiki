The DIA search task identifies peptides and proteins in data-independent acquisition (DIA) data. In DIA, each MS2 spectrum holds fragments of every peptide in a wide isolation window, so spectra are not matched one at a time. Instead, MetaMorpheus takes each peptide's expected fragments and retention time from a spectral library, and looks for those fragments rising and falling together.

You can give it a spectral library, or only a protein database. With only a database, it predicts the library for you.

*This page describes MetaMorpheus 1.1.18 and later. Version 1.1.17 has the same search, but only from the command line. In earlier versions, some of the settings and files below are missing.*

## What you need
- **Spectra files** from a DIA run, as Thermo .raw or .mzML. The task has been tested on Thermo instruments (Orbitrap and Astral). Data from other vendors are untested.
- **One or both of:**
  - **one spectral library** in mzLib's .msl format. It must hold decoys, because the false discovery rate (FDR) is estimated from them. Its retention times must be indexed (iRT), not minutes.
  - **a protein database** (.fasta or .xml). It is needed to predict a library, and to report proteins.

| You give | What is searched |
|---|---|
| a protein database only | a library predicted from it, with decoys |
| a library only | that library. No protein groups are reported |
| both | that library. The database is used to infer proteins and to label contaminants. An option also predicts the database proteins the library lacks, and searches them with it |

**Predicting a library** uses the Prosit models on [Koina](https://koina.wilhelmlab.org), a free academic server, so it needs an internet connection. A human proteome takes about an hour with the default settings, and more missed cleavages or variable modifications take longer. The library is saved in the output folder as `DiaPredictedLibrary.msl`. Give that file to your next search of the same samples, and nothing has to be predicted again.

## Creating a New DIA Search Task
- Load .raw or .mzML data files
- Load database(s), a spectral library (.msl), or both
- Select "+ADD DIA SEARCH"
- Set the parameters below. The defaults suit Orbitrap data from a tryptic digest
- Select "Add the DIA Library Search Task"
- Run all tasks!

| Setting | Default | When to change it |
|---|---|---|
| Fragment tolerance | 20 ppm | 10 ppm for Orbitrap Astral MS2 |
| MS1 tolerance | 5 ppm | Rarely: each file's own mass offset is measured and allowed for |
| Q-value threshold | 0.01 | |
| Collision energy (NCE) | 27 | Predicted libraries only. Set it to the energy your runs used |
| Precursor charges | 2, 3 | Predicted libraries only |
| Protease, missed cleavages, peptide lengths, modifications | trypsin, 2, 7 and up, carbamidomethyl C and oxidized M | Predicted libraries and protein inference. A predicted library holds peptides of 30 residues or fewer |

You do not need a Calibrate task first. Each file's retention times and masses are calibrated during the search.

## Known limits in 1.1.18
- File-specific settings are ignored, without a warning. Search files that need a different protease or tolerance in a separate task.
- For 17 of the 30 proteases, including those with a "not before proline" rule, a library can't be predicted with the default decoys. Set Decoys to "Reversed" in the task window. Expect somewhat more false matches than the q-values say.

## Output
| File | What it holds |
|---|---|
| `results.txt` | The counts, and which library was searched |
| `AllDiaPrecursors.tsv` | One row per precursor (peptide and charge) and file, with its q-values, retention time and quantities |
| `AllDiaPeptides.tsv` | One row per peptide, over all files |
| `AllDiaProteinGroups.tsv` | Protein groups, when a database is given |
| `AllDiaCoElutingModifiedForms.tsv` | Modified peptides that may really be the signal of their unmodified form |
| `DiaCalibrationSummary.tsv`, `DiaIrtCalibration.tsv` | How each file's calibration went |
| `QuantificationMethods.md` | How the quantities were made, and what a blank means |

A precursor is reported in a file when it passes the q-value threshold twice: in that file, and over all files searched together.

## Can I compare amounts between samples?
With care. Quantities are summed fragment areas. They are not corrected for interference from other peptides, and not normalized, so differences between samples tend to look smaller than they are. Read `QuantificationMethods.md` before using them. No protein quantities are reported yet.

## Using the command line
```
CMD.exe -t DiaLibrarySearchTask.toml -s run1.raw run2.raw -d human.fasta
CMD.exe -t DiaLibrarySearchTask.toml -s run1.raw run2.raw -d human.fasta library.msl
```
`CMD.exe -g` writes a default settings file for every task, this one included.

## Troubleshooting
- **"... is skipped ... Could not calibrate retention time."** Too few peptides were found to calibrate that file. Check that it is a DIA run, and that the library fits the sample: the species, the protease, and the modifications. The other files are still searched.
- **"... holds no decoys."** The library cannot be used for FDR. Give a library with decoys, or give only a protein database and let MetaMorpheus predict one.
- **The library could not be predicted through Koina.** Check the internet connection and try again later, or give a library.
