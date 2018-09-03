# Build methods in Drupal 8

Panels is not ready for production use in Drupal 8 (as of July 2018). In the meantime, we use Views page displays for dynamic listing pages.
Features is no longer required for configuration management as this is now in core.
Backend UI modules are now in core: Administration Views and Module Filter.
Administration Menu is replaced by Admin Toolbar (https://www.drupal.org/project/admin_toolbar), which enhances the admin navigation menu.
For multilingual sites, Entity Translation is now in core.


Training module: Content types and fields

For content that doesn’t display as a ‘page’ (e.g. signposts, partners, rich content elements, event performances) we use the ECK module to create entity types.
Consider our ‘venue site’ model: parent event CT (content type) with children performance entity type.
Create simple Event CT: title, body, run date (start and end date)
Create simple Performance CT: title, date, booking URL
Create Entity Reference field on Performance entity type, referencing parent event
Use Devel module to create test nodes.
Create a simple View of parent nodes and their performances.
Entity Construction Kit module: https://www.youtube.com/watch?v=y0bA_KH-D-I


Training module: Calendar

For calendars, we are using xxx jQuery plugin with listing views.


Training module: Media module

Enable core Media module (introduced in Drupal 8.5). This provides reusable media entities for files, images, video, etc.
Install additional contrib modules: Entity Browser (https://www.drupal.org/project/entity_browser) and Video Embed Field (https://www.drupal.org/project/video_embed_field) for YouTube handling.
Configure field to accept YouTube URLs and display embedded video, using browser widget.
Test on a node
Note: there is an ongoing initiative to enhance Drupal media handling. Drupal 8.6 should see further additions to core. Follow this post for updates: https://www.drupal.org/docs/8/core/modules/media/faq-transition-from-media-entity-to-media-in-core
Good explanation of media types: https://www.drupal.org/docs/8/core/modules/media/creating-and-configuring-media-types


Training module: Configuration management

Configuration Manager module is in Drupal 8 core, so we no longer need to use Features to capture and push configuration changes between environments.

When working with a site hosted on Acquia, follow these steps to configure your local environment:

Clone site (code and db) locally
Create settings.local.php with local db credentials and these two lines:

$settings['hash_salt'] = 'xxx'; //(copy unique hash from settings.php)
$config_directories['vcs'] = $app_root . '/../config/' . basename($site_path);

This leaves local Drupal status report complaining that there is no config sync dir, but not necessarily a bad thing (will prevent someone exporting to sync dir by mistake).

Now you can use this workflow:

Build and configure on your local site.
When you are ready to push some new/changed config to dev site, run ‘drush config-export vcs’ on your local environment.
Git commit the changed YAML files to branch.
Git pull
Fix any reported conflicts (could occur if two people have modified the same config)
Git push 
Run e.g. ‘drush @alias config-import vcs’ on your local environment. Your local site is now synced with latest config from all site builders/devs.
Optionally, you can run ‘drush @alias config-import vcs’ to get your config into the dev / stage / prod site database (or SSH into the server and run it on there).

Note: Step 7 is *essential*. Otherwise, your local site won’t know about config from other members of the team, and you risk wiping it out when you next export. Bad things will happen.

We also use the Config Ignore module (https://www.drupal.org/project/config_ignore) to protect essential configuration from being overwritten. Typically we configure Config Ignore to ignore these configuration entity names:

Stage_file_proxy.settings.yml
Yv_tnew.settings.yml
Google_analytics.settings.yml
system.performance.yml


Training module: Search

Depending on project requirements, we might use core Search module or Acquia Search (a customised Solr implementation).
If installing Acquia Search, use the Acquia Connector module (https://www.drupal.org/project/acquia_connector) to install the service and connect to the Acquia search server. 
Note that Search API is also supported, but not the legacy Solr Search module (https://docs.acquia.com/acquia-search/modules/).


Training module: Feeds and XML importing

Feeds module is not production ready for Drupal 8. It is expected to be stable soon, so could still be a viable option for importing external data via XML or JSON feeds.
In the meantime, we use Migrate and custom migration code to import data from ticketing platform APIs (Tessitura, Spektrix, etc). 

