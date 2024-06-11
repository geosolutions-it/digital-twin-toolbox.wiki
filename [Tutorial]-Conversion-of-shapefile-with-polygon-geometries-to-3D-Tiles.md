This tutorial shows how to convert a shapefile with polygon geometries to 3D Tiles.

## Prerequisites

The digital twin toolbox must be up and running at http://localhost:3000 (see ["Setup and usage"](Setup-and-usage) for more info)

Download the sample data folder from this _link_, unzip the folder and add the files inside the `static/data/` directory (see ["Adding data"](Adding-data) section for more info).

The data folder contains a sample of the Washingthon D.C. city downloaded from the open portal [opendata.dc.gov](https://opendata.dc.gov/search).

## Objective

Create the buildings volumes in 3D Tiles format given as input data the `Building_Footprints_join_Building_3D_EPSG_26985.zip` shapefile that represent the buildings footprint.

The workflow graph is presented below, highlighting steps and tools:

```mermaid
graph LR;
    data{static/data/}-->shp("Shapefile Polygon/LineString (.zip)")-->geom_polygon[Geometry Manipulation]-->postgis_polygon[PostGIS]-->pg2b3dm-->3d_batched((3DTiles))-->tilesets{static/tilesets/};
```

## Steps

Select `Building_Footprints_join_Building_3D_EPSG_26985 (.zip)` from input data section, the data preview renders the building footprint surfaces as initial view.

![Select input data from User Interface](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-select-input-data.jpg)

Update the geometry by creating a volume based on properties, change the `Upper limit height` to create a volume using the following expression: `$minZ + (MAX_Z - MIN_Z)`; Where `$minZ` is the average minimum z of the feature geometry (computed) and `MAX_Z`/`MIN_Z` are properties of the features.

![Apply variables in user interface to change the geometries](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-modify-geometry.jpg)

Generate 3D Tiles using the default properties by clicking on the `Create tileset` button.

Tip: minimum and maximum geometric error could be adjusted to define the visibility range of the tileset on the map.

![Initialize tiling process from user interface](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-create-tileset.jpg)

Preview of generated 3D Tiles in Cesium.js by clicking on the `Tileset preview` button in the feedback box.

![Visualize the tileset output result in a Cesium viewer](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/polygon-preview-tileset.jpg)

The generated tileset can be found inside the `static/tilesets` directory in the sub-folder named `Building_Footprints_join_Building_3D_EPSG_26985`.
