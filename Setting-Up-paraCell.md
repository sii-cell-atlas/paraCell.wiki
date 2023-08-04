# paraCell_setup

paraCell adds a variety of new options to VIP. The activation of these options is controlled by the "paraCell_setup" dictionary, stored in the .uns slot of the annData object. 

The basic structure of the paraCell_setup dictionary is as follows -

**paraCell_setup** = {

"Database": "",

"Initial Embedding":"",

"Initial Coloring":"",

"includeGeneSearch":"",

"include_goSearch":"",

"isHP": "",

"includePseudo": "",

"pseudoEmbed": "",

"includeTradeSeq": "",

"tsAnnot": "",

"includeDescription":"",

"Description":"",

"Original_Paper":"",

"Author(s)":""

}

All of the values in the setup dictionary are Strings (text). 

## Basic Set-Up

**Database** = The External Database linked to the atlas.  
 Allowed values = NCBI, plasmoDB, tritrypDB, hostDB, fungiDB, toxoDB, trichDB, cryptoDB, piroplasmaDB, giardiaDB, microDB, vectorDB

**Initial Embedding** = The embedding automatically selected upon page-load.  
Example Values = "umap", "tsne", "phate"

**"Initial Coloring"** = The caegorical annotation automatically selected upon page-load.  
Example values = "Cell_Type", "seurat_clusters", etc...

**includeGeneSearch** = Toggle, determines whether or not to activate the Name/Function search bar in the Advanced Gene Search tab.  
Allowed Values = "true", "false".

**include_goSearch** = Toggle, determines whether or not to activate the Gene Ontology Term search bar in the Advanced Gene Search tab.  
Allowed Values = "true", "false".

**is_HP** = Toggle, determines whether or not to activate the Host-Parasite Interactions tab.  
Allowed Values = "true", "false".

**includePseudo** = Toggle, determines whether or not to activate the Pseudotime sub-section of the Trajectory Inference tab.  
Allowed Values = "true", "false".

**pseudoEmbed** = The reduced dimensional embedding used to calculate the Slingshot trajectories.  
Example Values = "umap", "phate", etc...

**includeTradeSeq** = Toggle, determines whether or not to activate the TradeSeq tab.  
Allowed Values = "true", "false".

**tsAnnot**: The categorical annotation (if any) passed to associationTest().  
Example Values = "Cell_Type", "seurat_clusters", etc...

## Adding a Description

This dictionary can also be used to add informative Descriptions to a paraCell atlas.

**includeDescription** = Toggle, determines whether or not to activate the pipeline used to add Descriptions.  
Allowed Values = "true", "false".

**Description** = The text of the desired description.  
Example Value = "3000 Peripheral Blood Mononuclear Cells" (10x)

**Original Paper** = A fully formatted html hyperlink pointing to the Paper the data was taken from.  
Example Value = ```<a href="https://nature.com/link-to-paper">Title of Paper</a>```

**Author(s)** = The authors of the paper, if any.  

## Example paraCell Description.

![Example_Description](https://github.com/EdwardAgboraw/paraCell_Wiki_Figures/blob/main/Wiki%20Figures/Example_Description.png?raw=true)

