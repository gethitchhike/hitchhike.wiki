# hm.php createpost and hm.php createsite

Use this functions to create new pages and posts. If you have whitespaces in your post name, enclose them in "", for example:

`./hm.php createpost "this is a very simple test"`

**Don't use `.md` or `.smd` in the post name!**

Hitchhike has two type of files, `.md` for posts and `.smd` for sites. The commands `./hm.php createpost <name>` and `./hm.php createpost <name>` will refresh your `sitemap.xml`-file. 

As a template, the file `new.md.sample` will be used. The structure for posts and pages is identical.

You can create blog posts without `hm.php`, then you will have to run `./hm.php sitemap` to refresh your `sitemap.xml`-file.

