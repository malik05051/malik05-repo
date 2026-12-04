# Updating and publishing packages by hand

Every package here is published the same way: change its `PKGBUILD` in this
repository and push to `main`. The push runs **Build and publish packages**,
which builds every package, signs them, and updates the `malik05` database.
Nothing reaches `pacman` until that run has finished and is green.

The commands below work in bash and fish.

## 1. Update the Limine fork from upstream

The fork is [Limine-extra](https://github.com/malik05051/Limine-extra). Its
working branch is `v12.x`.

### One-time setup

```console
git clone https://github.com/malik05051/Limine-extra
cd Limine-extra
git remote add upstream https://github.com/Limine-Bootloader/Limine.git
```

### Check GitHub first

Open the repository page. Under the branch picker it says whether `v12.x` is
behind `Limine-Bootloader:v12.x`:

- **Up to date:** nothing to merge. Run `git pull` and go to step 2.
- **Behind, and "Sync fork" offers to update the branch:** there are no
  conflicts. Click **Update branch**, wait for the **Run the checks** workflow
  to go green, then run `git pull` and go to step 2. Nothing else is needed.
- **Behind, and "Sync fork" says it cannot merge:** there are conflicts.
  Merge locally, below.

### Merge locally

Always start from GitHub's copy, so you never redo a merge that is already
there:

```console
git switch v12.x
git pull
git fetch upstream
git merge upstream/v12.x
```

- **No conflicts:** git opens an editor for the merge message; save and close
  it.
- **Conflicts:** see the next section.
- **To give up at any point:** `git merge --abort` puts everything back as it
  was before the merge.

### Resolving conflicts

`git status` lists the files under "Unmerged paths" ("Chemins non fusionnés"
in French). It says how each one conflicts:

- **both modified** ("modifié des deux côtés"): both sides changed the same
  lines.
- **both added** ("ajouté de deux côtés"): both sides created a file with the
  same name.

`git diff <file>` shows each conflict. Our version is between `<<<<<<<` and
`=======`, upstream's between `=======` and `>>>>>>>`. For each one:

1. Keep what both sides need. Usually that is both: upstream's change, and
   our addition next to it. Dropping our side loses one of the fork's
   features.
2. Delete the three marker lines.
3. When the file has no markers left, run `git add <file>`.

When every file is added, run `git commit`. Then build (below): a merge that
resolves cleanly can still fail to compile, when upstream renamed something
our code uses.

If a conflict looks hard, run `git merge --abort` and ask for help. Nothing
is lost.

### Where the fork's conflicts happen

The fork adds code to these files, so they are the ones upstream changes
collide with:

| File | What the fork adds there |
| --- | --- |
| `common/lib/bli.c`, `bli.h` | The extra Boot Loader Interface variables and `LoaderFeatures` bits |
| `common/menu.c` | Multi-profile UKI entries, Type #1 entries, `@saved` and preferred entries |
| `common/lib/bls.c`, `bls.h` | Type #1 (`/loader/entries`) support |
| `common/lib/smbios.c`, `smbios.h` | Upstream's SMBIOS reader plus the fork's PCR 1 measurement |
| `common/lib/tpm.c`, `tpm.h` | Tagged measurements and PCR bank reporting |
| `common/lib/dropin.c`, `hii.c`, `uki.c`, `pe.c` | Drop-in drivers, keyboard layout, UKI profiles |
| `checks/cases/uefi.py`, `tpm.py` | The fork's expected `LoaderFeatures` and SMBIOS prompts |
| `AGENTS.md` | The "This fork: Limine-extra" section at the end, for AI agents |

### A merge you already did

If `git merge` shows conflicts that you (or a merged pull request) resolved
before, your local `v12.x` is older than GitHub's: you skipped `git pull`, or
an earlier merge is still half done. Don't resolve them again:

```console
git merge --abort
git pull
git log --oneline -3
```

The top commit should match the newest one on GitHub's `v12.x`. Then check
GitHub again, from the top of this step.

### Check that it builds

```console
./bootstrap
./configure --enable-werror --enable-uefi-x86-64 --enable-bios
make
```

`./bootstrap` needs network access, because it downloads Limine's
dependencies. A failure here usually means upstream renamed something our
extra code uses. Fix it before going further: the package build in step 3
would fail the same way.

### Push it

```console
git push origin v12.x
```

## 2. Tag the release

Use upstream's version number with `-extra` on the end:

| Situation | Tag | Package version |
| --- | --- | --- |
| New upstream release 12.9.7 | `v12.9.7-extra` | `2:12.9.7.extra-1` |
| A second release on the same upstream number | `v12.9.7-extra.2` | `2:12.9.7.extra-2` |
| A third | `v12.9.7-extra.3` | `2:12.9.7.extra-3` |

The second form uses a dot, not a hyphen (`-extra.2`, not `-extra-2`): the
release workflow rejects a second hyphen.

```console
git tag v12.9.7-extra
git push origin v12.9.7-extra
```

Add `-s` (`git tag -s`) if you sign your tags. Pushing the tag starts
Limine-extra's own release workflow, which builds the binary release. Its
**Actions** tab shows whether that worked. The pacman package does not depend
on it: it builds the source from the tag itself.

## 3. Publish to the pacman repository

In this repository, change one line in
[`limine-extra/PKGBUILD`](limine-extra/PKGBUILD) to the tag you just pushed:

```
_tag=v12.9.7-extra
```

Leave `pkgrel` and `epoch` alone: the version comes from the tag.

Then commit and push, either in GitHub's web editor (the pencil icon on the
file, then **Commit changes**) or with git:

