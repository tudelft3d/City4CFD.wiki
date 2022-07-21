The most important requirement for the polygon-point cloud reconstruction to work is to have the two datasets aligned, i.e. have them in the same [coordinate reference system](https://en.wikipedia.org/wiki/Spatial_reference_system) (CRS), typically defined with a certain EPSG code. This section of the documentation will lead you through the steps necessary to check and meet the alignment requirement.

## Checking CRS' in QGIS

Start by dragging the files into the QGIS viewer, both polygons and point cloud in LAS/LAZ format. To check the CRS of the layer, double click on it and look at the information.

<p align="center">
  <img width="600" alt="layercrs" src="https://github.com/tudelft3d/City4CFD/blob/main/docs/images/layercrs.png">
</p>

Pay attention to units. There is a good chance you will need them in meters. To check how your layers look in their own projection, make sure your project CRS and layer CRS are the same.

<p align="center">
  <img alt="projectcrs" src="https://github.com/tudelft3d/City4CFD/blob/main/docs/images/projectcrs.png">
</p>

To change the project CRS, you can click on it and type in the new CRS, or you can right click on the layer and choose **Layer CRS -> Set Project CRS from Layer**

**If your polygons and point cloud are visually not aligned in QGIS**, it means one (or even both) of them are not imported into the program correctly, i.e. in a wrong CRS. To fix this, you might have to do a bit of a guess work by changing the layer's source CRS.

<p align="center">
  <img width="600" alt="changesrc" src="https://github.com/tudelft3d/City4CFD/blob/main/docs/images/changesource.png">
</p>

Once you have the alignment right, you can use the reprojection tool to fix the data. Find it in **Vector -> Data Management Tools -> Reproject Layer...**

**Note**: It is good practice to double check the CRS when importing layers. The website/entity that provides the data often gives out the information.

<p align="right">(<a href="#top">back to top</a>)</p>

## Changing CRS'

By changing the project CRS, you can check how your layers look in different projections -- this is just visualization, layer CRS' are the ones that matters for reconstruction. In case you have to change the projection of a **polygon**, check the last figure in the [Polygon](https://github.com/tudelft3d/City4CFD/blob/main/wiki/input_data/polygons.md#creating-a-polygon-for-influence-regiondomain-boundary) section of the documentation.

To change the projection of the point cloud, use the *las2las* utility of LAStools. If you compiled City4CFD from the source, the utility is located in ```thirdparty/LAStools/bin64/las2las64```. Otherwise you have to compile [LAStools](https://github.com/LAStools/LAStools) yourself which is pretty simple and straightforward. To transform the point cloud, type:

```/path/to/city4cfd/thirdparty/LAStools/bin64/las2las64 -i input_file.laz -target_epsg xxxx -o output_file.laz```

If the point cloud is missing CRS information (it will say 'unknown' in QGIS), you can set it with -epsg flag, e.g.

```/path/to/city4cfd/thirdparty/LAStools/bin64/las2las64 -i input_file.laz -epsg xxxx -target_epsg xxxx -o output_file.laz```

<p align="right">(<a href="#top">back to top</a>)</p>

## Which CRS should I choose?

Our suggestion would be to first look at the CRS of the point cloud. They are typically localized and therefore stored in CRS that most faithfully describes relations in the scanned region. Otherwise, you can do a location search (typically a country) at [https://epsg.io](https://epsg.io).

<p align="right">(<a href="#top">back to top</a>)</p>