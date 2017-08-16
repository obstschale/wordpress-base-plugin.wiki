## What needs to be changed?

After you cloned the repository, there are several files you want to touch.

* Change plugin header in `wordpress-base-plugin.php`.
* Rename `wordpress-base-plugin.php` to match your plugin slug.
* Change `name`, `author` in `package.json`.
* Update `composer.json`:
    * Beside `name`, `description`, etc. also update the namespace for the PSR-4 autoloader.
* Update namespace in forme `wordpress-base-plugin.php` file and in `app/`

*Don't forget to `composer update` if you change the namespace.*