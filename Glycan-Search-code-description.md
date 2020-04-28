A new Glycan-Search task is created to handle the complexity of glycoproteomics.

There are four parts of the Glycan-Search task: GlycoSearch GUI, GlycoSearch Task, GlycoSearch Engine, GlycoSearch Unit test.
GlycoSearch GUI and GlycoSearch Task are highly similar to Crosslink ones. GlycoSearch Task has a few functions specified.

GlycoSearch Engine is the core. in EngineLayer -> GLycoSearch.
There are 5 classes handle glycan database: Node, Glycan, ModBox, GlycanBox, GlycanDatabase. GlycanDatabase read the glycans and ModBox GlycanBox will combine O-glycans into groups. Glycan and Node are basic classes for handling glycan masses, compostions and structures.
LocalizaitonGraph is used for graph localization. Glycans grouped by ModBox and GlycanBox will be used for localization. The main logic is in function ''LocalizeOGlycan".
GlycoSearchEngine is the core to work with the searching. The function "FindOGlycopeptideHashLocal" contains the logic.
GlycoSpectralMatch is glyco-psms. GlycoPeptides contains some functions for glycopeptide fragmentations, oxonium ion detection etc.
GlycoSearch Test could be used to help running through the code.

Basicly, it will be easy to start from GlycoSearchEngine.cs. There, it will load the glycan database, run ion-index open search, oxonium ion filter, graph localization, and create gsms (glyco-psms). Then it is easy to track other functions.