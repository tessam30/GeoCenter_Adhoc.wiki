### Attaching spatial attributes from shapefile to point data

Steps
1. Download GADM Data for Georgia and add to ArcMap workspace
2. Load GEO_Activities_2018.shp
3. Spatial join using parameters found below
![Spatial Join Parameters](https://user-images.githubusercontent.com/5873344/47858175-cc406900-ddc1-11e8-880c-df8152bf9b79.png)  
4. Export joined data as a flat file (.txt or .csv) using the export from attribute table option within ArcMap.
5. Load flat file in Tableau 
6. Join flat file to admin2 (gadm36_GEO_2.shp) file using the common field for ADM2 names.


