# hm.php update

`hm.php update` updates the dependencies in `./vendor/` and pulls a new commit from the hitchhike-repo. The command uses `git` and `composer`, both programs need to be installed.

- https://getcomposer.org
- https://git-scm.com/

# Steps (just for understanding)

1. Toggle service mode
1. Update composer dependencies
1. Enable all disabled units
1. Get fresh source code
1. Check for updates for all units from the repository
1. Install updates, if any
1. Disable previous enabled plugins 
1. Toggle service mode


