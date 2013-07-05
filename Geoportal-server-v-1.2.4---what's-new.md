---Work in progress---<br/>
Geoportal Server 1.2.4 adds the following major features and improvements (see [[Version 1.2.4|Release Notes]] for full details):

* '''JSON response enhancements:''' including optimization of json response structure and added support for geojson
* '''Support for DCAT'''  and with the capability to customize DCAT output through a configuration file, see [[Customize DCAT output]]
* '''ATOM feeds harvesting:''' Support harvesting of ATOM feeds (1.0)
* '''AGP-TO-AGP harvesting:''' Support harvesting from one Portal for ArcGIS instance to another Portal for ArcGIS instance through the Geoportal Server, see [[AGP-TO-AGP Harvesting with the Geoportal]]
* '''Apache SOLR customization support:''' 
* '''Portal for ArcGIS Integration''': Add geoportal metadata editing capability for Portal for ArcGIS, AGP-TO-AGP harvesting, Conduct federated search within ArcGIS Portal instances, etc.
* '''Map Viewer enhancements:''' Upgrade default map viewer configuration with ArcGIS Viewer for Flex 3.3 and Geoportal FindData Widget
* '''Searching by complex dataset dates:''' Support for searching by complex dataset dates in the metadata
* '''Support search filter in geoportal searches:''' It enables user to pass a search term as a search filter in the URL, e.g. http://host:port/geoportal/catalog/search/search.page?filter=searchdata, the filter will persistent through out the geoportal session, and user can narrow the search further by entering additional search text and specify more search criteria
* '''Improved robustness of harvest engine''' to improve harvesting efficiency and better handle network and database connection issues during harvesting
----
Back to [[Main Page]]