# silo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for silo 1.9.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/org-quicko/silo
Help / documentation: https://github.com/org-quicko/silo
Source repository: https://github.com/fe2131-art/tos-silo
Publisher: fe2131-art

## Package contents

The submitted package (`silo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `silo-fe2131art.lang`, `silo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-silo#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-silo (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Silo CMS sends no telemetry or analytics and makes no update check. As packaged it contacts outside systems only for things you set up yourself: webhooks you create (event data is sent to the address you give), an S3-compatible bucket or a Postgres database if you configure one instead of the local disk and SQLite, another silo instance you copy or import from, and plugins you install, which act through the API with the claims you grant them. Remote schema $refs are not fetched as packaged, and authentication cannot be switched off. The web UI and API at http://<NAS>:19044/ are plain HTTP: silo has no user accounts, access is by API key only, and on first start a random root key is minted into data/ROOT_API_KEY.txt in the app data folder (mode 600, never printed to the log); read it with the TOS file manager, connect the admin UI with it, store it safely, then delete that file. Reads are public by design for collections whose schema does not set "x-silo-auth": true, and the media catalog and media files can be read without a key, so set x-silo-auth on private collections, keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Silo CMS sends no telemetry or analytics and makes no update check. As packaged it contacts outside systems only for things you set up yourself: webhooks you create (event data is sent to the address you give), an S3-compatible bucket or a Postgres database if you configure one instead of the local disk and SQLite, another silo instance you copy or import from, and plugins you install, which act through the API with the claims you grant them. Remote schema $refs are not fetched as packaged, and authentication cannot be switched off. The web UI and API at http://<NAS>:19044/ are plain HTTP: silo has no user accounts, access is by API key only, and on first start a random root key is minted into data/ROOT_API_KEY.txt in the app data folder (mode 600, never printed to the log); read it with the TOS file manager, connect the admin UI with it, store it safely, then delete that file. Reads are public by design for collections whose schema does not set "x-silo-auth": true, and the media catalog and media files can be read without a key, so set x-silo-auth on private collections, keep the port on a trusted LAN only and never expose it to the internet.
