# configurations.yml

This file contains the configuration settings for the NHS project. It uses YAML format for easy readability and modification.

## Configuration Options

| Option | Description | Example |
|--------|-------------|---------|
| `logging.log_file` | Path and pattern for log files | `"./logs/out_{time}.log"` |
| `logging.format` | Format string for log messages | `"{time:YYYY-MM-DD at HH:mm:ss} {level} {message}"` |
| `logging.backtrace` | Whether to include backtrace in error logs | `true` |
| `logging.diagnose` | Whether to include variable values in error logs | `true` |
| `logging.level` | Minimum level of messages to log | `"DEBUG"` |
| `logging.retention` | How long to keep log files | `"7 days"` |
| `paths.census_path` | Path to the folder containing SA1 census data | `"./path/to/census_data"` |
| `paths.gnaf_path` | Path to the folder containing GNAF data | `"./path/to/gnaf_data"` |

## Usage

To use these configurations in your code, you can use the `read_config()` function:

```python
from nhs.utils.logging import read_config, config_logger

# Read the configuration
config = read_config('configurations.yml')

# Use the configuration to set up logging
config_logger(config)

# Access other configuration settings
census_path = config['paths']['census_path']
gnaf_path = config['paths']['gnaf_path']
crs = config['crs']

# ... rest of your code ...
```

Remember to update the `configurations.yaml` file with the correct paths and settings for your environment.