# Objectif Prix

Application de suivi des prix et de l’épargne, disponible sur **Linux** et **iPhone**. Le dépôt contient les deux versions et leurs compilations automatisées.

## Télécharger

- **Linux (AppImage x86_64)** : [dernière version](https://github.com/Flofloytbzz2/budget-logiciel/releases/tag/pc-latest). Télécharge `ObjectifPrix-x86_64.AppImage`, autorise son exécution dans les propriétés du fichier, puis lance-le.
- **iPhone (IPA)** : ouvre la dernière exécution réussie de [Construire l’IPA](https://github.com/Flofloytbzz2/budget-logiciel/actions/workflows/build.yml) et télécharge l’artefact `ObjectifPrix-ipa`. L’installation nécessite un outil de signature comme AltStore.

## Versions

| Dossier ou fichier | Contenu |
| --- | --- |
| [`linux/`](linux/) | Application Linux en Python/Tkinter et workflow de création de l’AppImage |
| [`ObjectifPrix/`](ObjectifPrix/) | Application iOS en SwiftUI |
| [`.github/workflows/appimage.yml`](.github/workflows/appimage.yml) | Compilation Linux et publication de l’AppImage dans Releases |
| [`.github/workflows/build.yml`](.github/workflows/build.yml) | Compilation iOS et artefact IPA |
| [`project.yml`](project.yml) | Configuration XcodeGen pour générer le projet iOS |
| [`LISEZ-MOI.md`](LISEZ-MOI.md) | Guide détaillé, synchronisation et sauvegardes |
| [`objectif_prix_update.py`](objectif_prix_update.py) | Ancienne version Linux autonome, conservée pour compatibilité |
| [`ObjectifPrixiOS.zip`](ObjectifPrixiOS.zip) | Archive iOS conservée telle quelle |

## Fonctionnalités

- Plusieurs objectifs d’achat, avec suivi du prix et de la progression de l’épargne.
- Historique des prix et des mouvements d’épargne.
- Recherche, filtres et réglages d’apparence sur Linux.
- Synchronisation iPhone/Linux via un gist privé GitHub, configurée depuis l’onglet **Compte**.
- Sauvegarde locale et exports sur Linux.

Les détails d’installation, de synchronisation et de récupération des données sont dans le [guide](LISEZ-MOI.md).

## Compilation

Les workflows démarrent automatiquement après une modification du code :

- Linux : les changements dans `linux/` lancent [AppImage Linux](.github/workflows/appimage.yml). L’AppImage est publiée dans la release `pc-latest`.
- iOS : les changements du dépôt lancent [Construire l’IPA](.github/workflows/build.yml). Le fichier IPA est fourni comme artefact téléchargeable.

Pour lancer une compilation manuellement, ouvre **Actions**, sélectionne le workflow souhaité et clique sur **Run workflow**.
