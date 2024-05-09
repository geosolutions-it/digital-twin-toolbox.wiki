## Workflows and dependencies

Due to the different nature of the input data there is need of specific workflows and tools, here a list of main libraries used inside this application:

- [pg2b3dm](https://github.com/Geodan/pg2b3dm) Conversion of polyhedron geometries to 3DTiles
- [i3dm.export](https://github.com/Geodan/i3dm.export) Conversion of point  geometries to 3DTiles
- [PDAL](https://github.com/PDAL/PDAL) Processing of point cloud data
- [py3dtiles](https://gitlab.com/py3dtiles/py3dtiles) Conversion of point cloud to 3DTiles
- [Open3D](https://github.com/isl-org/Open3D) 3D data processing used to generate mesh from point cloud
- [blender](https://github.com/blender/blender) 3D computer graphic toolset used for mesh tiling

The graph below shows the current workflows for each type of data supported: `Shapefiles (.zip)`, `Point Cloud (.las)`, `Mesh (.ply)` and `Image (.tif)`. All the workflows start from the `static/data` folder where the data is located and they end in the `static/tilesets` folder when converted to 3DTiles.

```mermaid
graph LR;
    data{static/data/}-->shp("Shapefile Polygon/LineString (.zip)")-->geom_polygon[Geometry Manipulation]-->postgis_polygon[PostGIS]-->pg2b3dm-->3d_batched((3DTiles))-->tilesets{static/tilesets/};
    data{static/data/}-->shp_point("Shapefile Point (.zip)")-->geom_point[Geometry Manipulation]-->postgis_point[PostGIS]-->i3dm.export-->3d_intance((3DTiles))-->tilesets{static/tilesets/};
    las("Point Cloud (.las)")-->PDAL-->las_out("Point Cloud (.las)")-->data{static/data/};
    data{static/data/}-->tif("Image (.tif)")-->PDAL;
    data{static/data/}-->las("Point Cloud (.las)")-->py3dtiles-->3d_point_cloud((3DTiles))-->tilesets{static/tilesets/};
    las("Point Cloud (.las)")-->pdal_open3D[PDAL/Open3D]-->mesh_out("Mesh (.ply)")-->data{static/data/};
    data{static/data/}-->mesh("Mesh (.ply)")-->blender[Blender Python + Node Script]-->3d_mesh((3DTiles))-->tilesets{static/tilesets/};
    data{static/data/}-->tif_1("Image (.tif)")-->blender[Blender Python + Node Script];
```
