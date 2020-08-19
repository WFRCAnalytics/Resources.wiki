# Spatially Displaying data

## Spatially Enabled Data Frames

ESRI Guides:
* https://developers.arcgis.com/python/guide/introduction-to-the-spatially-enabled-dataframe/
* https://developers.arcgis.com/python/guide/visualizing-data-with-the-spatially-enabled-dataframe/

Examples:
* College Enrollment Comparison: https://github.com/WFRCAnalytics/College-Enrollment-2020/blob/master/Enrollment%20Data%202020.ipynb
 * Connecting to Shapefile:
zip_shp = working_directory + r"\ZIPCode\ZIPCode.shp"
sdf_zip = pd.DataFrame.spatial.from_featureclass(zip_shp)