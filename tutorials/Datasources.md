# Contents
 - [Multiple Pretzel Data Sources](#multiple-pretzel-data-sources)
  - [Data Sources](#data-sources)
  - [Example: Connecting to 10 Wheat Genomes from plantinformatics.io](#example-connecting-to-10-wheat-genomes-from-plantinformaticsio)
  - [Using Multiple Data Sources in Pretzel](#using-multiple-data-sources-in-pretzel)


# Multiple Pretzel Data Sources

## Data Sources

Data can be accessed from multiple Pretzel servers.

This means that you can log in to a Pretzel server, and within that browser tab connect to 1 or more additional Pretzel servers to access data from them which will be displayed in the same browser tab.

We refer to the first Pretzel server which you log into in a browser tab as the Primary server, and any subsequent Pretzel servers which you add a connection to within that browser tab as Secondary servers.

The Datasources tab in the Dataset Explorer lists connected data sources and provides a button to add/connect additional data sources.

Use the 'New Datasource' [[/images/explorer_green_plus.png]] button to add a Pretzel data server.

[[/images/explorer_new_datasource_button.png]]

This will display the 'New Datasource' dialog.

[[/images/new_datasource_dialog.png]]

Enter the URL for the secondary Pretzel server into the field 'Host : Port'.
This is the same address as you would use to login directly to the other Pretzel server.


## Example: Connecting to 10 Wheat Genomes from plantinformatics.io

[[/images/address_bar_url.png]]

If you have previously logged into another server and now wish to connect to it as a secondary,
your browser address bar will retain a history of the URL,
and this provides a simple way to enter the URL into the dialog : simply copy it from the address bar of your browser, where the history mechanism will auto-complete the URL.

[[/images/new_datasource_addressbar_url.png]]

Copy this URL into the 'Host : Port' field of the dialog :

[[/images/new_datasource_host_input.png]]

The URL should not have a trailing /, so edit the field to remove that character :

[[/images/new_datasource_host_edit.png]]

If you enter the URL without https://, that will be added automatically.

The password is the same as the password you would use if logging in to the server directly.

After the Datasource is added, its name will be shown, with a coloured border, beside the name of your primary Pretzel server.

Each server has a distinct border colour, which is used to identify datasets from that server :  when you have connected to a secondary server, a circle coloured with the identifying colour of the server is shown beside each dataset name in the graph.

[[/images/datasource_added.png]]

The Datasources list also shows the user name with which you logged into each datasource, and the access key which is required if you use command-line upload.

In the Dataset explorer you can select one of the connected servers, and this will be highlighted with a blue background, and the explorer will list the datasets of the selected server.

[[/images/datasource_explorer_datasets.png]]

This server selection also determines the server which is used for Feature Search and DNA Sequence Blast Search.  The URL of the server which is currently selected and will be used be used for the search request is shown beside the label 'Search Server' :

[[/images/search_datasource.png]]

## Using Multiple Data Sources in Pretzel

Having selected one of the connected Pretzel servers, you can add datasets from that server to the graph :

[[/images/datasource_explorer_add.png]]

To see that dataset aligned against a dataset from another server, you can then select the other server and add a dataset from it :

[[/images/datasource_primary.png]]

This example shows how selecting the 'Genome' tab followed by entering a search term (here 'IWGSC') in the search filter makes it easy to locate the dataset, which can then be added to the graph display :

[[/images/datasource_explorer_primary_add.png]]

In the graph display, the alignment between the 2 datasets from different servers is shown.
The coloured circles beside each dataset name identifies the server from which the dataset was loaded.

[[/images/datasource_graph_align_secondary.png]]

In this example the datasets are shown on separate axes; if you add a dataset from a secondary which has the same reference as a dataset already displayed from the primary, then the secondary dataset will be added to the existing (primary) axis.

The normal operations are available, e.g. zoom :

[[/images/datasource_graph_align_secondary_zoom.png]]

and open :

[[/images/datasource_graph_align_secondary_zoom_open.png]]

The endpoints shown in the Paths table are from different servers in this example,  as indicated by the Block (Dataset:Chromosome) name.

[[/images/datasource_graph_align_secondary_paths_table.png]]

Copying the feature names from the paths table to the Feature Search input is one way to show labels and triangles against the features (in this case genes) of interest.
Selecting the server which the search request is sent to will affect the result, because they have different databases.  This example shows the result of searching for those named features on the primary server :

[[/images/datasource_search_primary.png]]

To search on the other server, look at the explorer tab in the left panel, it is showing that the primary server is currently selected :

[[/images/datasource_select_primary.png]]

Click on the other server to select it : 

[[/images/datasource_select_secondary.png]]

Returning to the Search tab, you can see that the 'Search Server' is now the secondary; click 'Search' again, and now the search result lists datasets which are on the secondary server :

[[/images/datasource_search_secondary.png]]

The search result is used to label the displayed graph alignment :

[[/images/datasource_search_secondary_features_table.png]]