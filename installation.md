# Installer Entracte sur votre Synology

Entracte s'installe comme une application Synology, depuis le Centre de paquets. Tout se fait dans l'interface DSM, depuis votre navigateur : rien à installer sur votre ordinateur (Windows ou autre).

Comptez un quart d'heure la première fois. Ensuite, les mises à jour arrivent toutes seules.

## Ce qu'il faut

- Un Synology sous **DSM 7** (processeur Intel, AMD ou ARM 64 bits). Le modèle est reconnu automatiquement.
- Vos vidéos dans un ou plusieurs dossiers partagés du NAS.

## 1. Préparer le Centre de paquets (une seule fois)

Dans DSM, ouvrez le **Centre de paquets**, puis **Paramètres** :

![Le Centre de paquets, bouton Paramètres en haut à droite](img/01-centre-de-paquets.png)

1. Onglet **Général**, **Niveau de confiance** : « N'importe quel éditeur ». Entracte n'est pas signé par Synology.
2. Onglet **Mise à jour auto** : cochez l'installation automatique et choisissez **toutes les mises à jour** (et non « importantes uniquement »). C'est ce qui permet au NAS de se mettre à jour tout seul.
3. Onglet **Sources de paquets**, **Ajouter** :
   - Nom : `Entracte`
   - Emplacement, selon le processeur du NAS :
     - Intel ou AMD (la plupart des modèles « + » : DS220+, DS920+, DS923+…) : `https://xsyfrost.github.io/entracte/dsm/x86_64.json`
     - ARM 64 bits (DS220j, DS223, DS118…) : `https://xsyfrost.github.io/entracte/dsm/armv8.json`

   En cas de doute : **Panneau de configuration**, **Centre d'infos** : le processeur y est indiqué.

   ![L'onglet Sources de paquet](img/02-sources-de-paquet.png)

   ![La source Entracte](img/03-ajouter-la-source.png)

## 2. Installer

1. Dans le Centre de paquets, onglet **Communauté** (à gauche) : Entracte y apparaît. Cliquez sur **Installer**.

   ![Entracte dans l'onglet Communauté](img/04-communaute.png)
2. Acceptez l'avertissement « développeurs tiers ».

   ![L'avertissement développeurs tiers](img/05-avertissement.png)
3. L'écran **Accès à vos vidéos** annonce ce que DSM va faire : donner à Entracte, et à lui seul, la lecture et l'écriture sur vos dossiers partagés (la liste est affichée ; vos dossiers personnels « homes » restent fermés). La lecture sert à trouver vos films et séries, l'écriture uniquement à ranger ce que la synchronisation rapatrie. Rien à régler dans les Autorisations : cliquez sur **Suivant**, puis **Terminé**.

   ![Entracte installé](img/06-installe.png)
4. Ouvrez le **menu principal** de DSM : l'icône Entracte y est. DSM ne place jamais une application sur le bureau tout seul : faites glisser l'icône du menu jusqu'au bureau.

DSM donne lui-même à Entracte l'accès à la puce vidéo du NAS, s'il en a une.

Sans la source (installation à la main) : sur https://github.com/xsyfrost/entracte/releases, téléchargez le `.spk` de votre processeur (`x86_64` ou `armv8`), puis **Centre de paquets**, **Installation manuelle**.

## 3. Les mises à jour

Plus rien à faire : à chaque nouvelle version publiée, le NAS l'installe tout seul (en général dans la nuit), les téléphones proposent leur mise à jour à l'ouverture, et les télévisions installées depuis le NAS sont mises à jour sans rien toucher (jamais pendant qu'on regarde).

Dans Entracte, **Réglages**, **Installation**, étape **Mises à jour** : la version installée, la dernière publiée, les fichiers à télécharger (paquet du NAS, application Android) et les trois réglages ci-dessus, cochés en vert dès qu'ils sont faits.

## 4. Premier lancement

Cliquez sur l'icône Entracte.

1. **Bienvenue** : choisissez votre prénom, puis **Commencer**. C'est le profil administrateur. Les autres membres de la maison auront chacun le leur, sans mot de passe à la maison.

   ![L'écran de bienvenue](img/07-bienvenue.png)
2. **Configuration**, en trois étapes :
   - **Recherche de vos vidéos** : Entracte parcourt vos dossiers partagés (30 secondes au plus ; **Arrêter et choisir moi-même** pour aller plus vite).

     ![La recherche de vos vidéos](img/08-recherche.png)
   - **Vos catégories** : Films, Séries, Documentaires et Adulte. Vérifiez les dossiers proposés, ou **Choisir le dossier**. Documentaires et Adulte sont facultatives.
     Films et séries dans un même dossier ? Choisissez ce dossier pour **Films** et pour **Séries** : Entracte donne les épisodes (S01E02, dossiers « Saison 1 »…) aux Séries et le reste aux Films.

     ![Vos catégories](img/09-categories.png)
   - **Affiches, résumés et bandes-annonces** : suivez les étapes pour créer une clé TMDB gratuite. TMDB affiche deux valeurs : collez la **API Key** (la courte, 32 caractères) ; la longue, « API Read Access Token », fonctionne aussi. **Vérifier et enregistrer**, puis **Terminer et lancer l'analyse**.

     ![La clé TMDB](img/10-tmdb.png)
3. **Préparation de votre bibliothèque** : une barre de progression suit l'analyse des fichiers, la reconnaissance des titres et le téléchargement des affiches. Cela ne se fait qu'une fois (**Afficher sans attendre** pour passer).

   ![L'accueil, une fois la bibliothèque prête](img/11-accueil.jpg)
4. Ensuite, dans **Réglages** (rond avec votre initiale, en haut à droite) :
   - **Installation**, étape **Applications** : le QR code installe l'application sur les téléphones Android. Pour une Android TV ou une Shield, l'application **Downloader** avec l'adresse affichée, ou **Rechercher ma télévision** pour que le NAS l'installe et la tienne à jour.
   - **Installation**, étape **Mises à jour** : les trois réglages de l'étape 1 doivent être cochés en vert.

     ![L'étape Mises à jour](img/12-mises-a-jour.png)

Un dossier partagé créé après l'installation peut être signalé « pas le droit de lire » : **Panneau de configuration**, **Dossier partagé**, le dossier concerné, **Modifier**, **Autorisations**. Dans la liste en haut, choisissez **Utilisateur système interne**, puis cochez **Lecture/Écriture** pour **entracte**.

## La catégorie réservée (films pour adultes)

Elle n'apparaît jamais sur l'accueil, dans « Reprendre » ni dans la recherche, et TMDB n'est jamais interrogé pour ses fichiers. Changez son **code à 4 chiffres** (0000 au départ) dans **Réglages**.

![Le code des catégories réservées](img/14-code.png)

Chaque profil choisit, dans **Réglages**, puis **Catégories**, comment la voir :
- **Masquée** : elle n'existe pas pour ce profil.
- **Dans le menu** : avec le code à l'ouverture (profils administrateurs).
- **Discrète** : rien n'apparaît nulle part. Pour la faire apparaître : **5 appuis rapides sur le logo** Entracte (sur la télévision, 5 appuis sur OK quand le logo est sélectionné), ou un appui long sur le logo, ou le code tapé dans la recherche (site web), puis le code. Le code ne vous emmène nulle part : il ajoute seulement l'onglet de la catégorie dans la barre du haut. Pour la refermer, entrez dedans et choisissez **Masquer**. Un mauvais code ne montre rien.

  ![Les catégories dans Réglages](img/13-reglages-categories.png)

Dans cette catégorie, l'onglet **En ligne** cherche des vidéos sur les plateformes activées dans **Réglages**, **Vidéos en ligne**, toutes à la fois, avec favoris et vidéos déjà vues. Dans l'application, la lecture se fait sans publicité ni fenêtre surgissante.

![Vidéos en ligne dans Réglages](img/15-en-ligne.png)

## La synchronisation : seedbox ou FTP / SFTP

Dans **Réglages**, **Synchronisation**, **Ajouter un serveur**, choisissez le type :

![La synchronisation](img/16-synchronisation.png)

<img src="img/17-nouvelle-source.png" alt="Le formulaire d'une nouvelle source" width="420">

- **Seedbox ruTorrent (conseillé)** : l'adresse de ruTorrent (`https://…/rutorrent/`), puis les identifiants SFTP de la seedbox (ceux de ruTorrent sont souvent les mêmes). Entracte demande à ruTorrent toutes les 15 secondes où en sont les téléchargements : un torrent terminé est rapatrié **aussitôt**. Pour ne prendre que vos torrents sur une seedbox partagée, mettez-leur une **étiquette** dans ruTorrent (par exemple votre prénom) et indiquez-la dans **Étiquettes à prendre** ; le **dossier à surveiller** limite aussi ce qui est pris. Pendant un téléchargement, sa progression s'affiche dans Entracte.
- **Serveur FTP ou SFTP** : Entracte regarde chaque minute (connexion gardée ouverte) et prend un fichier une minute après sa dernière écriture.

Dans les deux cas, Entracte ne fait que lire le serveur (il n'y supprime, n'y renomme et n'y dépose jamais rien), ne rapatrie chaque vidéo qu'une fois, puis la range seule. Dans **Où ranger**, choisissez le dossier des Films, des Séries et des Documentaires. Entracte doit avoir le droit d'écrire dans ces dossiers (voir « pas le droit de lire » plus haut, et cochez Lecture/Écriture).

## Ce soir : trouver quoi regarder

L'onglet **Ce soir** (sur téléphone, l'icône en forme de lune en haut) aide à choisir un film ou une série en combinant des critères. Il faut la clé TMDB (voir le premier lancement).

1. Partez d'une **envie** enregistrée (par exemple « Soirée en amoureux ») ou d'une **ambiance** : Noël, histoire vraie, feel good, frissons, pépites méconnues, films cultes, twist final, années 80…
2. Affinez : films ou séries, **note minimale** (facultative), **genres** puis **sous-genres** (dans Fantastique : vampires, fantômes, loups-garous…), langue d'origine, et **Où** : déjà sur Entracte ou pas encore chez vous.
3. Le **Mode expert** ajoute : un acteur ou un réalisateur, des mots-clés, un studio ou une chaîne (Pixar, Ghibli, A24, Netflix, HBO…), des genres à exclure, le pays, l'époque, la durée, la popularité, l'âge conseillé, les séries terminées ou les mini-séries, et « pas encore vu par ce profil ».
4. Chaque affiche montre la note, les plateformes où le titre est disponible en France (un **+** doré signale un abonnement supplémentaire, comme une chaîne ajoutée à Prime Video), et si le titre est déjà sur Entracte. Pour les administrateurs, Entracte regarde aussi s'il est sur C411.
5. **Bande-annonce** la montre ; **Regarder** ouvre le titre s'il est déjà chez vous ; **Télécharger** ouvre la recherche C411 sur ce titre.

Pour garder une recherche, cliquez sur **+ Enregistrer cette recherche** : elle rejoint « Mes envies » de votre profil (sur téléphone, un appui long sur une envie la supprime).

## Chercher et télécharger sur C411

Entracte peut chercher un film, une série ou un documentaire sur [C411](https://c411.org/), puis l'envoyer à votre seedbox en un clic. Il vous faut un compte C411 et une seedbox déjà réglée (voir [La synchronisation](#la-synchronisation--seedbox-ou-ftp--sftp) ci-dessus).

### Étape 1 : créer votre clé C411 (une seule fois)

1. Connectez-vous à C411, puis ouvrez la page **[Intégrations](https://c411.org/user/integrations)**.
2. Dans **Label**, écrivez par exemple `Entracte NAS`.
3. Dans **Scopes**, cochez **uniquement** la case **Torznab/RSS (lecture)**. Ne cochez rien d'autre.
4. Cliquez sur **Créer une clé**, puis copiez la clé qui s'affiche.

> Gardez cette clé pour vous : elle donne accès à votre compte C411.

### Étape 2 : la donner à Entracte (une seule fois)

1. Dans Entracte, cliquez sur l'icône **Seedbox** (l'aimant, en haut à droite).
2. Cliquez sur le carré vert **C411**, à gauche de « Ajouter un torrent ».
3. Collez la clé, puis cliquez sur **Enregistrer**.

C'est fait : Entracte garde la clé sur le NAS, vous n'aurez plus à la saisir.

### Étape 3 : chercher et télécharger

1. Cliquez sur le carré **C411**, tapez un titre, puis **Rechercher**.
2. Choisissez **Films**, **Séries** ou **Documentaires**.
3. Repérez le bon fichier : les plus partagés sont en haut.
4. Cliquez sur **Télécharger**. La vidéo part sur la seedbox, puis arrive toute seule dans Entracte.

### Lire un résultat

| Ce que vous voyez | Ce que ça veut dire |
|---|---|
| **4K**, **1080p**, **720p** | La qualité de l'image. |
| **VFF** | Doublé en français de France. |
| **VFQ** | Doublé en français du Québec. |
| **VO** | La version originale est incluse. |
| **VOSTFR** | Version originale sous-titrée en français. |
| **▲ Sources** | Les personnes qui partagent le fichier : plus il y en a, plus c'est rapide. |
| **▼ Clients** | Les personnes qui le téléchargent en ce moment. |

Les boutons **Langue** et **Qualité** servent à trier la liste, par exemple pour ne garder que la VFF en 1080p.

### En cas de souci

- **« C411 refuse cette clé »** : la clé est incomplète, ou elle n'a pas la case Torznab/RSS. Recréez-en une sur la page [Intégrations](https://c411.org/user/integrations).
- **« Aucune seedbox active »** : réglez d'abord la seedbox dans **Réglages**, **Synchronisation**.
- **La recherche met quelques secondes** : c'est normal, C411 n'accepte que 15 recherches par minute.

## Regarder depuis l'extérieur

Entracte a son propre tunnel chiffré (WireGuard), intégré au serveur et à l'appli. **Aucune appli à installer, aucun compte à créer.** Il faut seulement, une fois, dire à la box de laisser passer Entracte : c'est l'ouverture d'un port.

> Cette méthode arrive avec la prochaine version d'Entracte. En attendant, Tailscale reste en place : voir plus bas « Ancienne méthode ».

### 1. Trouver l'adresse du NAS
Dans DSM, *Panneau de configuration › Réseau › Interface réseau* : l'adresse commence en général par `192.168.` (par exemple `192.168.1.20`). Entracte l'affiche aussi dans *Réglages › Accès de l'extérieur*.

### 2. Ouvrir le port sur la box
Dans l'interface de la box, rubrique **Redirection de port** (selon la box : *Gestion des ports*, *NAT/PAT*, *Port forwarding* ou *Serveur virtuel*), ajouter une règle :

| Protocole | Port externe | Adresse de destination | Port interne |
|---|---|---|---|
| **UDP** | **51820** | l'adresse du NAS | **51820** |

Sur une Freebox : *Freebox OS › Paramètres de la Freebox › Mode avancé › Gestion des ports › Ajouter une redirection*.

### 3. Si la maison a deux appareils (box + routeur Wi-Fi)
C'est le cas quand le Wi-Fi vient d'un routeur séparé (ASUS, TP-Link…) branché derrière la box. Il faut alors **deux règles**, une sur chaque appareil :
- sur le **routeur Wi-Fi** : UDP 51820 vers l'adresse du NAS ;
- sur la **box** : UDP 51820 vers l'adresse du routeur, celle qu'il affiche comme « IP WAN » sur sa page d'accueil.

Entracte repère ce cas et le signale dans *Réglages › Accès de l'extérieur*.

### 4. Dans l'appli, à la maison
Ouvrir Entracte une fois en Wi-Fi. Le téléphone s'appaire tout seul avec le NAS et retient son adresse sur Internet. Il apparaît dans *Réglages › Regarder depuis l'extérieur*.

### 5. Dehors
Ouvrir Entracte, rien d'autre : il bascule seul sur le tunnel et s'ouvre à l'empreinte (ou au code du téléphone). L'accès de l'extérieur se fait par l'appli ; un navigateur ne peut pas l'utiliser.

### Bon à savoir
- **Sécurité** : le port ouvert ne répond qu'aux appareils appairés. Pour le reste d'Internet, il n'y a rien à cet endroit.
- **Appareil perdu** : *Réglages › Regarder depuis l'extérieur*, bouton *Retirer*. Il ne peut plus se connecter.
- **Si l'adresse de la box change** (rare, et jamais avec une adresse fixe) : l'appli le dit dehors. Il suffit de l'ouvrir une fois en Wi-Fi à la maison pour qu'elle reprenne la nouvelle adresse.

### Ancienne méthode (Tailscale), jusqu'à la prochaine version
1. Compte gratuit sur [tailscale.com](https://login.tailscale.com/start).
2. Sur le NAS : *Centre de paquets › Tailscale › Installer*, se connecter, puis tâche **root** au **Démarrage** dans le *Planificateur de tâches* avec ce script :
   ```
   /var/packages/Tailscale/target/bin/tailscale configure-host; synosystemctl restart pkgctl-Tailscale.service
   ```
3. Appli **Tailscale** sur chaque téléphone, même compte ; ouvrir Entracte une fois en Wi-Fi ; dehors, activer Tailscale puis ouvrir Entracte.

Une fois la nouvelle version installée, Tailscale peut être désinstallé du NAS et des téléphones.

## En cas de souci

- **« C411 refuse cette clé »** : la clé est incomplète, ou elle n'a pas la case Torznab/RSS. Recréez-en une sur la page [Intégrations](https://c411.org/user/integrations).
- **« Aucune seedbox active »** : réglez d'abord la seedbox dans **Réglages**, **Synchronisation**.
- **La recherche met quelques secondes** : c'est normal, C411 n'accepte que 15 recherches par minute.

## Regarder depuis l'extérieur (Tailscale)

Entracte n'est jamais ouvert directement sur Internet. Pour regarder hors de la maison (vacances, 4G), téléphones et tablettes passent par **Tailscale**, un réseau privé chiffré (WireGuard). Il est gratuit jusqu'à 100 appareils et n'ouvre aucun port sur la box : vu d'Internet, il n'y a rien à attaquer. Il fonctionne quel que soit le routeur ou la box.

1. **Créer un compte gratuit** sur [tailscale.com](https://login.tailscale.com/start), avec un compte Google, Microsoft, Apple ou GitHub. C'est la seule inscription.
2. **Sur le NAS** : *Centre de paquets*, chercher **Tailscale**, *Installer*, *Ouvrir*, puis se connecter avec ce compte.
3. **Passer Tailscale en mode TUN** (une seule fois) : *Panneau de configuration › Planificateur de tâches › Créer › Tâche déclenchée › Script défini par l'utilisateur*. Utilisateur **root**, événement **Démarrage**, et ce script :
   ```
   /var/packages/Tailscale/target/bin/tailscale configure-host; synosystemctl restart pkgctl-Tailscale.service
   ```
   Enregistrer, puis clic droit sur la tâche, *Exécuter*.
4. **Sur chaque téléphone ou tablette** : installer l'appli **Tailscale** (Android, iOS) et se connecter avec le même compte.
5. **Dans Entracte, à la maison** : ouvrir l'appli une fois en Wi-Fi. Elle retient toute seule l'adresse Tailscale du NAS, et le téléphone devient un appareil autorisé (liste dans *Réglages › Regarder depuis l'extérieur*).
6. **Dehors** : activer Tailscale et ouvrir Entracte. Il bascule seul sur l'adresse Tailscale et s'ouvre à l'empreinte (ou au code du téléphone), sans prénom ni mot de passe. Dans un navigateur, utiliser l'adresse Tailscale affichée dans *Réglages › Accès de l'extérieur* (du type `http://100.x.y.z:8420`), avec le prénom et un mot de passe choisi à la maison dans *Réglages › Regarder depuis l'extérieur*.

Un appareil perdu se retire dans *Réglages › Regarder depuis l'extérieur* (bouton *Retirer*), et peut aussi être supprimé dans la console Tailscale (*Machines*). Pour donner accès à un proche, partager le NAS depuis la console (*Machines › le NAS › Share*) : il garde son propre compte Tailscale. La même procédure est rappelée dans Entracte, *Réglages › Accès de l'extérieur*.

## En cas de souci

- **Entracte ne démarre pas** : Centre de paquets, Entracte, **Journal**. Envoyez ce qui s'affiche à la personne qui vous a installé Entracte.
- **Pas d'affiches** : vérifiez la clé TMDB dans l'assistant.
- **La vidéo saccade dans le navigateur** : utilisez l'application Android, qui lit tous les formats sans conversion.
