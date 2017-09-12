<p align="center">
<img src="https://user-images.githubusercontent.com/16841846/30336892-3a1e4e04-97ac-11e7-8c7c-8b0700a4ae24.png" width="600">
</p>

1. Fixed -- Fixed modifications are applied to EVERY amino acid in the database specified in the list. The default fixed modification is carbamidomethylation of cysteine, which is common for digested protein samples that have been reduced and alkylated with iodoacetamide. This fixed modification can be deselected. Other fixed modifications can be selected where appropriate. Labels, such as TandemMassTag, would be appropriate fixed modifications.
2. Variable -- Variable modifications are also applied to EVERY amino acid in the database both as on and as off. Variable modifications should be used with caution because they massively increase the sizes of the target and decoy databases, which effect false-positive and false-negative rates. Variable oxidation of methionine is the default option. This is common for bottom-up proteomics because of its prevalance.
3. Database Localized -- Database localized modifications are specified by exact type and location in the protein database. UniProt XML formated databases contain the type and position of annotated PTMs. Other modifications that are included here are those discovered using G-PTM-D and encoded into the G-PTM-D database.
4. Localize All Modifications -- When the "Localize All Modifications" box is checked, all of these modifications are included as position-specific variable modifications. 
