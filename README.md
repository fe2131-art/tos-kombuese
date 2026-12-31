# kombuese for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for kombuese 2.2.1,
packaged unmodified from the official upstream Docker image.
Official site: https://suppe12.github.io/kombuese/
Help / documentation: https://github.com/Suppe12/kombuese
Source repository: https://github.com/fe2131-art/tos-kombuese
Publisher: fe2131-art

## Package contents

The submitted package is released as `kombuese_x86_64.tar.gz` and
`kombuese_aarch64.tar.gz` (attached to this repository's Releases) and
submitted to the portal as `kombuese-fe2131art_2.2.1_x86_64.tar.gz`
and `kombuese-fe2131art_2.2.1_aarch64.tar.gz`; it contains exactly
four files at the root:
`config.ini`, `kombuese-fe2131art.lang`, `kombuese-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-kombuese#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-kombuese (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check (disabled with KOMBUESE_UPDATE_URL=off) and no background yt-dlp update (disabled). AI is off by default (provider extern; nothing is sent to Anthropic or any AI provider unless you configure one in Settings). Open Food Facts is contacted only when you swap an ingredient or scan a barcode, and recipe/video imports fetch only the page or video you ask for. PDF download needs the optional Gotenberg service (not included, so the PDF button returns 502; the print view works without it). It runs as a non-root user (1000:1000). There is no default password: the first visitor creates the admin account on the setup page. Plain HTTP, trusted LAN only.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check (disabled with KOMBUESE_UPDATE_URL=off) and no background yt-dlp update (disabled). AI is off by default (provider extern; nothing is sent to Anthropic or any AI provider unless you configure one in Settings). Open Food Facts is contacted only when you swap an ingredient or scan a barcode, and recipe/video imports fetch only the page or video you ask for. PDF download needs the optional Gotenberg service (not included, so the PDF button returns 502; the print view works without it). It runs as a non-root user (1000:1000). There is no default password: the first visitor creates the admin account on the setup page. Plain HTTP, trusted LAN only.
