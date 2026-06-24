This tutorial shows how to convert a shapefile with polygon geometries to 3D Tiles.

See the [Prerequisites](Tutorials#prerequisites) section before starting this tutorial.

## Objective

Create the buildings volumes in 3D Tiles format given as input data the `Building_Footprints_join_Building_3D_EPSG_26985.shp.zip` shapefile that represent the buildings footprint.

The workflow graph is presented below, highlighting steps and tools:

```mermaid
graph LR;
    shp("Shapefile Polygon/LineString (.shp.zip)")-->geom_polygon[Geometry Manipulation]-->postgis_polygon[PostGIS]-->pg2b3dm-->3d_batched((3DTiles));
```

## Steps

Select the `Pipelines` menu item in the left sidebar and then click on the `+ Add Pipeline` to create a new pipeline.
In the `Add Pipeline` dialog enter `Buildings` as title and select the `Building_Footprints_join_Building_3D_EPSG_26985.shp.zip` from the asset dropdown then click on save.

![Create a new pipeline](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-create-pipeline.png)

A new pipeline is available in the table, click on the title to enter the edit page

![Edit the pipeline](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-edit-pipeline.png)

Update the geometry by creating a volume based on properties, change the `Upper limit height` using the expression dropdown to create a volume generating the following expression: `(func($minZ) + (var(max_z) - var(min_z)))`; Where `$minZ` is the average minimum z of the feature geometry (computed) and `max_z`/`min_z` are properties of the features.

![Change polygons geometry using an expression](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-expression-pipeline.png)

Generate 3D Tiles by clicking on the `Run` button. (The generated tileset can be downloaded from the user interface with the download icon near the `SUCCESS` status tag.)

Tip: the `Maximum geometric error` and `Geometric error factor` could be adjusted to define the visibility range of the tileset on the map.

![Initialize tiling process from user interface](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-create-3dtiles.png)

Preview of generated 3D Tiles in Cesium.js by clicking on the tileset link under the `SUCCESS` status tag.

![Visualize the tileset output result in a Cesium viewer](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-preview-3dtiles.jpg)
