# Contents

- [Feature Search](#feature-search)
  - [Feature Search Results](#feature-search-results)

# Feature Search

Feature Search enables searching for Features, which may be Markers in genetic maps, or genes in an annotation of a reference assembly, or QTLs.
This section covers search by feature name.
The names to search for may be copy/pasted from an external data source such as a spreadsheet or a paper, or, as is described in this example, copied from features selected in a dataset within Pretzel.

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

## Feature Search Results

[[/images/feature_search_result.png]]

The number of matching features of each matched Block, is shown.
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

[[/images/feature_search_result_zoom.png]]

It is likely that some of the Feature search results will be too close together for them to be distinguished, so zooming in will enable them to be clicked individually :

[[/images/feature_search_result_zoom_labelled.png]]

A feature highlight triangle can be switched off by clicking on the feature within the Split Axis track :

[[/images/feature_search_result_zoom_unlabelled.png]]

---

# Sequence Search
## Viewing Results

---