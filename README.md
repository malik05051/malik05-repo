# My repo that hosts my packages for Arch Linux

This repository's `repo` release holds the pacman database and every package.

| Package | Description |
| --- | --- |
| [`limine-extra`](limine-extra/) | [Limine](https://github.com/malik05051/Limine-extra) with systemd Boot Loader Interface support, so `bootctl` can see and drive it. Replaces Arch's `limine`. |
| [`limine-entry-tool`](limine-entry-tool/) | [limine-entry-tool](https://gitlab.com/Zesko/limine-entry-tool) from the AUR, built here: `limine-install`, `limine-enroll-config` and the other Limine entry tools. |
| [`limine-mkinitcpio-hook`](limine-mkinitcpio-hook/) | limine-entry-tool plus the pacman hooks that add kernels to `limine.conf` as mkinitcpio builds their initramfs. Replaces `limine-entry-tool`. |
| [`limine-dracut-support`](limine-dracut-support/) | The same for dracut. Replaces `limine-entry-tool`, and conflicts with `limine-mkinitcpio-hook`. |
| [`limine-timeshift-sync`](limine-timeshift-sync/) | [limine-timeshift-sync](https://github.com/malik05051/limine-timeshift-sync): lists Timeshift's btrfs snapshots in the Limine menu, each bootable with the kernel it was taken with, and restores them with that kernel put back. |
| [`neuralscreen`](neuralscreen/) | [DLSS5-NeuralScreen-Linux](https://github.com/malik05051/DLSS5-NeuralScreen-Linux): NVIDIA's DLSS 5 neural renderer applied to the whole Wayland desktop. Its debug symbols are in `neuralscreen-debug`. |
| [`m-alert`](m-alert/) | [M-Alert](https://github.com/malik05051/M-alert): alertes météo en temps réel par département, avec la carte de vigilance Météo-France. Runs on the system `electron44`. |
| `systemd-arab-edition` and friends | [systemd-arab-edition](https://github.com/malik05051/systemd-arab-edition), along with its `-libs`, `-resolvconf`, `-sysvcompat`, `-tests` and `-ukify` packages. |

## Using the repository

The packages and the database are signed. Import the key here :

```console
$ curl -LO https://github.com/malik05051/malik05-repo/releases/download/repo/malik05.asc
# pacman-key --add malik05.asc
# pacman-key --lsign-key 9EB820E32291639E0E8A8516B6B763F6A4C101F8
```

`--lsign-key` is the step that makes the key trusted; without it pacman
rejects every package as coming from an unknown signer.

Then add this to the end of `/etc/pacman.conf`:

```ini
[malik05]
SigLevel = Required
Server = https://github.com/malik05051/malik05-repo/releases/download/repo
```

Then:

```console
# pacman -Syu <package>
```

## How packages are built

Every directory holding a `PKGBUILD` is a package.
[`.github/workflows/build.yml`](.github/workflows/build.yml) builds all of
them in an `archlinux:base-devel` container on every push to `main` and on
demand, then:

1. runs `makepkg -s` for each package,
2. adds the results to `malik05.db.tar.gz` with `repo-add`, carrying the
   published database forward so packages this run did not build keep their
   entries,
3. uploads the packages and the database to the `repo` release.

`.db` and `.files` are uploaded as copies of their `.tar.gz` counterparts,
because `repo-add` makes them symlinks and a release asset cannot be one.

Packages uploaded by hand, such as `systemd-arab-edition`, are not indexed by
that workflow, which only sees what it built. Run **Reindex the repository
database** ([`.github/workflows/reindex.yml`](.github/workflows/reindex.yml))
from the Actions tab after such an upload: it rebuilds the database from every
package in the release, keeping the newest version of each.

## Managing packages

Step-by-step instructions for updating the Limine fork, publishing any
package, and running the workflows by hand are in
[WORKFLOW_HELP.md](WORKFLOW_HELP.md). AI agents follow [AGENTS.md](AGENTS.md).

Everything is done from GitHub: pushes to this repository, the
[`repo` release](https://github.com/malik05051/malik05-repo/releases/tag/repo)'s
page, and the Actions tab.

- **Update a package built here**: edit its `PKGBUILD` (a new `pkgver`,
  `_tag` or `pkgrel`) and push. The build publishes it and updates the
  database.
- **Add a package built here**: add a directory with a `PKGBUILD`, then push.
- **Publish or update a package built elsewhere**, like `systemd-arab-edition`:
  upload the `.pkg.tar.zst` files to the `repo` release (edit the release and
  drop them in), then run **Reindex the repository database**. Unsigned
  uploads get signed.
- **Remove a package**: run **Remove a package** with its name. It is taken
  out of the database and, unless you untick it, its files are deleted from
  the release. For a package built here, also delete its directory, or the
  next push brings it back.
- **Roll back to an older version**: delete the newer files from the release
  and run **Reindex the repository database**. It indexes the newest version
  left.

## Signing the packages

Every package and the database are signed by
`9EB820E32291639E0E8A8516B6B763F6A4C101F8`, whose armoured private key lives in
the repository's `GPG_PRIVATE_KEY` secret. The key carries no passphrase,
because the workflows run unattended; the secret is what protects it.

Both workflows check for that secret and publish unsigned if it is missing, so
signing fails open rather than breaking a build. A green run therefore does not
prove anything was signed; the release itself does:

```console
$ gpg --verify malik05.db.sig malik05.db
```

To replace the key, generate a new one, put the armoured private key in
`GPG_PRIVATE_KEY`, delete the old `.sig` assets from the release, and run the
reindex; it re-signs everything that is missing a signature. Users then need to
`pacman-key --add` and `--lsign-key` the new one.
