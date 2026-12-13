# busabase for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for busabase 1.8.0,
packaged unmodified from the official upstream Docker image.
Official site: https://busabase.com
Help / documentation: https://github.com/busabase/busabase
Source repository: https://github.com/fe2131-art/tos-busabase
Publisher: fe2131-art

## Package contents

The submitted package (`busabase-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `busabase-fe2131art.lang`, `busabase-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-busabase#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-busabase (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and works offline; the Cloud Connect tunnel, external PostgreSQL or S3 storage, the optional PreviewFile file-preview service and any AI agent connections are not configured here and only send data to the services you enable yourself. WARNING, no authentication: the open-source edition has no login at all (accounts, roles and permissions belong to the separate hosted Busabase Cloud), so anyone who can reach port 19051 can read, change and delete everything in the workspace; keep it on a trusted LAN only and never expose it directly to the internet. Open http://<NAS>:19051/dashboard/local; it starts with an empty workspace.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and works offline; the Cloud Connect tunnel, external PostgreSQL or S3 storage, the optional PreviewFile file-preview service and any AI agent connections are not configured here and only send data to the services you enable yourself. WARNING, no authentication: the open-source edition has no login at all (accounts, roles and permissions belong to the separate hosted Busabase Cloud), so anyone who can reach port 19051 can read, change and delete everything in the workspace; keep it on a trusted LAN only and never expose it directly to the internet. Open http://<NAS>:19051/dashboard/local; it starts with an empty workspace.
