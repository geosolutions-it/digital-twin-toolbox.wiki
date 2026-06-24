This section provides some tutorials to learn how to use and manage processing workflows in the Digital Twin Toolbox:

1. [Conversion of shapefile with polygon geometries to 3D Tiles](%5BTutorial%5D-Conversion-of-shapefile-with-polygon-geometries-to-3D-Tiles)

2. [Conversion of shapefile with point geometries to 3D Tiles](%5BTutorial%5D-Conversion-of-shapefile-with-point-geometries-to-3D-Tiles)

3. [Conversion of point cloud data to 3D tiles](%5BTutorial%5D-Conversion-of-point-cloud-data-to-3D-tiles)

## Prerequisites

The digital twin toolbox must be up and running at http://localhost (see ["Setup and usage"](Setup-and-usage) for more info).

Make sure the workers needed by these tutorials are running: the `vector` worker for the shapefile tutorials and the `point-cloud` worker for the point cloud tutorial, e.g. started with `./scripts/compose.sh --workers vector,point-cloud -- up`. Without the matching worker the pipeline upload succeeds but the conversion never runs.

Download the sample data folder from this [link](https://www.dropbox.com/scl/fi/14f4swivg5uvj7fhndmix/digital_twin_toolbox_tutorial_assets.zip?rlkey=yiw9p20js66w9omisqwx5318g&st=zm3tumwk&dl=1), unzip the folder and upload the file in the application (see ["Adding data"](Adding-data) section for more info).

The data folder contains a sample of the Washingthon D.C. city downloaded by the open portal [opendata.dc.gov](https://opendata.dc.gov/search).
