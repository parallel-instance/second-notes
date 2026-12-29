>> **A.I made fork. Use at your own risk**.

<div align="center">
<img src="android/app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.png" alt="Logo" />
</div>

<h1 align="center">Second Notes</h1>

<div align="center">

[![Release](https://img.shields.io/github/v/release/parallel-instance/second-notes?style=for-the-badge&label=Release)](https://github.com/parallel-instance/second-notes/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![License](https://img.shields.io/badge/License-AGPL_v3-blue?style=for-the-badge&logo=gnu)](LICENSE)
[![Donate](https://img.shields.io/liberapay/receives/inventory?style=for-the-badge&logo=liberapay&logoColor=white&label=Donate)](https://liberapay.com/inventory/)
[![Upstream](https://img.shields.io/badge/Upstream-Simple_Notes_Sync-red?style=flat&logo=github&logoColor=#181717&label=Upstream)](https://github.com/inventory69/simple-notes-sync/)
</div>

<div align="center">
<strong>SHA-256 hash of the signing certificate:</strong><br />4C:3C:8E:5C:EB:D9:73:A9:B9:9A:E0:EB:6D:7B:44:17:01:CB:5B:DB:AF:F4:E2:7C:B5:AF:D4:4F:F6:EA:FB:43
  
<br /><br />
<strong>English</strong> · <a href="README.de.md">Deutsch</a>
</div>


Notes for Android that work offline and sync with your own WebDAV server. No account, no coud, no tracking.

I built this so my notes would sync with the WebDAV server at home on their own, as soon as I get home. That is still the core idea. Everything else grew around it, and the app works just as well without any server.

<p align="center">
  <img src="docs/screenshots/en/1-overview.png" width="250"alt="Notes overview">
  <img src="docs/screenshots/en/2-editor.png" width="250" alt="Note editor">
  <img src="docs/screenshots/en/3-checklist.png" width="250" alt="Checklist">
  <img src="docs/screenshots/en/4-sync.png" width="250" alt="Self-hosted server settings">
  <img src="docs/screenshots/en/5-keep-import.png" width="250" alt="Google Keep import">
  <img src="docs/screenshots/en/6-themes.png" width="250" alt="Themes and AMOLED">
</p>

## Highlights

- **Your server, no account.** Notes live on your phone and sync with any WebDAV server: Nextcloud, ownCloud, Nutstore, a NAS or the small Docker server in this repo. Without a server the app works just as well.
- **End-to-end encryption (beta).** Turn it on and the server only stores encrypted files. It works across Android, Windows and Linux, see [SYNC.md](docs/SYNC.md#end-to-end-encryption).
- **No silent overwrites.** If a note changed on two devices, you compare both versions side by side and pick the one that stays.
- **Markdown that pastes well.** Live highlighting, tables and a preview. Pasting from a web page, Word or Google Docs keeps headings, lists, links and tables. Share a note as a PDF with formatting and images.
- **Images in notes.** Paste or pick them, resize them, place several side by side.
- **Fast checklists.** Drag an item across the divider to check it, unchecking puts it back where it was, and a read mode turns a list into tap to check.
- **Widgets you can write in.** Edit a note in a small card over the home screen and check items right in the widget.
- **Obsidian and desktop.** Optional Markdown copies of every note on the server, edits made there come back into the app. [Simple Notes Desktop](https://github.com/inventory69/simple-notes-desktop) for Windows and Linux uses the same folder.
- **Coming from Google Keep?** Import a Takeout export, checklists and colors included.
- **Private by design.** Local only folders that never leave the phone, app lock, encrypted backups, no analytics and no Google services.
- **Free and open source (FOSS).** AGPL v3, on F-Droid and IzzyOnDroid. Material 3 design with light, dark and AMOLED themes, 12 languages.

All features: [docs/FEATURES.md](docs/FEATURES.md)

## Quick start

**Server** (any machine with Docker):

1. Get the server files:
   ```bash
   git clone https://github.com/inventory69/simple-notes-sync.git
   cd simple-notes-sync/server
   ```
2. Create the config and the folder for your notes:
   ```bash
   cp config.yml.example config.yml
   mkdir notes-data
   sudo chown 1000:1000 notes-data
   ```
3. The server stores your password as a hash. Run this, type your password and press Enter:
   ```bash
   docker run --rm -i ghcr.io/hacdias/webdav:v6 bcrypt
   ```
   Then replace `PASTE_HASH_HERE` in `config.yml` with the output.
4. Start it:
   ```bash
   docker compose up -d
   ```

**App:**

1. Install it from one of the stores above.
2. Open Settings → Server Settings, switch off Offline Mode and enter
   URL `http://SERVER-IP:8080/`, username `noteuser` and your password (not the hash).
3. Tap **Test Connection**. From now on your notes sync on their own.

Already running Nextcloud or another WebDAV server? Skip the server part. The [quick start guide](QUICKSTART.md) covers that, HTTPS and when the app syncs in the background.

## What's next

End-to-end encryption is in beta, feedback is welcome in [#9](https://github.com/inventory69/simple-notes-sync/issues/9). Ideas and votes on what comes after that live in [Discussions](https://github.com/inventory69/simple-notes-sync/discussions/categories/ideas).

## Documentation

- [Quick start](QUICKSTART.md): server, app, background sync, self-signed certificates, updates
- [Features](docs/FEATURES.md): everything the app does, and the permissions it asks for
- [Sync](docs/SYNC.md): what lands on the server, conflicts, deletions, Markdown files and the desktop app
- [Backup](docs/BACKUP.md): backup files, encryption and restore modes
- [Troubleshooting](docs/TROUBLESHOOTING.md): ordered checks for the common problems
- [Server](server/README.md): the Docker server in detail
- [Changelog](CHANGELOG.md)

## Contributing

Bug reports and pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Feature ideas go to [Discussions](https://github.com/inventory69/simple-notes-sync/discussions/categories/ideas).

Translations happen on [Weblate](https://hosted.weblate.org/engage/simple-notes-sync/), which hosts this project for free. Thank you!

[![Translation status](https://hosted.weblate.org/widget/simple-notes-sync/android-app/svg-badge.svg)](https://hosted.weblate.org/engage/simple-notes-sync/)

If the app is useful to you, you can support it on [Liberapay](https://liberapay.com/inventory/).

## License

GNU Affero General Public License v3.0, see [LICENSE](LICENSE).
