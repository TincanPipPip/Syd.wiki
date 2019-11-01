# Build methods in Drupal 8

Contents
- [Node view modes](#node-view-modes)
- [Blocks](#blocks)
- [Views](#views)
- [Content types & fields](#content-types-&-fields)
- [Calendar](#calendar)
- [Configuration management](#configuration-management)
- [Working locally](#working-locally)
- [Search](#search)
- [Feeds & XML importing](#feeds-&-xml-importing)
- [Metatags & paths](#metatags-&-paths)
- [XML sitemap](#xml-sitemap)

## Node view modes
Usually we keep all the view modes of a CT template in one file using the logic to check which view mode is used, i.e
```twig
({% if view_mode == "teaser" %} … {% endif %})
```

## Blocks

Before adding any blocks to a page, it is very important first to enable the block you want to add in the Block Layout
We usually add them under the Hidden region and then output them manually in the template.

Blocks can be added to any page using a similar twig_tweak function on any template, e.g.
```twig
{{ drupal_block(‘sidebar’) }}
```

## Views
When a view needs to be embedded within a page (as it is with most of the views in D8 because Panels module is still not usable), (ie. we know we won’t use that view as a page coming from views) we can use the [Views Reference](https://www.drupal.org/project/viewsreference]) module.

Ensure all view displays have logically named machine names (not just the default `displaytype_x`)

Once all the views are done, depending on the spec, we would know on which pages they will be used. Depending on the CT of these pages, we want to add some logic to the template to check for the URL of the page and depending on this to render the view.

If for whatever reason we can't use that module, we can just need the Master display of the view. We can then embed the view directly in the template like this: 
```twig
{% if '/whats-on' in url %} {{ drupal_view('whats_on', 'default') }} {{% endif %}}
```

## Content types & fields

For content that doesn’t display as a ‘page’ (e.g. signposts, partners, rich content elements, event performances) we use the [ECK module](https://www.drupal.org/project/eck) to create entity types.

Consider our ‘venue site’ model: parent event CT (content type) with children performance entity type.

- Create simple Event CT: title, body, run date (start and end date)
- Create simple Performance CT: title, date, booking URL
- Create Entity Reference field on Performance entity type, referencing parent event
- Use Devel module to create test nodes.
- Create a simple View of parent nodes and their performances.

[Entity Construction Kit module (Youtube link)](https://www.youtube.com/watch?v=y0bA_KH-D-I)

## Blocks
For global content/repeated content use custom block types, and then place the block directly in the template with [Twig Tweak](https://www.drupal.org/docs/8/modules/twig-tweak/cheat-sheet)

## Calendar

For calendars, we are using [Zabuto](https://github.com/zabuto/calendar) plugin with listing views.

For date pickers, we are using [Lightpick.js](https://github.com/wakirin/Lightpick)

## Configuration management

Configuration Manager module is in Drupal 8 core, so we no longer need to use Features to capture and push configuration changes between environments.

Almost everything is treated as config in D8 except:
- Block content
- Nodes content
- Menu items
- Shortcut links in the admin toolbar,
- The on/off option for putting the site under maintenance mode (/admin/config/development/maintenance)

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


## Feeds & XML importing

Feeds module is not production ready for Drupal 8. It is expected to be stable soon, so could still be a viable option for importing external data via XML or JSON feeds.
In the meantime, we use [Migrate](https://www.drupal.org/project/migrate) and custom migration code to import data from ticketing platform APIs (Tessitura, Spektrix, etc). 

## Metatags & paths
Generally set the body field and image field of every CT as mandatory so we are sure there will be content to display if the page is shared anywhere. Sometimes this information is not shown on the front end but it’s important to be there (because of the Social Media & SEO).

Set up path aliases for all the CTs, usually they follow the menu structure but for all Event pages or Blog pages, for example, we set up custom ones. Also, for pages like these (with a custom aliases) we create menu rules using the menu_position module.

## XML sitemap
Enable XML sitemap for every publicly visible CT individually (D8 defaults all CTs as excluded) through the XML module settings.
Exclude the 404 page from the individual node settings form when editing the page.