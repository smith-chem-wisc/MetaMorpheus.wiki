# MetaMorpheusXL
## Identification of MS-Cleavable and Non-Cleavable Chemically Crosslinked Peptides with MetaMorpheus
## Manual and Test data could be found here: [https://uwmadison.box.com/v/MetaMorpheusXL](https://uwmadison.box.com/v/MetaMorpheusXL)
### Quick Start
1.	Download the certain version of MetaMorpheus from https://github.com/smith-chem-wisc/MetaMorpheus/releases, install by double click ‘MetaMorpheusInstaller.msi’. (You can also download 'MetaMorpheusGuiDotNetFrameworkAppveyor.zip' and extract the .zip file to any folder. Then find the icon ‘MetaMorpheusGUI.exe’ and a double click will open it. )
2.	Click the ‘New XL Task’ will lead to set the parameter for cross-link search. Detailed parameter description as follows. Then ‘Add the XLSearch Task’ to the Tasks panel of the main window.

Top panel:
* Dissociation Type: What fragmentation method is used for MS2 scan.
* Child Scan Dissociation: If use combined fragmentation methods, choose this for the other fragmentation method. (For example, if use HCD trigger ETD, set Dissociation Type: HCD, Child Scan Dissociation: ETD). We realize that in rare cases data sets could not be correctly read in, please contact developer for help. 
* Search Top matches: The ion-indexed open search will give a list of candidate peptides per MS2 scan. the number here is to limit the number of candidates for crosslink search. 

Crosslink Search panel:
* Cross linker: choose the cross-linker the data used. You can also add novel crosslinker in Main panel -> Data -> Create New Crosslinker.

Search Parameters Panel & Modifications Panel:
* Similar to the parameters in Search Task, please check the definition there. 

Output Parameters panel:
* Write .pep.XML will generate .pep.XML file for [ProXL](https://github.com/yeastrc/proxl-web-app), which is a cool web-based program for visualizing results. 

3.	Drag your Database and Data files to MetaMorpheus and ‘Run All tasks’. The results will be in the same folder as the data files. 
4.	If you have any suggestions or problems, you can leave a message to the developers, we appreciate any help from you to improve the software program.

You may or may not want to cite the paper:
Lu, Lei, Robert J. Millikin, Stefan K. Solntsev, Zach Rolfs, Mark Scalf, Michael R. Shortreed, and Lloyd M. Smith. "Identification of MS-Cleavable and Noncleavable Chemically Cross-Linked Peptides with MetaMorpheus." Journal of proteome research 17, no. 7 (2018): 2370-2376.

# Vignette
Bottom-up E. coli ribosome and yeast Pol2: https://uwmadison.app.box.com/v/MetaMorpheusXL