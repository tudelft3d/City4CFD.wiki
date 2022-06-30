The requirements for polygons are the following:
- One of the following formats: GeoJSON (triangulated), OBJ, STL, PLY, VTP, OFF
- Individual polygons should be valid (Section 2 of [this publication](https://3d.bk.tudelft.nl/hledoux/pdfs/14_cgeo_prepair.pdf)). You might get warning messages and bad results with invalid polygons (garbage in-garbage out)
- Building footprints have to form a planar partition, i.e. they should not overlap

In case your polygons do not meet the criteria, we suggest you use [QGIS](https://qgis.org/en/site/) for preparation. It is open-source and contains most functionalities you require to prepare the data. Alternatively, you can look into [prepair](https://github.com/tudelft3d/prepair) and [pprepair](https://github.com/tudelft3d/pprepair) for repair of non-valid polygons and planar partitions, respectively.

You might have to adjust the [Coordinate Reference System (CRS)](https://www.youtube.com/watch?v=bVi7dCBu1hU) to get a better representation of your polygons. Especially in the case when a point cloud is present, you should compare whether polygons and the point cloud are using the same CRS.

Below you can find some information on handling polygons in QGIS. If you are just getting started, check some of the [beginner tutorials](https://opensourceoptions.com/blog/qgis-tutorial-for-beginners/).

## Polygon splitting and merging

**Polygon splitting** can be used to aid reconstruction when there are considerable height differences in a single polygon. Take for example this building, its polygon, and the LoD1.2 reconstruction of the building.

<p align="center">
  <img width="700" alt="ewi" src="https://user-images.githubusercontent.com/49401914/169842810-915ffe3b-16bc-4686-b539-f79104c0dd08.png">
</p>

One polygon contains the whole building footprint, hence LoD1.2 reconstruction will result in a model that is not accurate. By splitting the polygon, you can get a better representation of reality.

<p align="center">
  <img alt="sliced" src="https://user-images.githubusercontent.com/49401914/170001295-31b41178-d32f-4307-8292-c0fda26f3e50.png">
</p>

<p align="center">
  <img width="300" alt="sliced_reconstructed" src="https://user-images.githubusercontent.com/49401914/169855245-ce4442a7-50d9-4004-ace3-a0b10c688b78.png">
</p>

**Polygon merging** can be beneficial when using flat polygons, e.g. water. Merging polygons ensures there is no abrupt jump in height at their border

<p align="center">
  <img alt="merged" src="https://user-images.githubusercontent.com/49401914/169854602-0720c254-24e3-44a4-b399-01462e1a85ab.png">
</p>

<p align="right">(<a href="#top">back to top</a>)</p>

## Polygon simplification

QGIS contains several simplification algorithms you can use for footprint simplification. Check the figure below on where to find them.

<p align="center">
  <img alt="simplified" src="https://user-images.githubusercontent.com/49401914/175077888-44dc373f-d963-47c7-8370-c331049dc504.png">
</p>

<p align="right">(<a href="#top">back to top</a>)</p>

## Creating a polygon for influence region/domain boundary

You can use create polygon tool in QGIS in case you would like to manually define influence region/domain extent. First, you need to create a new layer by selecting **Layer** &#8594; **Create New Layer** &#8594; **New Shapefile Layer** and selecting **Polygon** as the **Geometry type**.

<p align="center">
  <img alt="merged" src="https://user-images.githubusercontent.com/49401914/169912202-ab4f802f-1ea0-4633-8101-753b52251f0b.png">
</p>

To confirm your selection, click the right mouse button. In the end, you can just export the polygon to GeoJSON format. Make sure to export influence region/domain boundary polygons in the same CRS as the buildings and the point cloud. The same exporting is used when changing to GeoJSON format from other GIS formats.

<p align="center">
  <img width="400" alt="export" src="https://user-images.githubusercontent.com/49401914/169863032-b8a5f09f-1b80-4e16-bdee-b1627f2098ab.png">
</p>

<p align="right">(<a href="#top">back to top</a>)</p>