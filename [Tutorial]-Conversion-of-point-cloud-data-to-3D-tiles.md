This tutorial shows how to convert a point cloud in LAS format (.las file) to 3D Tiles.

## Prerequisites

The digital twin toolbox must be up and running at http://localhost:3000 (see ["Setup and usage"](Setup-and-usage) for more info)

Create the `1916_processed.las` file by following the section ["[Tutorial] Processing of point cloud data, vertical datum shift and colorization"]([Tutorial]-Processing-of-point-cloud-data,-vertical-datum-shift-and-colorization).

## Objective

Create a point cloud in 3D Tiles format given as input data the `1916_processed.las` file.

The workflow graph is presented below, highlighting steps and tools:

```mermaid
graph LR;
    data{static/data/}-->las("Point Cloud (.las)")-->py3dtiles-->3d_point_cloud((3DTiles))-->tilesets{static/tilesets/};
```

## Steps

Select `1916_processed (.las)` from input data section
then click the `Create a data sample for preview` button, now the preview shows the color of the raster image applied to the processed point cloud data.

![Select input data from User Interface and create preview](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/las-select-input-data.jpg)

Retrieve metadata information by clicking on the `Get projection` button, the `EPSG:26985` authority code will be used after in the tiling process.

![Get projection metadata from UI](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/las-metadata.jpg)

Generate 3D Tiles by clicking on the `Create tileset` button using following properties:

- Add the projection authority number `26985` in the CRS number field
- Add a geometric error scale factor of `0.15`

![Initialize tiling process from user interface](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/las-create-tileset.jpg)

Preview of generated 3D Tiles in Cesium.js by clicking on the `Tileset preview` button in the feedback box

![Visualize the tileset output result in a Cesium viewer](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/las-preview-tileset.jpg)

The generated tileset can be found inside the `static/tilesets` directory in the sub-folder named `1916_processed`.
