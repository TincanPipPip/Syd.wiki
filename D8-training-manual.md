# Build methods in Drupal 8

Contents
- [Views](#views)
- [Content types and fields](#content-types-and-fields)
- [Calendar](#calendar)
- [Configuration management](#configuration-management)
- [Working locally](#working-locally)
- [Search](#search)
- [Feeds and XML importing](#feeds-and-xml-importing)

## Views


## Content types and fields

For content that doesn’t display as a ‘page’ (e.g. signposts, partners, rich content elements, event performances) we use the [ECK module](https://www.drupal.org/project/eck) to create entity types.

Consider our ‘venue site’ model: parent event CT (content type) with children performance entity type.

- Create simple Event CT: title, body, run date (start and end date)
- Create simple Performance CT: title, date, booking URL
- Create Entity Reference field on Performance entity type, referencing parent event
- Use Devel module to create test nodes.
- Create a simple View of parent nodes and their performances.

[Entity Construction Kit module (Youtube link)](https://www.youtube.com/watch?v=y0bA_KH-D-I)


## Calendar

For calendars, we are using [Zabuto](https://github.com/zabuto/calendar) plugin with listing views.

## Configuration management

Configuration Manager module is in Drupal 8 core, so we no longer need to use Features to capture and push configuration changes between environments.

## Working locally

When working with a site hosted on Acquia, follow these steps to configure your local environment:

- Clone site (code and db) locally
- Create settings.local.php with local db credentials and these two lines:

```php
<?php

$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';
$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;

$settings['cache']['bins']['render'] = 'cache.backend.null';
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';

$databases['default']['default'] = array (
  'database' => '', // db name
  'username' => '', // username
  'password' => '', // password
  'prefix' => '',
  'host' => 'localhost',
  'port' => '3306',
  'namespace' => 'Drupal\\Core\\Database\\Driver\\mysql',
  'driver' => 'mysql',
);

$settings['hash_salt'] = ''; //(copy unique hash from settings.php)
$config_directories['vcs'] = $app_root . '/../config/' . basename($site_path);

ini_set('error_reporting', E_ERROR);
```

- This leaves local Drupal status report complaining that there is no config sync dir, but not necessarily a bad thing (will prevent someone exporting to sync dir by mistake).

- Now you can use this workflow:

  - Build and configure on your local site.
  - When you are ready to push some new/changed config to dev site, run the following on your local environment (`/localsite/docroot`)

```cmd
drush config-export vcs
```

  - Git commit the changed YAML files to branch.
  - Git pull
  - Fix any reported conflicts (could occur if two people have modified the same config)
  - Git push 
  - Run on your local environment.
```cmd
drush config-import vcs
```
  - Your local site is now synced with latest config from all site builders/devs
  - SSH to Acquia server and run the following, this will update config on the development server (alternatively change `dev` to `test` or `prod` to target other environments)
```cmd
drush @alias.dev config-import vcs
```

We also use the [Config Ignore](https://www.drupal.org/project/config_ignore) module to protect essential configuration from being overwritten. Typically we configure Config Ignore to ignore these configuration entity names:

- stage_file_proxy.settings.yml
- Yv_tnew.settings.yml
- google_analytics.settings.yml
- system.performance.yml


## Search

Depending on project requirements, we might use core Search module or Acquia Search (a customised Solr implementation).
If installing Acquia Search, use the Acquia Connector module (https://www.drupal.org/project/acquia_connector) to install the service and connect to the Acquia search server. 
Note that Search API is also supported, but not the legacy Solr Search module (https://docs.acquia.com/acquia-search/modules/).


## Feeds and XML importing

Feeds module is not production ready for Drupal 8. It is expected to be stable soon, so could still be a viable option for importing external data via XML or JSON feeds.
In the meantime, we use [Migrate](https://www.drupal.org/project/migrate) and custom migration code to import data from ticketing platform APIs (Tessitura, Spektrix, etc). 

