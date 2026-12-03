# Salt fork of WP Remote Users Sync

This is a fork of [froger-me/wp-remote-users-sync](https://github.com/froger-me/wp-remote-users-sync), with a few changes for our two installs:

- courses.theartofcoachingvolleyball.com
- the www./store.theartofcoachingvolleyball.com multisite

**Install updates only from this repo's releases, never from wordpress.org.** The `Update URI` header in `wprus.php` stops WordPress offering wordpress.org updates for this plugin. Keep that header, or an upstream update will replace these changes again.

## Base

Upstream tag `v2.4.1`. The fork commits sit on top of that tag.

## Changes from upstream

| Change | Files | Why |
| --- | --- | --- |
| Limit the meta keys on the settings page to 250. The `wprus_settings_max_meta_keys` filter changes the limit, and `0` removes it. | `inc/class-wprus-settings.php` | The `usermeta` table has about 59k distinct keys, and loading all of them stalls the settings page. |
| Build the "missing key" admin notice from the saved encryption settings. | `inc/class-wprus-settings.php` | Upstream checks properties that are not set yet, so the notice lists the wrong keys. |
| Match a connected site with an empty path against every URL on that site. | `inc/class-wprus-settings.php` | Sites set up as `https://example.com/` did not match. |
| Return early when the user in an outgoing login does not exist. | `inc/api/class-wprus-api-login.php` | Avoids a fatal error. |
| Remove the global `php_log()` debug helper. | `functions.php` | Debug code. |
| Redirect logged-in users away from `wp-login.php`. Logout, password reset, and interim login still show the page. A reauth request shows the page only when the `wprus_allow_logged_in_reauth_request` filter allows it; by default only `bp-spam` is allowed. | `functions.php`, `wprus.php` | Users who are already logged in through sync kept seeing the login form. |
| Do not send a remote logout when `wp-login.php?reauth=1` clears the cookie. | `inc/api/class-wprus-api-logout.php` | A reauth logged users out of every connected site. |
| Listen on `wprus_validate_user_creation`, so registration forms that call `wp_create_user()` directly can create accounts. A connected-site conflict is logged, and the outgoing Create is skipped. | `functions.php`, `wprus.php` | Upstream's identity guard throws for any other registration path. s2Member Pro creates the account after charging the card, so paid checkouts charged customers and created no account. |

## Releasing

Fork versions are `<upstream version>-salt.<n>`, for example `2.4.1-salt.1`.

1. Set `Version:` in `wprus.php` to the new version and commit it.
2. Tag the commit and push the tag:

   ```sh
   git tag v2.4.1-salt.1
   git push origin v2.4.1-salt.1
   ```

3. The Release workflow checks that the tag matches `Version:`, builds `wp-remote-users-sync.zip`, and attaches it to a GitHub release. Upstream's dev files are left out of the zip; `.gitattributes` lists them.

Do not install GitHub's "Source code" zip. Its folder name includes the tag, so WordPress installs it as a second plugin.

## Deploying

Run this on both installs, one right after the other:

```sh
wp plugin install https://github.com/saltlucas/wp-remote-users-sync/releases/download/v2.4.1-salt.1/wp-remote-users-sync.zip --force
```

`--force` replaces the installed copy. Activation and settings stay as they are. On the multisite, one run covers www and store, because they share the plugins folder.

You can also upload the zip in wp-admin under Plugins → Add New → Upload Plugin, then choose "Replace current with uploaded".

Sites on different versions may fail to sync, so update both installs together. This matters most across upstream 2.3 and 2.4: 2.4.0 changed the request format between sites to JSON.

## Updating to a new upstream release

```sh
git remote add upstream https://github.com/froger-me/wp-remote-users-sync.git  # once
git fetch upstream --tags
git checkout -b salt-<version> salt-2.4.1
git rebase --onto v<version> v2.4.1   # replay the fork commits onto the new tag
# resolve conflicts, test, update "Base" above, then release as <version>-salt.1
```

To hear about new releases, watch upstream on GitHub with Watch → Custom → Releases. Patchstack also flags vulnerabilities in this plugin.

New strings use the `wp-remote-users-sync` text domain. Upstream renamed it from `wprus` in 2.4.1.
