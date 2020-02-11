### Requirements

- Drush 8.x
- Local AMP stack setup (e.g. LAMP, MAMP, XAMPP)
- Composer
- Node.js
- Gulp.js

### Installation

- Create your local project root folder, and run:

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <label> 7260affc-993e-449c-aa6f-4840045fc73c
```

e.g.

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- untitled "Un.Titled" 7260affc-993e-449c-aa6f-4840045fc73c
```


- Uncomment the following code and place after the `$databases['default']['default']` code:

```php
if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {
  include $app_root . '/' . $site_path . '/settings.local.php';
}
```


- Create `/docroot/sites/default/settings.local.php`, and paste the following inside (adding your local DB details, and ensuring you get the hash_salt value from settings.php)

```php
<?php

$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';
$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;

$settings['cache']['bins']['page'] = 'cache.backend.null';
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

$settings['hash_salt'] = '';

ini_set('error_reporting', E_ERROR);
```

- Run

```cmd
drush cr
```

- From the local site root folder (`/site-root`), add the following entries to `.gitignore`

```cmd
docroot/sites/default/settings.local.php
node_modules
.DS_Store
.vscode
```

- Add/commit/push all changes to git repo


### Notes for local development
- `development.services.yml`:
```
# Local development services.
#
# To activate this feature, follow the instructions at the top of the
# 'example.settings.local.php' file, which sits next to this file.
parameters:
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```