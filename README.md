# fdm-monster for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for fdm-monster 2.1.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/fdm-monster/fdm-monster
Help / documentation: https://docs.fdm-monster.net
Source repository: https://github.com/fe2131-art/tos-fdm-monster
Publisher: fe2131-art

## Package contents

The submitted package (`fdm-monster-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `fdm-monster-fe2131art.lang`, `fdm-monster-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-fdm-monster#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-fdm-monster (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on first start FDM Monster contacts GitHub (api.github.com) to download its web client bundle into the app data folder and to check the latest upstream server release; no account data is sent. After that it contacts only the printers you add (OctoPrint, or Moonraker, PrusaLink or Bambu Lab in LAN mode if you enable those experimental integrations), including their camera streams, using the API keys you enter. Anonymous diagnostics (Sentry error reports) are off by default and are sent to Sentry only if you enable them in settings. The web UI at http://<NAS>:18994/ is plain HTTP: finish the first-time setup wizard promptly to create the root administrator account (no default credential is packaged), keep login required and registration off, and keep the port on a trusted LAN only, never exposed to the internet. Printers must already run OctoPrint (or an enabled experimental integration) on your LAN; this app does not drive a printer directly.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on first start FDM Monster contacts GitHub (api.github.com) to download its web client bundle into the app data folder and to check the latest upstream server release; no account data is sent. After that it contacts only the printers you add (OctoPrint, or Moonraker, PrusaLink or Bambu Lab in LAN mode if you enable those experimental integrations), including their camera streams, using the API keys you enter. Anonymous diagnostics (Sentry error reports) are off by default and are sent to Sentry only if you enable them in settings. The web UI at http://<NAS>:18994/ is plain HTTP: finish the first-time setup wizard promptly to create the root administrator account (no default credential is packaged), keep login required and registration off, and keep the port on a trusted LAN only, never exposed to the internet. Printers must already run OctoPrint (or an enabled experimental integration) on your LAN; this app does not drive a printer directly.