```console
git clone https://github.com/malik05051/malik05-repo
cd malik05-repo
# edit limine-extra/PKGBUILD
git commit -am "limine-extra: Update to v12.9.7-extra"
git push
```

## 4. Wait for the build, then update

1. Open **Actions -> Build and publish packages** in this repository and wait
   until the run for your commit is green. It rebuilds every package, so it
   takes several minutes.
2. Check what the repository now offers:

   ```console
   sudo pacman -Sy
   pacman -Si limine-extra
   ```

3. Update:

   ```console
   sudo pacman -Syu
   ```

If limine-entry-tool (or limine-mkinitcpio-hook) is installed, its hook then
copies the new loader to the ESP and runs the signing your setup is configured
for, enrolling the config's hash if `ENABLE_ENROLL_LIMINE_CONFIG=yes` is set
in `/etc/default/limine`. Without it, copy `/usr/share/limine/BOOTX64.EFI` to
the ESP yourself. With Secure Boot on, run `sudo sbctl verify` before
rebooting. After the reboot, `bootctl status` shows the new version.

With Secure Boot on and the hash enrolled, Limine hides the editor (`E`) on
purpose; change the kernel command line in `/etc/default/limine` and run
`sudo limine-update` instead.

## Other packages

All of them follow step 3: edit the `PKGBUILD`, push, wait for the green run.

