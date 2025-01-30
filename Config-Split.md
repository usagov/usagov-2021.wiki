# Config Split

## Overview
Config Split is a Drupal 10 module that enhances Drupal's configuration management system by allowing administrators to define sets of configuration items that can be split from the main configuration. This functionality is particularly useful for managing different configuration sets across various environments (development, staging, production) and for separating site-specific configuration from core functionality.

## Configuration

### Basic Setup
1. Navigate to Configuration → Development → Configuration Split Settings
2. Click "Add Configuration Split Settings"
3. Configure the following settings:
   - Label: A human-readable name for the split
   - Folder: The directory where split configuration will be stored
   - Weight: Determines the order of processing when multiple splits exist
   - Status: Whether the split is active

### Advanced Settings
- **Blacklist**: Configuration items that should be completely excluded
- **Graylist**: Configuration items that should be conditionally split
- **Complete Split**: Whether to completely separate the configuration

## Usage

### Command Line (Drush)
Config splits are handled through normal config import/export 
```bash
# Export configuration split
bin/drush cex

# Import configuration split
bin/drush cim
```

### Common Use Cases

#### Development Configuration
```php
$config['config_split.config_split.development']['status'] = TRUE;
```

#### Production Configuration
```php
$config['config_split.config_split.production']['status'] = FALSE;
```

Use drush cim and drush cex for the actions respectively.
And finally:
After copying a remote database to local, drush csim development will import only the configuration in the development split leaving the rest of the configuration from production intact. Now your local configuration contains the production config + the split. Export the production config with drush cex to have the config in git. Continue development, drush cex, deploy code and configuration and on remote environment drush cim (this will ignore the non-active split even if config_split is enabled)