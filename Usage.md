# Usage

> In the future, you will have 2 ways of blogging: One via `hm.php` and one via an online backend using the `backend`-module. At the alpha versions, the backend module is not finished.

## Create posts and sites

You can create pages and posts using `hm.php createpost "postname"` and `hm.php createsite "postname"`. You can also create the posts in the `/content/` folder, but then you will have to update the sitemap by yourself. Also you will get sample content for your new post/site

### Force sitemap update

To force an update of your sitemap, use `./hm.php sitemap`.

## Unit management

You can list current modules with `./hm.php units`, you can enable or disable it using `./hm.php disable|enable <unitname>`

> The functions `./hm.php install <unitname>` and `./hm.php remove <unitname>` are not implemented yet

## Emergency breakdown/ Maint toggle

To disable the complete site, you can use `./hm.php service`. To enable it, run the command again.