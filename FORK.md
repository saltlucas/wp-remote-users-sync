# Salt fork of WP Remote Users Sync

This is a fork of [froger-me/wp-remote-users-sync](https://github.com/froger-me/wp-remote-users-sync), with a few changes for courses.theartofcoachingvolleyball.com and its connected sites.

**Do not install upstream updates over this plugin from wp-admin.** They replace these changes without warning. Turn off auto-updates for this plugin on every site that runs the fork.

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

## Updating to a new upstream release

```sh
git remote add upstream https://github.com/froger-me/wp-remote-users-sync.git  # once
git fetch upstream --tags
git checkout -b salt-<version> main
git rebase --onto v<version> v2.4.1   # replay the fork commits onto the new tag
# resolve conflicts, test, then update "Base" above
```

To hear about new releases, watch upstream on GitHub with Watch → Custom → Releases. Patchstack also flags vulnerabilities in this plugin.

Upstream 2.4.0 changed the request format between sites to JSON. Upgrade every connected site at the same time.

New strings use the `wp-remote-users-sync` text domain. Upstream renamed it from `wprus` in 2.4.1.
