# Hitchhike Constants

Hitchhike uses several constants and globals to control the work of the unit.

## Constants

|Constant|Values|Description|
| ------------- |:-------------:|:-------------:|
|`__BUTTERPHP_ALL__`|`R`|Needed to bootstrap ButterPHP with all components|
|`__CONTENTPATH__`|`__DIR__."/content/"`|Defines the folder for blog.json, posts etc. sites |
|`__USEDOTFORINDEX__`|`true` or `false`|Use a dot for themes, if set to `false`, "index.php" will be used instead|
|`__KEEPCONNECTIONSLOCAL__`|`true` or `false`|Global setting to prevents units from connecting, to foreign server. Units can ignore this value.|

## Globals

- `$bootstrap` - Global instance of `\BTRBootStrap` (ButterPHP)
- `$router` - Global instance of `\BTRRouter` (ButterPHP)  
- `$blog` - Global Object created from the `blog.json` file
- `$metatags` - Global array (key => value) with all meta tags to be displayed in the sites `head`-area

