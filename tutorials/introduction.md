### Pretzel Introduction / Workshop - Notes


- open https://plantinformatics.io/

Note on the login page : Forgotten your password? [Reset Password](https://plantinformatics.io/reset-request) 
This sends an email to the email address you enter, with a password reset URL.
Clicking on the URL enables you to enter a new password for that email address.

- login

Initial display is the 'Map Viewer' https://plantinformatics.io/mapview

- Main areas :
  -  left panel : select datasets
  -  middle panel : graph display
  -  right panel : information about features

- Dataset structure :

Pretzel's key concept is to connect datasets across different platforms / scales / species / institutions.

The Pretzel data structure distills the common elements across these diverse sources, reducing them to 3 :
  - Dataset / Block / Feature

Data is organised in datasets, which contain blocks (usually chromosomes but can be eg: linkage groups) and then features within blocks

- left panel
  - Datasources : connect to additional Pretzel data servers to view multi-source data combined in a single graph
  - Datasets  : select datasets with the Dataset Explorer

#### Dataset Explorer

Search Filter : narrows the list of datasets displayed.  (Currently case sensitive, next release will have a toggle).


  tabs : Genetic Map / Genome / All Datasets

#####   Genetic Map
list of genetic maps, with a 
<img src="images/explorer_expand_dataset_plus.png">
[+] beside each; click on the [+] to see the list of chromosomes or linkage groups in the genetic map.

<img src="images/explorer_gm.png">

Beside each chromosome name a green [+] is shown, click on this to add that chromosome of the genetic map to the graph view.

<img src="images/explorer_gm_open.png">


#####   Genome
datasets are grouped by reference assembly, and then by chromosome; click on the [+] to expand these;
the 3rd level lists the datasets which provide data within that scope (reference : chromosome : )
These have a green [+] beside them : click on it to add that chromosome of the dataset to the graph view

#####   All Datasets
This tab lists all datasets, with a simple 2-level dataset / chromosome structure.
It has an ellipsis menu with some ownership controls :

<img src="images/explorer_all_menu.png">

#####   Auto-expand

If the search filter narrows the list of datasets to a small enough list, then the datasets will automatically be expanded, showing all chromosomes.  It is also possible to expand the chromosome list for all datasets using :

<img src="images/explorer_expand_all_arrow.png">

#####  Selected Dataset
The details of the currently-selected dataset are shown in the right panel :

<img src="images/right_dataset_metadata.png">

Clicking on a dataset in the Dataset Explorer will select it, as will clicking on the axis title or brshing the axis.

####  Graph Display
#####  Axis title
The axis title shows the names of datasets displayed on the axis, and counts of features loaded / total for each dataset:chromosome (block).
For example, a genetic map :

<img src="images/axis_title_gm.png">

For the axis of a reference assembly, the axis title shows the reference and lists the datasets displayed on the axis :

<img src="images/axis_title_refn.png">

The menu will display either the full name of the dataset, or a shortName if one is defined in the dataset metadata, which can be set in the Metadata worksheet when uploading.


#####  Axis title

Clicking on the axis title displays the axis title menu, which has controls to close, flip and open the axis.

<img src="images/axis_title_menu_gm.png">

For the axis of a reference assembly, the axis title has for each dataset a control to remove that dataset:chromosome from the axis view.

<img src="images/axis_title_menu_refn.png">

