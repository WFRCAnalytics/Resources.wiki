# Table of Contents
* [Jupyter Widgets](#jupyter-widgets)
* [Pandas](#pandas)
  - [Data Frames](#data-frames)
  - [Spatially-Enabled Data Frames](#spatially-enabled-data-frames)
* [Seaborn](#seaborn)

# Jupyter Widgets

Widgets for use in jupyter notebooks: https://ipywidgets.readthedocs.io/en/stable/.html

```python
#import ipywidgets
```

Adjust map widget height:
```python
from ipywidgets import *
map1.layout=Layout(height='700px')
```

# Pandas

## Data Frames

Show all columns in a table:
```python
pd.options.display.max_columns = None
```

Aggregating based on select columns:
```python
#group by Institution, Site, and ZIP5 and aggregate BaseDistribution to number of records (np.size) and sum (np.sum)
df_BD_rows_IS_ZC.groupby(['Institution','Site','ZIP5']).agg({'BaseDistribution': [np.size, np.sum]})
```

## Spatially-Enabled Data Frames
Spatially-enabled data frames allow for manipulation of data within shapefiles and feature classes as if they were pandas data frames while still retaining geographic information. 

ESRI guides:
* https://developers.arcgis.com/python/guide/introduction-to-the-spatially-enabled-dataframe/
* https://developers.arcgis.com/python/guide/visualizing-data-with-the-spatially-enabled-dataframe/
* https://developers.arcgis.com/python/guide/spatially-enabled-dataframe-advanced-topics/

Show simple basemap centered on Salt Lake Valley:
```python
import pandas as pd

#import arcgis libraries
from arcgis.gis import *
gis = GIS()

#create map1 that centers on Salt Lake (can replace 'Salt Lake' with any place name or leave blank for entire world)
map1 = gis.map('Salt Lake')

#show map1
map1
```
Connecting to a local shapefile and visualizing:
```python
import os

#create spatially-enabled data frame by using string variable (zip_shp) that includes full path and file name
working_directory = os.getcwd()
zip_shp = os.path.join(working_directory, r"ZIPCode\ZIPCode.shp")
sdf_zip = pd.DataFrame.spatial.from_featureclass(zip_shp)

#plot zip shapefile using class breaks and blue colors for 'columnname' field
#layer will be added to 'map1' above
sdf_zip.spatial.plot(map_widget = map1,
                     renderer_type='c', # specify the classes renderer using its notation 'c'
                     method='esriClassifyNaturalBreaks',  # classification algorithm
                     class_count=5,  # choose the number of classes            
                     col='columnname',  # numeric column to classify
                     cmap='Blues',  # color map to pick colors from for each class
                     alpha=0.7  # specify opacity
                     )
```


Examples:
* College enrollment comparison: https://github.com/WFRCAnalytics/College-Enrollment-2020/blob/master/Enrollment%20Data%202020.ipynb

# Seaborn
Seaborn library is supposed to be easier to use than base matplotlib and makes nicer looking (non-spatial) plots\
https://seaborn.pydata.org/examples/index.html