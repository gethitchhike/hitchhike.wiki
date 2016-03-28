# Hitchhike installation

The installation of hitchhike is flawlessly easy. You will need [composer](https://getcomposer.org/) to manage the third party libraries.

```
git clone https://github.com/gethitchhike/hitchhike.git
cd hitchhike/
chmod +x ./hm.php
./hm.php update
./hm.php init
```
 Congratulations! Hitchhike is installed! 

## Usage

Use `./hm.php createpost foo` or `./hm.php createsite bar` to create posts and sites. This commands create the post with an sample text and update the sitemap. You can create the post files (*.md) or site files (*.smd) in `content/` by yourself, but then you have to update the sitemap by yourself using `./hm.php sitemap`

For more info, see `./hm.php help`!

