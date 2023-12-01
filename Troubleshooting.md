 # Autoload Classes Not Found

## tl;dr

If you don't know what Composer and Autoloaders are you probably
have downloaded the wrong zip file from the Github [releases](https://github.com/findkit/wp-findkit/releases).
Download a zip named like `findkit-vendor.0.2.1.zip` which includes 
the autoloading for the classes.

## Long answer

The Findkit WordPress plugin uses PSR-4 style autoloading with Composer.
Which means it should be installed using Composer which generates the
autoload files. See this [article](https://www.smashingmagazine.com/2019/03/composer-wordpress/) for more information.

The git repository and the source code zip does not contain the generated autoloader files
but the previously mentioned zip file does.

If you need to get the plugin from git or the source code zip you can manually generate the 
autoload files in the plugin root with:

```
composer install --no-dev
```
