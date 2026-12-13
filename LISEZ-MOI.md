# Objectif Prix pour iPhone

Appli SwiftUI (iOS 16 ou plus). Mêmes fonctions que la version Linux : plusieurs objectifs, prix relevé sur idealo, graphique, épargne avec ajout/retrait et historique, alerte de baisse de prix, date d'achat estimée, et un onglet **Compte** pour synchroniser avec ton PC.

Tu n'as pas de Mac : GitHub compile l'appli pour toi et te donne le fichier `.ipa`.

## 1. Compiler l'.ipa avec GitHub (gratuit)

1. Envoie le contenu du dossier dans ton dépôt GitHub (voir « Mettre à jour » plus bas si c'est déjà fait).
2. Onglet **Actions** : la compilation démarre toute seule (5 à 10 minutes).
3. Quand la pastille est verte, ouvre l'exécution et télécharge **ObjectifPrix-ipa** en bas de page. C'est un zip qui contient `ObjectifPrix.ipa`.

Si la compilation échoue (croix rouge) : ouvre le job `build`, cherche `error:` dans « Search logs » et envoie-moi les lignes.

## 2. Mettre à jour le code iOS

Le code iOS est dans le dossier [`ObjectifPrix/`](ObjectifPrix/). Pour modifier l’application, remplace ou ajoute les fichiers Swift concernés dans ce dossier puis enregistre les changements sur GitHub. Le workflow **Construire l’IPA** démarre automatiquement ; télécharge son artefact `ObjectifPrix-ipa` et installe le nouvel IPA avec AltStore.

## 3. Synchroniser iPhone et PC (onglet Compte)

Il faut faire ça une seule fois sur chaque appareil :

1. Onglet **Compte** (iPhone) ou « Compte » en bas de la barre latérale (PC).
2. Touche « Créer mon jeton GitHub » : GitHub ouvre la page de création d'un jeton déjà réglé sur la permission « gist ».
3. Choisis une durée d’expiration adaptée, puis « Generate token » tout en bas. Le jeton donne accès à tes gists : garde-le privé et renouvelle-le quand il expire.
4. Copie le jeton (il commence par `ghp_`), colle-le dans l'appli et touche « Se connecter ».

Utilise le même compte GitHub sur les deux appareils : le premier crée le fichier en ligne, le second le retrouve tout seul.

- La synchro se fait à l'ouverture de l'appli, quelques secondes après chaque modification, et toutes les 10 minutes sur PC.
- Si tu modifies le même objectif sur les deux appareils en même temps, la modification la plus récente gagne.
- Les données sont dans un « gist secret » de ton compte GitHub : pas listé publiquement, mais lisible par quiconque aurait son lien. Il ne contient que les noms, prix et montants.
- Le jeton est dans le trousseau de l'iPhone, et dans un fichier réservé à toi (`~/.config/objectif-prix/account.json`) sur PC.

## 4. Bon à savoir

- Le prix est relevé à chaque ouverture de l'appli si le dernier relevé date de plus de 24 h. En arrière-plan, iOS décide seul de l'heure : ce n'est pas garanti tous les jours.
- Si idealo bloque la lecture, utilise « Prix manuel » (menu ⋯ d'un objectif).
- Autorise les notifications au premier lancement pour recevoir les alertes de baisse.

## 5. Version Linux

Le tableau de bord affiche maintenant les chiffres clés de tous tes objectifs. Dans la barre latérale, recherche un produit par son nom ou son lien, puis filtre les objectifs en cours ou déjà atteints. Raccourcis : `Ctrl+F` pour chercher, `Ctrl+N` pour créer un objectif, `Ctrl+R` pour actualiser son prix.

Dans **Réglages**, tu peux exporter une sauvegarde complète en JSON, la restaurer ou exporter tes objectifs en CSV pour les ouvrir dans un tableur. Avant chaque enregistrement, l'application conserve aussi la version précédente dans `~/.config/objectif-prix/data.json.bak` et tente de la récupérer si le fichier principal est illisible.


Pour retrouver les fichiers du projet et accéder rapidement aux téléchargements, commence par le [README du dépôt](README.md).
