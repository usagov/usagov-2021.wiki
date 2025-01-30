# Config Split

## Overview
Config Split is a Drupal 10 module that enhances Drupal's configuration management system by allowing administrators to define sets of configuration items that can be split from the main configuration. This functionality is particularly useful for managing different configuration sets across various environments (development, staging, production) and for separating site-specific configuration from core functionality.

## Requirements
- Drupal 10.x
- PHP 8.1 or higher
- Drupal Core Configuration Management

## Installation

### Using Composer (Recommended)
```bash
composer require drupal/config_split
```

### Manual Installation
1. Download the module from drupal.org/project/config_split
2. Extract it to your modules directory
3. Enable the module through the Drupal administration interface or Drush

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
```bash
# Export configuration split
drush config-split:export

# Import configuration split
drush config-split:import

# List active splits
drush config-split:list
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

## Best Practices

1. **Version Control**
   - Always commit your split configuration files to version control
   - Include split status settings in your settings.php files

2. **Organization**
   - Keep split configurations organized by environment
   - Use meaningful names for split configurations
   - Document the purpose of each split

3. **Security**
   - Never store sensitive information in development splits
   - Use environment-specific splits for API keys and credentials

## Troubleshooting

### Common Issues

1. **Split Not Working**
   - Verify split status in settings.php
   - Check folder permissions
   - Clear Drupal cache

2. **Configuration Conflicts**
   - Review split weights
   - Check for overlapping configuration items
   - Verify greylist settings

### Debug Commands
```bash
drush config-split:export -v
drush config-split:import --debug
```

## API Reference

### Hooks
```php
/**
 * Alter the configuration split settings.
 *
 * @param array $config_split
 *   The configuration split settings array.
 */
function hook_config_split_alter(array &$config_split) {
  // Alter configuration split settings.
}
```

### Events
- ConfigSplitPreExportEvent
- ConfigSplitPreImportEvent
- ConfigSplitPostExportEvent
- ConfigSplitPostImportEvent

## Maintainers
- [Maintainer list from drupal.org]
- [Project page link]

## Additional Resources
- [Official documentation]
- [Community documentation]
- [Issue queue]

## License
This project is licensed under the GNU General Public License v2.0 or later.