| Package | Where the code lives | What to change in its `PKGBUILD` |
| --- | --- | --- |
| `limine-extra` | Limine-extra (tag) | `_tag=` |
| `limine-timeshift-sync` | [limine-timeshift-sync](https://github.com/malik05051/limine-timeshift-sync) (tag) | Push a new tag such as `v1.2.0` there first, then set `_tag=v1.2.0` and `pkgrel=1` |
| `neuralscreen` | [DLSS5-NeuralScreen-Linux](https://github.com/malik05051/DLSS5-NeuralScreen-Linux) (commit) | `_commit=` (the full hash) and `pkgver=1.8.2.r<count>.g<short hash>`, from `git rev-list --count <commit>` and `git rev-parse --short=7 <commit>` |
| `limine-entry-tool`, `limine-mkinitcpio-hook`, `limine-dracut-support` | Copies of the AUR packages | Replace all three `PKGBUILD`s with the new AUR ones together: they build from the same tag. Keep the comment at the top of each. |
| `m-alert` | [M-Alert](https://github.com/malik05051/M-Alert) (commit of tag `v<pkgver>`) | Push the tag there first, then set `_commit=` (the full hash the tag points at, from `git ls-remote --tags`), `pkgver=`, `pkgrel=1`, and the first `sha256sums` entry (`makepkg -g` prints it). It builds from the commit, not the tag, so replacing a release (moving the tag) does not break the build: it keeps the previous commit until this is updated |

To rebuild a package without a code change (for example after a packaging
fix), raise its `pkgrel` by one. Otherwise pacman sees the same version and
does not update.

### Packages built somewhere else (`systemd-arab-edition`)

1. Open the
   [`repo` release](https://github.com/malik05051/malik05-repo/releases/tag/repo),
   edit it, and drop the `.pkg.tar.zst` files in.
2. Run **Actions -> Reindex the repository database -> Run workflow**.
   Unsigned files are signed during the reindex.

### Removing a package or going back a version

- **Remove:** run **Actions -> Remove a package** with its name. If it is built
  here, also delete its directory, or the next push brings it back.
- **Roll back:** delete the newer files from the `repo` release, then run
  **Reindex the repository database**.

## Controlling the workflows by hand

Every workflow can be driven from the **Actions** tab of its repository, or
from a terminal with `gh` (`sudo pacman -S github-cli`, then `gh auth login`
once). The `gh` commands below work from any directory.

### This repository's workflows

| Workflow | Runs | By hand |
| --- | --- | --- |
| Build and publish packages (`build.yml`) | On every push to `main` | Rebuilds and republishes every package, e.g. after a failed run that was not your fault |
| Reindex the repository database (`reindex.yml`) | Only by hand | After uploading packages yourself, or to rebuild a database that went wrong |
| Remove a package (`remove.yml`) | Only by hand | Takes one package out of the database, and its files out of the release unless told not to |

In the web page: **Actions**, pick the workflow on the left, **Run workflow**,
then the green **Run workflow** button. With `gh`:

```console
gh workflow run build.yml -R malik05051/malik05-repo
gh workflow run reindex.yml -R malik05051/malik05-repo
gh workflow run remove.yml -R malik05051/malik05-repo -f package=neuralscreen-debug -f delete_files=true
```

### Following, re-running, and stopping a run

```console
gh run list -R malik05051/malik05-repo -L 5
gh run watch <run id> -R malik05051/malik05-repo
gh run view <run id> -R malik05051/malik05-repo --log-failed
gh run rerun <run id> -R malik05051/malik05-repo --failed
gh run cancel <run id> -R malik05051/malik05-repo
```

`gh run list` gives the run ids. In the web page, open the run: **Re-run
jobs** and **Cancel workflow run** are at the top right.

Cancel a build only before its **Publish** step starts. A run cancelled
during **Publish** can leave packages uploaded with the old database; run the
build again to finish it.

### Pushing without building

Put `[skip ci]` anywhere in the commit message and the push starts no build,
for instance to fix a typo in the README:

```console
git commit -m "README.md: Fix a typo [skip ci]"
```

Do not use it for a `PKGBUILD` change: that package would not be published
until the next build.

### Stopping all builds for a while

```console
gh workflow disable build.yml -R malik05051/malik05-repo
gh workflow enable build.yml -R malik05051/malik05-repo
```

In the web page: **Actions**, **Build and publish packages**, the `...` menu,
**Disable workflow**. Pushes while it is disabled build nothing; run it by
hand once it is enabled again.

### Limine-extra's workflows

| Workflow | Runs | By hand |
| --- | --- | --- |
| Run the checks (`run_checks.yml`) | On every push and pull request | Re-run a failed run from its page |
| Release (`release.yml`) | On every pushed `v*` tag | Builds the binary release for a tag again |

```console
gh workflow run release.yml -R malik05051/Limine-extra -f tag=v12.11.1-extra
```

The pacman package does not depend on either: it builds from the tag itself.

### Looking at and cleaning up the release

```console
gh release view repo -R malik05051/malik05-repo --json assets --jq '.assets[].name'
gh release download repo -R malik05051/malik05-repo -p 'limine-extra-*'
gh release delete-asset repo <file name> -R malik05051/malik05-repo -y
```

After deleting packages from the release, run **Reindex the repository
database**, or the database still offers what was deleted.

## Publishing when the build workflow cannot

If GitHub Actions is down, or a package only builds on your machine, build it
yourself and let the reindex sign and index it. This needs no key on your
machine.

1. Change the `PKGBUILD` and build it:

   ```console
   cd malik05-repo/<package>
   makepkg -s
   ```

2. Upload the package, and commit the `PKGBUILD` change without starting a
   build, so the next build does not undo it:

   ```console
   gh release upload repo *.pkg.tar.zst -R malik05051/malik05-repo --clobber
   git commit -am "<package>: Update to <version> [skip ci]"
   git push
   ```

3. Run **Reindex the repository database** and wait for it to go green. It
   signs the uploaded package and puts it in the database.

### Without GitHub Actions at all

This needs the signing key in your own GPG keyring. Never paste it anywhere to
get it there. Run it in bash (`bash` first, if you are in fish), in an empty
directory holding the packages you built:

```console
key=9EB820E32291639E0E8A8516B6B763F6A4C101F8
gh release download repo -R malik05051/malik05-repo \
    -p malik05.db.tar.gz -p malik05.files.tar.gz
# GitHub turns the epoch's ':' into '.'; rename first so the database agrees.
for f in *:*.pkg.tar.zst; do [ -e "$f" ] && mv "$f" "${f//:/.}"; done
for f in *.pkg.tar.zst; do gpg --detach-sign --no-armor -u "$key" "$f"; done
repo-add --sign --key "$key" malik05.db.tar.gz *.pkg.tar.zst
# repo-add makes these symlinks, which a release cannot hold.
for n in db files; do
    rm -f malik05.$n malik05.$n.sig
    cp malik05.$n.tar.gz malik05.$n
    cp malik05.$n.tar.gz.sig malik05.$n.sig
done
rm -f *.old *.old.sig
gh release upload repo * -R malik05051/malik05-repo --clobber
```

Then commit the `PKGBUILD` change with `[skip ci]` as in step 2 above.

## When the update does not show up

| Symptom | Cause | Fix |
| --- | --- | --- |
| Tag pushed, nothing changes | The package builds from `_tag` in the `PKGBUILD`, not from the newest tag | Step 3 |
| `PKGBUILD` pushed, still the old version | The build has not finished yet | Wait for the green run, then `sudo pacman -Syu` |
| Build run is red | The tag does not exist, or the source no longer builds. The other packages are still built and published; only the ones named in the last step ("Report the packages that did not build") kept their previous version | Open the failed run's log; check `git ls-remote --tags` for the tag |
| pacman still says "there is nothing to do" | Local database copy is stale | `sudo pacman -Syyu` |
| Version did not go up | `pkgrel` or the tag was not raised | Raise one of them and push again |
| "invalid or corrupted package (PGP signature)" | The repository key is not trusted | See "Using the repository" in [README.md](README.md) |
