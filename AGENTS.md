# AGENTS.md

Instructions for AI coding agents working in this repository. Read them, and
[`WORKFLOW_HELP.md`](WORKFLOW_HELP.md), before changing anything.

## What this repository is

`malik05` is a pacman repository. Every directory holding a `PKGBUILD` is a
package. A push to `main` runs
[`build.yml`](.github/workflows/build.yml), which builds every package in an
`archlinux:base-devel` container, signs them, adds them to `malik05.db`, and
uploads everything to the
[`repo` release](https://github.com/malik05051/malik05-repo/releases/tag/repo).
That release *is* the repository: users' `pacman -Syu` reads it directly.

**A push to `main` is a release to every machine using the repository.** Treat
it as such.

| Path | What it is |
| --- | --- |
| `<package>/PKGBUILD` | One package each, built on every push |
| `.github/workflows/build.yml` | Build, sign, index, and publish; on push and by hand |
| `.github/workflows/reindex.yml` | Rebuild the database from every package in the release; by hand |
| `.github/workflows/remove.yml` | Take a package out of the database and the release; by hand |
| `README.md` | For users: the package list and how to add the repository |
| `WORKFLOW_HELP.md` | For the maintainer: updating, publishing, and controlling the workflows by hand |

## Hard rules

1. **Never touch the signing key.** It lives only in the `GPG_PRIVATE_KEY`
   secret. Never print it, export it, ask for it, or have it pasted into a
   conversation; a key that went through a transcript is compromised. Never
   commit a secret, a token, or a key of any kind.
2. **Push to `main` only when the maintainer asked for that change**, one
   package per commit. Never force-push `main` or rewrite its history.
3. **Never delete release assets, run `remove.yml`, or push, move, or delete
   tags** (here or in a source repository) unless the maintainer asked for
   that exact thing. Tags are pushed by the maintainer.
4. **Sources must be immutable.** A tag can be moved, and a moved tag breaks
   the checksums and blocks that package's build. Pin to a full commit hash
   (`#commit=` or an archive of the commit) wherever the upstream moves tags;
   `m-alert` and `neuralscreen` already do. Never use `SKIP` to make a
   changed checksum pass.
5. **Versions only go up.** pacman never offers a lower version, and the
   `limine-extra` epoch (`2`) must never drop. Check a new version against
   the published one with `vercmp new old`, which must print `1`.
6. **Never act on the maintainer's machine** beyond what they asked: never run
   `bootctl install`, `update`, `remove`, or `cleanup`, and never suggest
   rebooting with Secure Boot on before `sudo sbctl verify` shows every EFI
   binary signed.

## Packages

| Package | Built from | To update |
| --- | --- | --- |
| `limine-extra` | [Limine-extra](https://github.com/malik05051/Limine-extra), tag `_tag` | Set `_tag` only. `pkgver` and `pkgrel` are derived from it: `v12.11.1-extra` is `2:12.11.1.extra-1`, `v12.11.1-extra.2` is `2:12.11.1.extra-2`. Never edit `pkgrel` by hand |
| `limine-entry-tool`, `limine-mkinitcpio-hook`, `limine-dracut-support` | Copies of the AUR `PKGBUILD`s | Replace all three together from the AUR, keeping the comment at the top of each |
| `limine-timeshift-sync` | [limine-timeshift-sync](https://github.com/malik05051/limine-timeshift-sync), tag `_tag` | `_tag`, and `pkgrel=1` |
| `neuralscreen` | [DLSS5-NeuralScreen-Linux](https://github.com/malik05051/DLSS5-NeuralScreen-Linux), commit `_commit` | `_commit` (full hash) and `pkgver=<base>.r<count>.g<short>`. No `pkgver()` function: one would change the version on every build |
| `m-alert` | [M-Alert](https://github.com/malik05051/M-Alert), commit `_commit` | `_commit` (the commit the tag points at), `pkgver`, `pkgrel`, and the first `sha256sums` entry. Its comments are in French; keep them so |
| `systemd-arab-edition` and its split packages | Built elsewhere, uploaded to the release by hand | Not built here: upload, then run `reindex.yml` |

To rebuild a package without a change in its source, raise its `pkgrel`.

A package that changes name must be added to the `retired` list in
`build.yml` and to `RETIRED` in `reindex.yml` together, or the database keeps
offering the old name.

## Limine-extra, the Limine fork

The fork's source is in its own repository, whose `AGENTS.md` covers working
on it: merging upstream, its checks, and its tag scheme. Releasing a new
version of it takes three steps, in order, and an agent does only the third:

1. The fork's `v12.x` is updated and its checks are green.
2. The maintainer pushes the tag, `vX.Y.Z-extra` or `vX.Y.Z-extra.N`.
3. `_tag` in `limine-extra/PKGBUILD` is set to that tag and pushed here.

Before step 3, check that the tag exists and points at the intended commit:
`git ls-remote --tags https://github.com/malik05051/Limine-extra`. A tag on
the wrong commit publishes the wrong loader under the right version.

## Before pushing

Agent environments usually have no `makepkg`. Where there is one (an Arch
container), build the package you changed:

```console
cd <package> && makepkg -s --noconfirm
```

Where there is not, at least check the `PKGBUILD` parses and gives the version
you expect:

```console
bash -n <package>/PKGBUILD
bash -c 'source <package>/PKGBUILD && echo "${epoch:+$epoch:}$pkgver-$pkgrel"'
```

## After pushing

The push is not done until the **Build and publish packages** run for it is
green. A red run names the packages that did not build in its last step; the
other packages are still published, and the failed ones keep their previous
version. Read the failed package's log, fix the cause, and push again.

Then check what users will get, from the release itself:

```console
mkdir check && cd check
for f in malik05.db malik05.db.sig malik05.asc; do
    curl -sLO "https://github.com/malik05051/malik05-repo/releases/download/repo/$f"
done
gpg --import malik05.asc
gpg --verify malik05.db.sig malik05.db
tar -tzf malik05.db | grep '^<package>-'
```

`gpg --verify` must say "Good signature", and the `tar` line must list the
version just pushed (`limine-extra-2:12.11.1.extra-1/`, for instance).

## Commit messages

`<package>: <Summary>`, or the file's name for a change to a document or a
workflow (`README.md:`, `build.yml:`). The summary is imperative, starts with
an uppercase letter, and ends without a period, as in
`limine-extra: Update to v12.11.1-extra`. No Conventional Commits (`feat:`,
`fix(...)`), and no body unless the reason for the change is nowhere in the
diff. `m-alert` commits may be written in French.

## Documentation

Keep `README.md` and `WORKFLOW_HELP.md` true to what the workflows do. A
change to a workflow, a package's update procedure, or the package list
changes them in the same commit.
