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
[[/images/explorer_expand_dataset_plus.png]]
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

 
#### Alignment Paths

(In SVG the lines between axes are implemented as <path> elements, and hence we tend to refer to the alignments as paths)

The alignment paths between axes are based on either matching of feature names, which may be :
- direct (green) : exactly the same name
- alias (brown) : the feature names are different, but there is an alias which indicates that the names are equivalent.
This may be a literal equivalence (2 names for the same thing), or a functional equivalence (2 features which are closely related).

#### Split Axis 

The axis may be opened by clicking this button in the axis title menu :
[[/images/axis_title_menu_open.png]]

The split axis displays a track for each dataset displayed on the axis.
The track content changes as you zoom in, to display increasing level of resolution / detail.
Initially, when zoomed out, it displays feature counts, then after zooming in past a threshold
(View :  Binned Feature Counts : Threshold), it shows individual features.
The detail increases as you zoom in, i.e. more features are requested from the server to maintain a useful density of information.  This is controlled by Paths : Sample : default 400, which also controls how many paths are requested and displayed.

[[/images/axis_open_fc.png]]

To select a section of the axis, move the mouse cursor over the axis, click and hold the left mouse button, drag it vertically to identify a region, then release the mouse button.  We use the term brushing to describe this (the graphic element which is sensitive to this action is called the brush).

[[/images/axis_brush.png]]

This will select the features in this region.
They are highlighted on the axis with red circles.
As necessary to make up the expected number of features it will send a request to the server for more features in this region for those datasets.

The number of features and paths selected will be shown in the right panel :

[[/images/right_panel_tab_counts.png]]


Click on the Features tab to see the table of selected features :

[[/images/right_panel_features.png]]

Click on the Paths tab to see the table of selected paths :

[[/images/right_panel_paths.png]]

The width of the right panel can be adjusted by moving the mouse cursor over this resize symbol
[[/images/right_panel_resizer.png]]
, holding down Shift, clicking with the left mouse button and dragging left / right.

Scroll the table slightly side-to-side to update its width to fill out the increased width of the right panel.

Click on the Zoom button to zoom in to the brushed region.

[[/images/axis_zoom_button.png]]

[[/images/axis_zoom.png]]



To re-arrange axes : move the mouse cursor over the axis, hold Ctrl, click and hold the left mouse button, drag it to the next position, or to the target zone which is highlighted on the other axes, for stacking.

[[/images/axis_stack.png]]

<hr>
[[./images_test/right_panel_resizer.png]]
<img src="./images_test//right_panel_resizer.png">
