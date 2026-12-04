# AGENTS.md : dépôt pacman `malik05-repo`

Consignes pour les agents de code IA (Claude Code, Codex, Copilot, Cursor…) qui travaillent sur ce
dépôt. Lisez ce fichier, puis [README.md](README.md) (fonctionnement du dépôt) et
[WORKFLOW_HELP.md](WORKFLOW_HELP.md) (mise à jour pas à pas de chaque paquet), avant de modifier
quoi que ce soit.

## Ce qu'est ce dépôt

Le dépôt pacman Arch Linux `[malik05]`. Chaque dossier qui contient un `PKGBUILD` est un paquet.
Les paquets et la base `malik05.db` sont publiés dans la Release `repo` et signés avec la clé
`9EB820E32291639E0E8A8516B6B763F6A4C101F8`.

| Paquet | Source | Ce qui fait une nouvelle version |
| --- | --- | --- |
| `m-alert` | [M-Alert](https://github.com/malik05051/M-Alert), un commit précis (`_commit`) | `_commit`, `pkgver`, `pkgrel`, première `sha256sums` |
| `limine-extra` | [Limine-extra](https://github.com/malik05051/Limine-extra), un tag | `_tag` |
| `limine-timeshift-sync` | [limine-timeshift-sync](https://github.com/malik05051/limine-timeshift-sync), un tag | `_tag`, `pkgrel=1` |
| `neuralscreen` | [DLSS5-NeuralScreen-Linux](https://github.com/malik05051/DLSS5-NeuralScreen-Linux), un commit | `_commit`, `pkgver` |
| `limine-entry-tool`, `limine-mkinitcpio-hook`, `limine-dracut-support` | Copies de l'AUR | Les trois `PKGBUILD` remplacés ensemble |
| `systemd-arab-edition` et ses sous-paquets | Construits ailleurs, envoyés à la main dans la Release | Pas de dossier ici : envoi des fichiers puis **Reindex** |

## Règles impératives

1. **Un push sur `main` publie.** Le workflow **Build and publish packages** reconstruit, signe et
   publie **tous** les paquets, et les utilisateurs les reçoivent au prochain `pacman -Syu`. Ne
   poussez sur `main` que si le propriétaire l'a demandé.
2. **Ne touchez qu'au paquet demandé.** Une demande sur M-Alert ne concerne que `m-alert/`. Les
   paquets Limine démarrent des PC : une erreur les rend impossibles à démarrer.
3. **Toute modification d'un paquet relève sa version** (`pkgver`, `_tag`, ou au moins `pkgrel`).
   Sinon pacman voit la même version et n'installe rien.
4. **Secrets** : `GPG_PRIVATE_KEY` reste dans les secrets du dépôt. Ne l'affichez jamais, ne le
   demandez pas, ne le copiez nulle part. Un run vert ne prouve pas la signature (le workflow publie
   sans signer si le secret manque) : vérifiez avec `gpg --verify malik05.db.sig malik05.db`.
5. **Historique** : jamais de force-push sur `main`. Pour revenir en arrière, faites un nouveau
   commit, ou suivez « Roll back » dans le README.
6. Les messages de commit du paquet `m-alert` sont en français (« m-alert 3.3.4-1 »). Le reste du
   dépôt est documenté en anglais : gardez la langue de chaque fichier.
7. Pas d'identifiant de modèle d'IA dans les commits ni dans les fichiers.

## Mettre à jour `m-alert`

À faire seulement après que la Release `vX.Y.Z` de M-Alert est publiée (ou remplacée) :

```bash
C=$(git ls-remote https://github.com/malik05051/M-Alert refs/tags/vX.Y.Z | cut -f1)
URL=https://github.com/malik05051/M-Alert/archive/$C.tar.gz
curl -sfL "$URL" | sha256sum; curl -sfL "$URL" | sha256sum   # les deux doivent être identiques
```

Dans `m-alert/PKGBUILD` :

- `_commit=$C` (hash complet) ;
- `pkgver=X.Y.Z` ;
- `pkgrel=1` pour une nouvelle version, l'ancien + 1 pour un remplacement de la même version ;
- la **première** valeur de `sha256sums` (les deux autres concernent `m-alert.sh` et
  `m-alert.desktop`, à recalculer seulement si ces fichiers changent).

Le paquet construit depuis le commit, pas depuis le tag. C'est voulu : remplacer une Release de
M-Alert (tag déplacé) ne casse pas la somme, et le paquet reste le code vérifié jusqu'à la mise à
jour suivante. Ne remplacez pas `_commit` par le tag.

Commit « m-alert X.Y.Z-N », push sur `main`, puis vérifiez le run :

```bash
gh api "repos/malik05051/malik05-repo/actions/runs?per_page=3" \
  --jq '.workflow_runs[] | "\(.id) \(.name) \(.status) \(.conclusion) \(.head_sha[0:7])"'
```

Si `makepkg -s` est disponible (Arch, ou conteneur `archlinux:base-devel`), testez avant de
pousser : `cd m-alert && makepkg -s --noconfirm`. Sinon, au minimum, vérifiez la somme deux fois
comme ci-dessus.

## Workflows

| Workflow | Déclenchement | Rôle |
| --- | --- | --- |
| **Build and publish packages** (`build.yml`) | push sur `main`, manuel | Construit chaque paquet, signe, met à jour la base. Un paquet qui échoue garde sa version précédente ; les autres sont publiés |
| **Reindex the repository database** (`reindex.yml`) | manuel | Refait la base depuis tous les fichiers de la Release (après un envoi à la main ou un retour arrière) ; signe ce qui ne l'est pas |
| **Remove a package** (`remove.yml`) | manuel, entrée `package` (+ `delete_files`) | Retire un paquet de la base (et ses fichiers). Pour un paquet construit ici, supprimez aussi son dossier |

Lancement manuel : onglet **Actions** › le workflow › **Run workflow**, ou
`gh workflow run reindex.yml -R malik05051/malik05-repo`.

Le pas à pas complet pour un humain (Limine-extra, autres paquets, dépannage) est dans
[WORKFLOW_HELP.md](WORKFLOW_HELP.md). Pour M-Alert, le guide manuel en français est
`docs/GUIDE-MANUEL.md` dans le dépôt M-Alert.
