# Changelog

## 2.1.6

- Update farmOS 4.1.0 → 4.1.1.

## 2.1.5

- Update farmOS 4.0.13 → 4.1.0.

## 2.1.4

- Update farmOS 4.0.12 → 4.0.13.

## 2.1.3

- Update farmOS 4.0.9 → 4.0.12.

## 2.1.2

- Fix the dashboard's Metrics showing 0 assets, and the location hierarchy
  showing no locations: on SQLite, farmOS 4's query for assets that aren't
  archived (`archived = FALSE`) matches none, though `archived = 0` does. The
  add-on's image patches those two queries to compare with 0 and 1.

## 2.1.1

- Fix upgrading a farmOS 3 site that had Field Kit installed: farmOS 4 no
  longer includes it, and Drupal won't install another module while one listed
  as installed is missing, so farmOS 4's database updates stopped partway and
  left the site in maintenance mode. Before the updates, the add-on now drops
  installed modules whose code is gone, as Drupal recommends, and logs which.
- After the database updates succeed, the site leaves maintenance mode, which
  failed updates leave on. (To keep farmOS in maintenance mode on purpose,
  turn it on again after the add-on starts.)

## 2.1.0

- HTTPS on farmOS's own port: the new `ssl` option serves port 8096 over HTTPS
  with the certificate files in Home Assistant's `/ssl` (`certfile`,
  `keyfile`). The web UI link and the watchdog follow it.
- Behind a reverse proxy: the new `reverse_proxy` option makes farmOS trust
  the `X-Forwarded-*` headers from `trusted_proxies` (by default Home
  Assistant's internal network, where NGINX Proxy Manager runs), so its links
  use the proxy's name and `https://`. Both options can be on at once.

## 2.0.1

- Fix the build on farmOS 4: its image runs as `www-data`, so the add-on's setup
  (which needs root) failed at `chmod +x /run.sh`. The add-on now switches back to
  root, as on farmOS 3; Apache and drush still run as `www-data`.
- Fix the API key on new farmOS 4 sites: farmOS 4 no longer turns on its OAuth
  server or the Farm Manager role by default, or makes the OAuth signing keys.
  The add-on now enables both and makes the keys when they're missing. Sites
  upgraded from farmOS 3 already have them and keep their key.
- Map the add-on's own folder as `app_config`, the Supervisor's current name for
  `addon_config` (same folder; stops a deprecation warning in its log).

## 2.0.0

- Update farmOS 3.5.9 → 4.0.9.
- New major version: check the upstream release notes before merging.

## 1.0.0

- First release: runs farmOS 3.5.9 (the official image) with its own SQLite
  database, its site, uploaded files and database in the add-on's data
- Applies farmOS's database updates and rebuilds its caches on every start
- Sets the private files path farmOS needs for uploads such as CSV imports
- Makes an API key for sync scripts (an `api_sync` client) in the add-on's
  own folder
