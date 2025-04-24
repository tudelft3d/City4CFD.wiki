<img width="600" alt="reconstructed" src="https://github.com/user-attachments/assets/3571d4ec-b1fc-4ee9-ac8f-6f8101dc342a">


Generating geometries for microscale computational wind engineering simulations is a tedious task for academic and application purposes alike. Researchers and engineers often have to rely on existing 3D geometries which were not made with computational fluid dynamics in mind, leading to a mainly manual and time-consuming task of geometry preparation.

Our aim is to address this issue with a purpose-built software, which we called City4CFD. It combines different input data typical in GIS, such as point clouds and 2D polygons, to create a 3D geometry, while keeping the requirements of CFD packages in mind.

In this documentation, you can find information on how the reconstruction is handled, as well as the information on the preparation of input data and the walkthrough of reconstruction parameters.

This software is developed by the [3D Geoinformation Research Group](https://3d.bk.tudelft.nl/) at the Delft University of Technology.


- [City4CFD](Home)
- [[Features]]
  - [Buildings](Features#buildings)
  - [Terrain](Features#terrain)
  - [Surface layers](Features#surface-layers)
  - [Influence region and domain boundaries](Features#influence-region-and-domain-boundaries)
- [Configuration File](Configuration-File)
- [Input Data](Input-Data)
  - [Polygons](Polygons)
  - [Point clouds](Point-clouds)
  - [Aligning polygons and point clouds](Aligning-polygons-and-point-clouds)
  - [Where to find input data?](Where-to-find-input-data%3F)
- [Tutorials](Tutorials)
  - [Delfhsaven, Rotterdam, The Netherlands](Delfhsaven,-Rotterdam,-The-Netherlands)
  - [Scalable Reconstruction, Global](Scalable-Workflow-for-Cities-with-LiDAR-point-cloud-data)