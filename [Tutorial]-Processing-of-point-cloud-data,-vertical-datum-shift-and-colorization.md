This tutorial shows how to process a point cloud in a LAS format by shifting the vertical datum and colorizing the point cloud using RGB data of an orthophoto image.

## Prerequisites

The digital twin toolbox must be up and running at http://localhost:3000 (see ["Setup and usage"](Setup-and-usage) for more info)

Download the sample data folder from this _link_, unzip the folder and add the files inside the `static/data/` directory (see ["Adding data"](Adding-data) section for more info).

The data folder contains a sample of the Washingthon D.C. city downloaded by the open portal [opendata.dc.gov](https://opendata.dc.gov/search).

## Objective

Create a new point cloud file in .las format named `1916_processed.las` given as input data the `1916.las` and `1916.tif`. The new file will be colorized with the RGB values from the `1916.tif` ortophoto image.

The workflow graph is presented below, highlighting steps and tools:

```mermaid
graph LR;
data{static/data/}-->tif("Image (.tif)")-->PDAL;
data{static/data/}-->las("Point Cloud (.las)")-->PDAL;
PDAL-->las_out("Point Cloud (.las)")-->data{static/data/};
```

## Steps

Select `1916 (.las)` from input data section, the data preview is empty by default.

![Select input data from User Interface](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/processing-las-select-input-data.jpg)

Click on the `Create a data sample for preview` to generate the point cloud preview.

Note: this sample is limited to a maximum of 500000 points.

![Create a sample preview of the data](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/processing-las-create-preview.jpg)

Retrieve metadata information by clicking on the `Get projection` button, the `EPSG:26985` authority code will be used in the point cloud processing:

![Get projection metadata from UI](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/processing-las-metadata.jpg)

Generate a new `1916_processed.las` file with following changes:

- apply a vertical datum shift with the [EGM2008](https://github.com/OSGeo/proj-datumgrid/tree/master/world) geoid model, where the `From Crs` is equal to `+init=EPSG:26985 +geoidgrids=./vdatum/egm08_25.gtx` and the `To Crs` field is equal to `EPSG:26985+4269`. The Cesium viewer expects [altitude above the ellipsoid](https://cesium.com/blog/2015/10/26/cloudahoy-migration-to-cesium/#altitude-sea-level-and-the-ellipsoid) for this reason we need to convert it when the original data has elevation above the see level (as in the `1916.las` file)

- colorize the point cloud by applying the value `1916.tif` to the `Raster image` field

![Initialize process](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/processing-las-process.jpg)

New file `1916_processed.las` is available in the `static/data/` directory.

![New generated file available in the select input](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/tutorial/processing-las-output.jpg)
