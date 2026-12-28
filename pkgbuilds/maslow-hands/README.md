# maslow-hands 0.1.0 (Experimental)

Packages `hands/` from `letsgomaslow/maslow-os`: the Node 26 engine, its user unit and the `maslow.hands` overlay. Hub 2.1.0 and later carry the built archive as its optional Hands bundle (`/usr/share/maslow-hub/hands/`) and installs it only when the person chooses Install Hands; Hub's `helper/hands_delivery.py` decides which paths this package may own.

## Source

- Release: pass the exact reviewed git archive as `MASLOW_HANDS_ARCHIVE`. The recipe pins commit `c8784b2172980775f0cec161f1016aa0b7ae0765` and archive SHA-256 `c88b4dcbf98894ee6b200ce8ccdd75448811c29f63a449fb8ad79e2db85fb41e` (`git archive --format=tar --prefix=maslow-os/`, git 2.56). The pin records the archive built; repin after a real review.
- Development only: `MASLOW_HANDS_SRC=/path/to/maslow-os` packages that checkout as it is, like `MASLOW_HUB_SRC`. Not pinned and not reviewed; never use it for a release.

`/usr/share/maslow-hands/source.json` records which of the two a package was built from (`mode`, `sourceCommit`, `reviewed`). Hub's `release/check-hands-bundle.py` refuses to bundle any build but `mode: pinned-archive`, `reviewed: true`.

## Installed paths

- `/usr/lib/maslow-hands/{bin,lib,config,package.json}`: the engine. `lib/paths.mjs` reads policy files only from this `config/`. `bin/maslow-handsctl` and `bin/hands-uninstall` (kiosk only) are left out, as are any dev-only modules. No mock ERP ships, so the recipe also drops `devOrigin` from `config/odoo.json` and every loopback origin from `config/apps.json`, and fails the build if `127.0.0.1:8765` is still named in `config/`.
- `/usr/share/maslow-hands/defaults/`: `prices.json` and `groq-models.json`, the tables a later release may override (`CONFIG_OVERRIDABLE`).
- `/usr/lib/systemd/user/maslow-hands.service`: no `.wants` link and no preset. Hub's setup enables it.
- `/usr/share/maslow/plugins/maslow.hands/manifest.json` with `"service": "<pkgver>/maslow.hands/Service.qml"`. The entry point carries the version, as `maslow.hub` does, so a plugin rescan loads new QML. The versioned copy ends in a `maslow.hands` directory because `Service.qml` takes its plugin id from the name of the directory it is loaded from (`Protocol.js` `pluginIdFor`). A bare `<pkgver>/` directory would make it fall back to the kiosk id.
- Depends on `bubblewrap`: `run_command` runs every desktop command inside `/usr/bin/bwrap` and refuses without it.
- `/usr/lib/maslow-hands/config/pipewire/60-maslow-aec.conf`: the PipeWire echo-cancel drop-in Hands Live uses for barge-in. Shipped as a file only; nothing installs it into `~/.config/pipewire/pipewire.conf.d/` (steps in maslow-os `hands/README.md`). Without it Hands Live is half-duplex.
- `/usr/share/licenses/maslow-hands/`: the repository `LICENSE`, `hands/LICENSE` as `LICENSE.hands` and `THIRD_PARTY_NOTICES.md`.

## Building

    MASLOW_HANDS_ARCHIVE=/path/maslow-os-c8784b217.tar makepkg --cleanbuild --noconfirm

`check()` runs `test/release-tree.test.mjs` and `test/overlay-protocol.test.mjs` and imports the engine once. The full suite and the offscreen QML tests stay with the source repository.
