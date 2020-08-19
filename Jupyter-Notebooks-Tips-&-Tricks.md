# Data Frames

Aggregating Based on Select Fields
>     #group by Institution, Site, and ZIP5 and aggregate BaseDistribution to number of records (np.size) and sum (np.sum)
>     df_BD_rows_IS_ZC.groupby(['Institution','Site','ZIP5']).agg({'BaseDistribution': [np.size, np.sum]})

# Spatially Enabled Data Frames
Spatially enabled data frames allow for manipulation of data within shapefiles and feature classes as if they were pandas data frames while still retaining geographic information. 

ESRI Guides:
* https://developers.arcgis.com/python/guide/introduction-to-the-spatially-enabled-dataframe/
* https://developers.arcgis.com/python/guide/visualizing-data-with-the-spatially-enabled-dataframe/

Connecting to Shapefile:
>     zip_shp = working_directory + r"\ZIPCode\ZIPCode.shp"
>     sdf_zip = pd.DataFrame.spatial.from_featureclass(zip_shp)

Visualizing a SEDF

Examples:
* College Enrollment Comparison: https://github.com/WFRCAnalytics/College-Enrollment-2020/blob/master/Enrollment%20Data%202020.ipynb
