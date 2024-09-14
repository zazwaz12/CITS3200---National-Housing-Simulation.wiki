# configurations.yml

This file contains the configuration settings for the NHS project. It uses YAML format for easy readability and modification.

## Configuration Options

| Option | Description | Example |
|--------|-------------|---------|
| `logging.log_file` | Path and naming convention for logs (including timestamp). You can additionally specify one of `"stdout", "stderr"` to log to standard output/error instead. | `"./logs/out_{time}.log"` |
| `logging.format` | Format string for log messages | `"{time:YYYY-MM-DD at HH:mm:ss} {level} {message}"` |
| `logging.backtrace` | TRUE for detailed backtrace logging for debugging | `true` |
| `logging.diagnose` | Whether to include extra diagnostic information | `true` |
| `logging.level` | Log level; ["TRACE", "DEBUG", "INFO", "SUCCESS", "WARNING", "ERROR", "CRITICAL"] | `"DEBUG"` |
| `logging.retention` | Log retention period; logs older than this will be deleted | `"7 days"` |
| `data.census_path` | Path to the census data files | `"./path/to/census_data"` |
| `data.gnaf_path` | Path to the GNAF (Geocoded National Address File) data | `"./path/to/gnaf_data"` |
| `data.shapefile_path` | Path to the shapefile used for geospatial analysis | `"path/to/shapefile.shp"` |
| `data.output_path` | Path of the output | `"./output"` |
| `data.crs` | Default Coordinate Reference System (CRS) for spatial data | `"EPSG:7844"` |
| `data.sa2_area_column` | The column in your data that contains SA2 area names | `"SA2_NAME21"` |
| `data.sa1_area_code_column` | The column in your data that contains SA1 area codes | `"SA1_CODE21"` |
| `simulation.num_cores` | Number of CPU cores to use for parallel processing | `4` |
| `simulation.num_iterations` | Number of iterations to run for analysis or simulations | `10` |
| `simulation.enable_random_distribution` | FALSE to skip random distribution | `false` |
| `simulation.enable_visualization` | FALSE to skip visualization | `false` |

Remember to update the `configurations.yaml` file with the correct paths and settings for your environment.