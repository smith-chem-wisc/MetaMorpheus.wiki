# MetaMorpheusXL
## Identification of MS-Cleavable and Non-Cleavable Chemically Crosslinked Peptides with MetaMorpheus
## Manual and Test data could be found here: [https://uwmadison.box.com/v/MetaMorpheusXL](https://uwmadison.box.com/v/MetaMorpheusXL)
### Quick Start
1.	Download the certain version of MetaMorpheus from https://github.com/smith-chem-wisc/MetaMorpheus/releases, ‘MetaMorpheusGuiDotNetFrameworkAppveyor.zip’ (or ‘MetaMorpheusInstaller.msi’) was suggested for Windows users. 
2.	Extract the .zip file to any folder. There is no need to install it in Windows system. (Or click the .msi file to install it.) Find the icon ‘MetaMorpheusGUI.exe’ and double click will open it. 
3.	Click the ‘New XL Task’ will lead to set the parameter for cross-link search. Detailed parameter description as follows. Then ‘Add the XLSearch Task’ to the Tasks panel of the main window.

Crosslink Search panel:
* Crosslink Precursor mass tolerance: Set Cross-link peptides total precursor mass tolerance.
* Cross linker Type: choose the cross-linker the data used. If choose ‘UserDefined’, you need to specify the cross-linker information by yourself. We have provided a [user guide to help you create your own crosslinker](https://github.com/smith-chem-wisc/MetaMorpheus/files/2291438/MetaMorpheusXL.User.Guide_UserDefinedCrosslinker.pdf).
* Search Top matches: will help to define the number of top matched peptides for the open search. 

Search Parameters panel:
* Ions to search: could be specified to the data type. (HCD, ETD or EthCD)

Modification panel:
* Database Localized’ ‘Localize All Modifications’ is specially to include possible modifications with known positions.

4.	Drag your Database and Data files to MetaMorpheus and ‘Run All tasks’. The results will be in the same folder as the data files. 
5.	If you have any problem, you can look through the wiki of the Github project or leave a message to the developers.
