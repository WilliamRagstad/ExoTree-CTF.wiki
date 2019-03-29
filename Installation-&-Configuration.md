# Installation
1. [Download the master branch of ExoTree-CTF](https://github.com/WilliamRagstad/ExoTree-CTF/archive/master.zip).
2. Extract the folder `ExoTree CTF` which is the root directory.
3. Place the folder in your desired location where you want to host it from.
4. Configure your server to host the `ExoTree CTF` directory.

# Configuration
### TL;DR
PHP
* `./core/settings/flags.php`
* `./core/settings/project.php`
* `./core/settings/server.php`
HTML
* `./core/templates/init.php`
* `./core/templates/header.php`
* `./core/templates/footer.php`
Pages
* `./index.php`
* Add your own as you'd like. In the root directory or anywhere else you'd like.
CSS
* `./style/custom.css` - Add custom css here.

## Project
Go to the folder `./core/settings`. Here you can find different files containing data about the contest setup. Open up any of the `.php` files and edit the settings so they fit the contests purpose and style.

## Themes
In the folder `./style/themes` you can find predefined themes that you can use.

To apply one:
1. Open up `./core/templates/init.php`
2. Add the code `<link rel="stylesheet" href="/style/themes/[THEME NAME]">` inside the `<head>`-tag.
