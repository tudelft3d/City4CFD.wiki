In case you would like to use City4CFD but are unfamiliar with the input data, we list below some options that can serve as a starting point.

## Polygons

Building footprints are available for many locations, usually created by national mapping/cadastral agencies or voluntary geoinformation. Here you can find information on freely available data:
- Urban Analytics Lab at NUS keeps track of [open government data on buildings](https://ual.sg/project/ogbd/).
- [OpenStreetMap](https://www.openstreetmap.org/#map=7/52.154/5.295) - Voluntary geoinformation, contains many buildings and other polygons/surfaces. You can follow [this tutorial](https://tudelft3d.github.io/3dfier/building_footprints_from_openstreetmap.html) to extract footprints from OSM.
- [Microsoft's building footprint database](https://github.com/microsoft/GlobalMLBuildingFootprints) - Microsoft released (and maintains) a large database of building footprints all around the world. The link above also contains references to other releases by Microsoft.

Please note that there are also data that are not freely available. Data quantity and quality vary from one part of the world to another and we suggest you also do the research yourself.

## Point clouds

Point clouds are less common than polygons. Some countries have released national datasets: [Wiki page national datasets](https://en.wikipedia.org/wiki/National_lidar_dataset). For the Netherlands, a great resource for point clouds is [GeoTiles](https://geotiles.citg.tudelft.nl).

If you have footprints with height/number of floors attribute and you just want to reconstruct the terrain, you can obtain a digital elevation model (DEM) and convert it to a point cloud with QGIS. Freely available DEM datasets include:
 - [Copernicus DEM](https://spacedata.copernicus.eu/web/cscda/dataset-details?articleId=394198) - 10m/30m/90m resolution, depending on the region; most of the Earth covered
 - [Shuttle Radar Topography Mission (SRTM)](https://gisgeography.com/srtm-shuttle-radar-topography-mission/) - 30m/90m resolution, depeding on the region; most of the Earth covered
 - [EU-DEM](https://www.eea.europa.eu/data-and-maps/data/copernicus-land-monitoring-service-eu-dem) - a DTM of EEA members and cooperating countries 
