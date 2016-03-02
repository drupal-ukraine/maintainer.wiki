Welcome to the maintainer wiki!

Pushing changes to drupal.org
=====

Example for dmaps module

```sh
git clone --branch 8.x-1.x podarok@git.drupal.org:project/dmaps.git
cd dmaps
git remote add github git@github.com:drupal-ukraine/dmaps.git
git fetch --all
git checkout github/8.x-1.x
git filter-branch --subdirectory-filter d8/modules/custom/dmaps HEAD
git checkout -b filtered
git log  # (Here you need to get latest commit HASH and first commit HASH not included to podarok@git.drupal.org:project/dmaps.git yet)
git checkout 8.x-1.x
git cherry-pick LATEST_HASH HASH_NOT_INCLUDED_TO_DRUPAL_ORG_REPO
git push origin 8.x-1.x
```

