### Requirements

- Drush 8.x
- Local AMP stack setup (e.g. LAMP, MAMP, XAMPP)
- Composer
- Node.js
- Gulp.js

### Installation

- Setup local AMP stack, pointing your DocumentRoot to local root/docroot folder (`/site-root/docroot`)
- From site's root folder (`/site-root`), run

```cmd
git clone https://github.com/TincanPipPip/syd_make_8.git docroot
```

- Run the following to install the make file

```cmd
cd docroot
drush make syd8.make -y
```

- Once complete, duplicate `/docroot/sites/default/default.settings.php` and rename to `/docroot/sites/default/settings.php`

- **Temporary - patch core with the following to fix 8.6 install issues**
[https://www.drupal.org/files/issues/2018-09-17/2999737-10_1.patch](https://www.drupal.org/files/issues/2018-09-17/2999737-10_1.patch)

- Install Drupal as normal, ensuring you use a strong password, and save the login details to [TClients](https://tclients.tincan.co.uk/)

- Add the following code to the bottom of the settings.php file:

```php
$config_directories['vcs'] = $app_root . '/../config/default';
```

- Uncomment the following code and place after the `$databases['default']['default']` code:

```php
if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {
  include $app_root . '/' . $site_path . '/settings.local.php';
}
```

- **Publish to Acquia** Note: in-development sites should all be run from the prod environment to preserve content & uploaded files

  - Create a new project on Acquia Cloud
  - From your local Drupal root, run

  ```cmd
  drush archive-dump --tar-options="--exclude=themes/pippip/node_modules --exclude=sites/default/files" --destination=../mysite.tar.gz
  ```

  - Upload to `mysite.tar.gz` to Dropbox/alternative (so there is a publically available url for the file)
  - In the Acquia project environment, select `Install Drupal`, then `Import from URL`, pasting in the public link to the archive.
  - **Temporary due to current Acquia setup**
    - get the git repo url from Acquia (in the Acquia cloud project, click on the environment and copy the 'SSH URL' field)
    - delete all files/folders from your local `site-root` directory
    - in `site-root` run:
    ```cmd
    git clone <acquia-repo-url> .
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
$config_directories['vcs'] = $app_root . '/../config/' . basename($site_path);

//$conf['stage_file_proxy_origin'] = 'http://prod.url'; // no trailing slash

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

- (Optional) Follow [Pippip](https://github.com/TincanPipPip/Pippip-v2#setup) setup instructions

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