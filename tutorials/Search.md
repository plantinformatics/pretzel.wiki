# Contents

- [Feature Search](#feature-search)
  - [Feature Search Marker Name Input](#feature-search-marker-name-input)
  - [Feature Search Gene Name Input](#feature-search-gene-name-input)
  - [Feature Search from Selected Features](#feature-search-from-selected-features)
  - [Feature Search Results](#feature-search-results)

---

# Feature Search

Feature Search enables searching for Features, which may be Markers in genetic maps, or genes in an annotation of a reference assembly, or QTLs.
This section covers search by feature name.

The names to search for may be copy/pasted from an external data source such as a spreadsheet or a paper, or copied from features selected in a dataset within Pretzel.
These 2 cases will be described here.
Each case will be described for Markers and Genes separately for clarity;  the operation is essentially the same.

---

## Feature Search Marker Name Input

Click on Search in the left panel, which shows the 'Feature Search' component :

[[/images/feature_search_initial.png]]

Input the names of the markers you wish to search for in the 'Features Input' field :

[[/images/feature_search_1marker.png]]

Clicking on 'Search' will display a list of the chromosomes (Blocks) of Datasets which contain a Feature with a name in the search input text.

The number of matching features of each matched Block is shown.
The Blocks are sorted with those with the most matches at the top (i.e. in descending order by this count)

For further detail, see [Feature Search Results](#feature-search-results).

The search result will also highlight the matching Features in the graph with a triangle 
[[/images/feature_search_result_highlight_triangle.png]]

By clicking on the [[/images/explorer_green_plus.png]] button, the chosen blocks will be added to the graph view, and their matching features will be highlighted with triangles.

[[/images/feature_search_result_highlight_added1.png]]

After clicking on the [[/images/explorer_green_plus.png]] button, it will not be shown for that Block.

[[/images/feature_search_result_added_gms.png]]

Zooming in on both axes near the matched features will clarify the relationship between the genetic maps in the vicinity of those markers.

[[/images/feature_search_result_zoomed.png]]

As you zoom in, additional alignment paths are requested from the server to maintain a consistent level of detail in the display.  (The level of detail is adjustable, controlled by View : Paths : Sample.)

To see the relationship to the reference assembly for those markers, locate in the feature search result the dataset which aligns the markers to the reference assembly:

[[/images/feature_search_result_added_reference2.png]]

and add it :

[[/images/feature_search_result_added_reference.png]]

To get the position information on the reference assembly, brush the axis showing the reference assembly (in this case IWGSC).
This displays the reference position of the brushed markers in the features table.
Use the browser find text command (e.g. Ctrl-F, or Cmd-F on Mac) and paste in the name of one of the markers; this will find the text in the features results and in the features table; step down to the 2nd match which is in the features table :

[[/images/feature_table_find_marker.png]]

It is also possible to locate the marker in the features table by clicking on the Feature column header which will sort the table on the Feature name values and scrolling to see the marker.

For the 2nd marker, use the same process : Ctrl-F to do a text search of the Features Table :

[[/images/feature_table_find_marker2.png]]

You can copy/paste the location values from the Features Table by selecting the row or the Position / End columns, and Ctrl-C (or Cmd-C on Mac).

To identify the feature search result highlight triangles, click on them, and the feature name will be shown as a label :

[[/images/feature_search_result_labelled2.png]]

Similarly, to identify the position of the matched markers on the genetic map, brush on the genetic map to select the markers; this will display the markers and their positions in the Feature Table.

[[/images/feature_table_find_marker_gm.png]]

Similarly for the 2nd marker name :

[[/images/feature_table_find_marker_gm2.png]]

To identify a gene associated with a marker, use the reference axis (IWGSC 7A in this example).
Add the HC_gene dataset for 7A :

Use the dataset explorer search filter to narrow the display to the IWGSC datasets, and click the Genome tab to see them grouped under the reference :

[[/images/explorer_references.png]]

Within the reference, scroll down to the Chromosome of interest (7A in this case), and click on 
[[/images/explorer_expand_dataset_plus.png]]
to expand it, listing all datasets on that Chromosome for that reference :

[[/images/explorer_references_scope.png]]

Click on the [[/images/explorer_green_plus.png]] button for the HC genes dataset :

[[/images/explorer_references_scope_dataset_added.png]]

This adds this dataset to the IWGSC 7A axis.

Split the axis to display the gene track;
zoom in and brush around the marker;
click on the rectangle in the gene track near the marker - this will show a feature highlight triangle :

[[/images/feature_search_adjacent_gene_highlighted.png]]

Click on the feature highlight triangle - this will show the Feature name as a label on the left of the triangle :

[[/images/feature_search_adjacent_gene_labelled.png]]

If the Feature label is obscured by the axis tick labels, they can be switch off by clicking on 'Show Axis Text' in the View panel, toggling it off :

[[/images/view_show_axis_text_off.png]]

By narrowing the axis brush to the region of interest, just the related markers will be shown in the (Selected) Feature Table :

[[/images/feature_search_adjacent_gene_narrowed_brush.png]]


---

## Feature Search Gene Name Input

Click on Search in the left panel, which shows the 'Feature Search' component :

[[/images/feature_search_initial.png]]

Input the names of the genes you wish to search for in the 'Features Input' field :

[[/images/feature_search_1gene.png]]

Clicking on 'Search' will display a list of the chromosomes (Blocks) of Datasets which contain a Feature with a name in the search input text.

For further detail, see [Feature Search Results](#feature-search-results).

By clicking on the [[/images/explorer_green_plus.png]] button, the chosen blocks will be added to the graph view, and their matching features will be highlighted with triangles.

[[/images/feature_search_gene_added.png]]

The matched gene will be displayed in the 

[[/images/feature_search_gene_feature_table.png]]

Click on the axis title to display the Axis Title Menu.

[[/images/axis_compound_title_menu.png]]

Click on the 
[[/images/axis_open_button.png]]
to open the Split Axis, showing the genes track, which shows binned feature counts at this level of zoom.

[[/images/feature_search_gene_axis_split.png]]

Zoom in to the matched gene and brush the axis in its vicinity, covering some of the neighbouring genes; the genes within the interval of the axis brush are selected :

[[/images/feature_search_gene_axis_split_zoom_brush.png]]

Note that the red circle for each selected feature is shown at the start position of the feature.

The selected features are displayed in the feature table :

[[/images/feature_search_gene_axis_split_zoom_brush_feature_table.png]]

This gives the position of the gene which was sought, and its relationship to neighbouring genes.


---

## Feature Search from Selected Features

Consider a genetic map which has been added to the graph view of Pretzel : brushing on the axis (as discussed in [Introduction : Split Axis](Introduction#split-axis) ), will highlight the loaded features in that region, and display their name and position in the Features Table in the right panel.
Brushing a region of the axis will also send a request to the server for features in the region in addition to those which are already loaded.

[[/images/gm_axis_brush.png]]

[[/images/feature_table_from_brush.png]]

As discussed in  [Introduction : Split Axis](Introduction#split-axis),
the width of the right panel can be adjusted by moving the mouse cursor over this resize symbol
[[/images/right_panel_resizer.png]]
, holding down Shift, clicking with the left mouse button and dragging left / right.


In the Features Table the feature names column can be selected, by clicking on the column heading, or by clicking on one Feature name cell in the table and dragging the cursor vertically to another cell before releasing the mouse button.

[[/images/feature_table_select_features.png]]

The names of the selected features are also appended to the Feature Search input field, in the left panel :

[[/images/feature_search_copied_from_selected.png]]

Clicking on 'Search' will display a list of the chromosomes (Blocks) of Datasets which contain a Feature with a name in the search input text.

---

## Feature Search Results

[[/images/feature_search_result.png]]

The number of matching features of each matched Block is shown.
The Blocks are sorted with those with the most matches at the top (i.e. in descending order by this count)
Hovering on the number will display the list of matching Feature names in that Block (this will be changed to a click action).

The search result will also highlight the matching Features in the graph with a triangle 
[[/images/feature_search_result_highlight_triangle.png]]

By clicking on the [[/images/explorer_green_plus.png]] button, the chosen blocks will be added to the graph view, and their matching features will be highlighted with triangles.

[[/images/feature_search_result_highlight_added.png]]

Clicking on a feature highlight triangle will show the feature name as a label to the left of the feature highlight triangle.

[[/images/feature_search_result_labelled.png]]

Clicking again will toggle this label off.

Shift-clicking a feature highlight triangle will show a spanning line joining it to other feature highlight triangles which have been selected in this way.

[[/images/feature_search_result_spanning_line.png]]

Shift-clicking again will toggle this spanning line off for that feature.

It is likely that some of the Feature search results will be too close together for them to be distinguished, so zooming in will enable them to be clicked individually :

[[/images/feature_search_result_zoom.png]]

[[/images/feature_search_result_zoom_labelled.png]]

A feature highlight triangle can be switched off by clicking on the feature within the Split Axis track :

[[/images/feature_search_result_zoom_unlabelled.png]]

---

# Sequence Search
## Viewing Results

---