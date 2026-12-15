# Releasing

Owner: Ryan Haddon (@rahaddon). Backup: Ajay Singh (@aj2967), Adam Lammie (@adam-lammie).

Customers install this plugin from WordPress.org ([`reviewscouk-for-woocommerce`](https://wordpress.org/plugins/reviewscouk-for-woocommerce/)). WordPress.org serves the plugin from its own SVN repository (`https://plugins.svn.wordpress.org/reviewscouk-for-woocommerce/`), not from GitHub, so every release is copied there by hand. The only SVN committer is the `reviewscouk` WordPress.org account, held by the owner. It has 2FA on and its own SVN password (set under the account's security settings).

The code in SVN must always be built from a tagged commit on `master` in this repository.

## Steps

1. Merge the change to `master` through a pull request.
2. In the same PR, set the new version in all four places and add a changelog entry:
   - `woocommerce-reviews.php`: the `Version:` header and both `$appVersion` values
   - `readme.txt`: `Stable Tag:` and a new `= x.y.z =` section under `== Changelog ==`
3. Tag the merge commit on `master`. Tags have no `v` prefix and match the WordPress.org version:

   ```sh
   git checkout master && git pull
   git tag 1.6.0
   git push origin 1.6.0
   ```

4. Copy that tag to WordPress.org SVN and tag it there too:

   ```sh
   git clone --branch 1.6.0 --depth 1 https://github.com/Reviewscouk/WooCommercePlugin.git wc-release
   svn checkout https://plugins.svn.wordpress.org/reviewscouk-for-woocommerce wp-svn
   rsync -a --delete --exclude .git --exclude .github --exclude .gitignore --exclude README.md --exclude RELEASING.md wc-release/ wp-svn/trunk/
   cd wp-svn
   svn add --force trunk && svn status | awk '/^!/{print $2}' | xargs -r svn rm
   svn cp trunk tags/1.6.0
   svn commit -m "Release 1.6.0 (GitHub tag 1.6.0, commit <sha>)" --username reviewscouk   # SVN password, not the login password
   ```

5. Check the release:
   - `curl -s 'https://api.wordpress.org/plugins/info/1.2/?action=plugin_information&request%5Bslug%5D=reviewscouk-for-woocommerce' | jq -r .version` shows the new version (can take a few minutes).
   - `diff -r` of `wp-svn/tags/1.6.0` against the git tag shows no differences apart from the excluded files.
6. Create a GitHub Release from the tag with the changelog entry.

## Rules

- Only tag and release commits that are on `master`. Release candidates (`x.y.z-rcN`) are for testing and are never copied to SVN.
- Never move or delete a tag once it is pushed, in git or SVN. Customers may already have installed that version. Fix the problem in a new version instead.
- Never commit to SVN anything that is not a git tag in this repository.
- Use semantic versioning: bump the patch number for fixes and the minor number for new features.
- Only the owner holds the `reviewscouk` WordPress.org login and SVN password. Keep 2FA on. A backup who needs to release asks the owner.
