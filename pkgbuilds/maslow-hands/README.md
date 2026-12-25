# maslow-hands 0.1.0 (Experimental)

Packages `hands/` from `letsgomaslow/maslow-os`: the Node 26 engine, its user unit and the `maslow.hands` overlay. Hub 2.1.0 carries the built archive as its optional Hands bundle (`/usr/share/maslow-hub/hands/`) and installs it only when the person chooses Install Hands; Hub's `helper/hands_delivery.py` decides which paths this package may own.

## Source

- Release: pass the exact reviewed git archive as `MASLOW_HANDS_ARCHIVE`. The recipe pins commit `5ed4f48e562a59f8865976fb013680ba1189aed1` and archive SHA-256 `2a21f4d5f8f0a5c8c3d7d96fb1b4439950c80a28525a9a425ec9f362bd017831` (`git archive --format=tar --prefix=maslow-os/`, git 2.56).
- Development only: `MASLOW_HANDS_SRC=/path/to/maslow-os` packages that checkout as it is, like `MASLOW_HUB_SRC`. Not pinned and not reviewed; never use it for a release.

`/usr/share/maslow-hands/source.json` records which of the two a package was built from (`mode`, `sourceCommit`, `reviewed`).

## Installed paths

- `/usr/lib/maslow-hands/{bin,lib,config,package.json}`: the engine. `lib/paths.mjs` reads policy files only from this `config/`. `bin/maslow-handsctl` and `bin/hands-uninstall` (kiosk only) are left out, as are any dev-only modules.
- `/usr/share/maslow-hands/defaults/`: `prices.json` and `groq-models.json`, the tables a later release may override (`CONFIG_OVERRIDABLE`).
- `/usr/lib/systemd/user/maslow-hands.service`: no `.wants` link and no preset. Hub's setup enables it.
- `/usr/share/maslow/plugins/maslow.hands/manifest.json` with `"service": "<pkgver>/maslow.hands/Service.qml"`. The entry point carries the version, as `maslow.hub` does, so a plugin rescan loads new QML. The versioned copy ends in a `maslow.hands` directory because `Service.qml` takes its plugin id from the name of the directory it is loaded from (`Protocol.js` `pluginIdFor`). A bare `<pkgver>/` directory would make it fall back to the kiosk id.
- `/usr/share/licenses/maslow-hands/`: the repository `LICENSE`, `hands/LICENSE` as `LICENSE.hands` and `THIRD_PARTY_NOTICES.md`.

## Building

    MASLOW_HANDS_ARCHIVE=/path/maslow-os-5ed4f48e5.tar makepkg --cleanbuild --noconfirm

`check()` runs `test/release-tree.test.mjs` and `test/overlay-protocol.test.mjs` and imports the engine once. The full suite and the offscreen QML tests stay with the source repository.
