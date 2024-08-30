
The page [http://locahost](http://locahost) redirects to the login page for not authenticated user.
Is is possible to login using the email/password equal to the environment variables `FIRST_SUPERUSER`/`FIRST_SUPERUSER_PASSWORD` setup in the .env file

![login page](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/login.png)

After the login, click on the `Assets` menu item on the left sidebar to access the list of available assets

![Assets list page](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/assets-list.png)

New assets can be uploaded clicking the `+ Add Asset` button and selecting a file with the `Choose file` input.

![Asset upload](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/asset-upload.png)

The supported data types are:

- `Vector data` shapefile in .shp.zip folder. Please ensure the compressed folder ends with .shp.zip or it will not be accepted as .zip
- `Point cloud data` .las or .laz files
- `Raster images` .tif or .tiff files
- `Models` .glb files

![List of uploaded assets](https://github.com/geosolutions-it/digital-twin-toolbox/wiki/images/assets-uploaded.png)

The asset table shows information about the upload status, the asset can be used inside a pipeline once the status is equal to `SUCCESS`

Model GLB samples for point geometries are available inside the `/backend/samples` folder: model.glb, tree.glb and cone.glb.
