# Hitchhike installation

The installation of hitchhike is flawlessly easy. You will need git for updates and [composer](https://getcomposer.org/) to manage the third party libraries. A usage without composer is not planned.

**Attention:** Make sure your the permissions of the folder are correct, e. g. the webserver process can create files. 

## Get the sourcecode

```
git clone https://github.com/gethitchhike/hitchhike.git
cd hitchhike/
```

## Install libraries & init your blog

```
chmod +x ./hm.php
./hm.php update
./hm.php init
```
Congratulations! Hitchhike is installed! 

## Use Hitchhike

See [Usage](https://github.com/gethitchhike/hitchhike/wiki/Usage) for more details.

