# nhs/data/allocation.py

This files contains the functions used in file allocation.py located under the nhs/data folder

| Function | Description | Returns |
|----------|-------------|---------|
| join_census_with_coords | Inner join the census and gnaf coordinate Lazyframes based on specified columns. Only rows with matching values in `left_code_col` and `right_code_col` of `census` and `coords` respectively will be included in the output.| pl.LazyFrame : A LazyFrame containing the column `right_code_col` and the rest of the columns from `census` and `coords`. |
| sample_census_feature | Randomly samples rows from each group in the census LazyFrame using the value of `feature_col` as the sample size. | pl.LazyFrame : A `LazyFrame` with the columns `[code_col, long_col, lat_col, feature_col]`where each `code_col` group have N number of randomly sampled rows. N is the value of `feature_col` for each group. |
| _get_feat_non_feat_cols | Gets list of feature and non-feature columns from two LazyFrames. | 
| _join_sampled_census_features | Joins two LazyFrames with a sampled census features and coalesce the feature columns. |
| _stack_sampled_census_features | Vertically stacks two LazyFrames with sampled census features, uniting the shared columns. |
| randomly_assign_census_features | Randomly assigns census features to the GNAF coordinates. | pl.LazyFrame : A `LazyFrame` with the columns `[code_col, long_col, lat_col, *feature_cols]` where each `[code_col, long_col, lat_col]` rows are randomly assigned to a combination of the `feature_cols` columns. Each row in the columns `feature_cols` is a **one-hot encoded** value (`True` or `False` indicating the presence of a feature for the corresponding `[code_col, long_col, lat_col]`. |

# nhs/data/filter.py

This file contains the functions used in file filter.py located under nhs/data

| Function | Description | Returns |
|----------|-------------|---------|
| filter_sa1_regions | Filters the LazyFrame to include only rows with specified SA1 area codes. | pl.LazyFrame : A LazyFrame containing only rows with the specified SA1 area codes. |

# nhs/data/geography.py

This file contains the functions used in file geography.py located under nhs/data

| Function | Description | Returns |
|----------|-------------|---------|
| to_geo_dataframe | Transforms point data into a GeoDataFrame with a specified coordinate reference system. | gpd.GeoDataFrame : A GeoDataFrame with points data transformed into the specified coordinate reference system (CRS). The output data will have a geometry column with Point objects and be projected to the specified CRS. |
| read_shapefile |  Reads a shapefile as a GeoDataFrame with a specified coordinate reference system. | 
| _failed_join_strategy | Apply strategy to handle coordinates that could not be attributed to an area polygon. |
| join_coords_with_area | Spatially join `coords` with `area_polygons` rows that contain the points in `coords`. Spatial join combines two GeoDataFrames based on the spatial relationship between the geometries in the two DataFrames. This function joins the points in `coords` with the areas in `area_polygons` if the coordinate points in `coords` fall within an area polygons in `area_polygons`. | pl.LazyFrame : A Polars LazyFrame spatially joined from `coords` and `area_polygons`. The `"geometry"` column is converted to the "Well-Known Text" (WKT) format in the `"geometry_wkt"` column for compatibility with Polars and `"geometry"` column is dropped. |

# nhs/data/handling.py

This file contains the functions used in file handling.py located under nha/data

| Function | Description | Returns |
|----------|-------------|---------|
| read_csv | Load a .csv file into a polars LazyFrame, returning None if exception occur |
| read_xlsx | Load a .xlsx file into a polars `LazyFrame`, returning None if exception occurs. Function returns lazyFrame if sheet_id = 1 and 0 returns dictionary, so default sheet_id is 1. |
| read_parquet | Load a .parquet file into a polars `LazyFrame`, returning None if exception occurs | 
| get_spreadsheet_reader | Maps file extension to corresponding reader function| 
| read_spreadsheets | Return dictionary of key and polars `LazyFrame` given directory of PSV, CSV files. If a file cannot be read, the value will be None. | dict[str, pl.LazyFrame] : Dictionary of polars LazyFrames, with keys as matched from key_pattern |
| to_parquet | Write a polars DataFrame to a parquet file |
| standardize_names | Standardise the column names of a polar Lazy frame dictionary to make them more readable. This function will expand abbreviated names using a census metadata frame containing mappings of abbreviated names to full names in the columns `abbreviation_column_name` and `long_column_name`. Names are also converted to snake_case. | dict[str, pl.LazyFrame] : A dictionary with standarised column names.| 










