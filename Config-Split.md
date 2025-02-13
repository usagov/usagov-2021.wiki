# Config Split

## Overview
Config Split is a Drupal 10 module that enhances Drupal's configuration management system by allowing administrators to define sets of configuration items that can be split from the main configuration. This functionality is particularly useful for managing different configuration sets across various environments (development, staging, production) and for separating site-specific configuration from core functionality.

## Configuration

### Basic Setup
1. Navigate to [Configuration → Development → Configuration Split Settings](http://localhost/admin/config/development/configuration/config-split)

### **Advanced Settings**
- **Complete Split**:  
  - Configuration listed here is removed from the main sync directory and stored separately in the split directory.  
  - When exporting, modules are removed from `core.extension` (and re-added when importing with the split enabled).  
  - Dependencies are updated, and a **config patch** is stored in the split directory.  

- **Partial Split**:  
  - Configuration remains in the main sync directory.  
  - Differences between the **active config** and **sync directory** are stored as a **config patch** in the split directory.  
  - Useful for settings that should be **different per environment** while still existing in the main sync.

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
$config['config_split.config_split.local_split']['status'] = TRUE;
$config['config_split.config_split.cloud_split']['status'] = FALSE;
```

#### Cloud Configuration
```php
$config['config_split.config_split.local_split']['status'] = FALSE;
$config['config_split.config_split.cloud_split']['status'] = TRUE;
```

## Important Workflow
- After copying a remote database to local, `drush cim --partial` will import only the configuration in the active split while preserving production settings.
    - Now your local (active) configuration contains the production config & the local split. 
- Export config with `drush cex` prior to pushing to repo.
