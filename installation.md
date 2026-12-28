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
3. L'écran **Accès à vos vidéos** rappelle qu'Entracte s'installe sans aucun accès à vos dossiers partagés. Cliquez sur **Suivant**, puis **Terminé**.

   ![Entracte installé](img/06-installe.png)
4. Ouvrez le **menu principal** de DSM : l'icône Entracte y est. DSM ne place jamais une application sur le bureau tout seul : faites glisser l'icône du menu jusqu'au bureau.

5. Ouvrez à Entracte le dossier de vos vidéos, et seulement celui-là : **Panneau de configuration**, **Dossier partagé**, le dossier concerné, **Modifier**, **Autorisations**. Dans la liste en haut, choisissez **Utilisateur système interne**, puis cochez **Lecture/Écriture** pour **entracte**. L'écriture sert à ranger les téléchargements ; pour seulement regarder, **Lecture seule** suffit.

Installé avant la 1.2.54 ? Entracte avait reçu l'accès à tous vos dossiers partagés, et la mise à jour ne le retire pas. Au même endroit, décochez **entracte** sur les dossiers qui ne contiennent pas de vidéos.

DSM donne lui-même à Entracte l'accès à la puce vidéo du NAS, s'il en a une.

Sans la source (installation à la main) : sur https://github.com/xsyfrost/entracte/releases, téléchargez le `.spk` de votre processeur (`x86_64` ou `armv8`), puis **Centre de paquets**, **Installation manuelle**.

## 3. Les mises à jour

Plus rien à faire. Dès que vous ouvrez Entracte (site, téléphone ou télévision), et sinon toutes les heures, le NAS regarde s'il existe une nouvelle version, la télécharge et l'installe tout seul, jamais pendant une lecture ou une copie. Le Centre de paquets sert de secours et peut afficher un numéro plus ancien : le bon est dans **Réglages**, **5. Mises à jour**, où l'on peut aussi couper cette mise à jour automatique. Les téléphones proposent leur mise à jour à l'ouverture, et les télévisions installées depuis le NAS sont mises à jour sans rien toucher (jamais pendant qu'on regarde).

Dans Entracte, **Réglages**, onglet **Système**, bloc **Mises à jour** : la version installée, la dernière publiée, les fichiers à télécharger (paquet du NAS, application Android) et, sous **Par le Centre de paquets de DSM, en secours**, les trois réglages ci-dessus, cochés en vert dès qu'ils sont faits.

## 4. Premier lancement

Cliquez sur l'icône Entracte.

1. **Bienvenue** : choisissez votre prénom, puis **Commencer**. C'est le profil administrateur. Les autres membres de la maison auront chacun le leur, sans mot de passe à la maison.

   ![L'écran de bienvenue](img/07-bienvenue.png)
2. **Configuration**, en trois étapes :
   - **Recherche de vos vidéos** : Entracte parcourt les dossiers partagés que vous lui avez ouverts (30 secondes au plus ; **Arrêter et choisir moi-même** pour aller plus vite).

     ![La recherche de vos vidéos](img/08-recherche.png)
   - **Vos catégories** : Films, Séries, Documentaires et Adulte. Vérifiez les dossiers proposés, ou **Choisir le dossier**. Documentaires et Adulte sont facultatives.
     Films et séries dans un même dossier ? Choisissez ce dossier pour **Films** et pour **Séries** : Entracte donne les épisodes (S01E02, dossiers « Saison 1 »…) aux Séries et le reste aux Films.

     ![Vos catégories](img/09-categories.png)
   - **Affiches, résumés et bandes-annonces** : suivez les étapes pour créer une clé TMDB gratuite. TMDB affiche deux valeurs : collez la **API Key** (la courte, 32 caractères) ; la longue, « API Read Access Token », fonctionne aussi. **Vérifier et enregistrer**, puis **Terminer et lancer l'analyse**.

     ![La clé TMDB](img/10-tmdb.png)
3. **Préparation de votre bibliothèque** : une barre de progression suit l'analyse des fichiers, la reconnaissance des titres et le téléchargement des affiches. Cela ne se fait qu'une fois (**Afficher sans attendre** pour passer).

   ![L'accueil, une fois la bibliothèque prête](img/11-accueil.jpg)
4. Ensuite, dans **Réglages** (rond avec votre initiale, en haut à droite) :
   - Onglet **Système**, bloc **Applications**, **Installer l'application sur un appareil** : le QR code installe l'application sur les téléphones Android. Pour une Android TV ou une Shield, l'application **Downloader** avec l'adresse affichée, ou **Rechercher ma télévision** pour que le NAS l'installe et la tienne à jour.
   - Onglet **Système**, bloc **Mises à jour**, **Par le Centre de paquets de DSM, en secours** : les trois réglages de l'étape 1 doivent être cochés en vert.

     ![L'étape Mises à jour](img/12-mises-a-jour.png)

Un dossier partagé marqué « Accès à donner » : ouvrez-le à Entracte dans DSM, comme à l'étape 5 de l'installation.

Ajouter un dossier : **Réglages**, onglet **Dossiers et utilisateurs**, **Ajouter un dossier**. Choisissez-le, et Entracte devine son contenu, son nom et son picto ; tout se règle dans la même fenêtre, personnes comprises. Le nom du dossier ne sert que dans les Réglages et pour ranger les téléchargements : à l'affichage, il n'y a qu'un seul **Films**, une seule **Séries**, et chacun y trouve les dossiers auxquels il a droit.

Les mêmes réglages sont dans l'application, sur téléphone et sur télévision : touchez votre visage en haut à droite, puis **Réglages**.

Pour accélérer ou ralentir une vidéo : pendant la lecture, le bouton **Vitesse** (de 0,5× à 2×, par pas de 0,05). Votre choix est gardé pour les vidéos suivantes, sur tous vos appareils.

Pour changer un dossier d'emplacement : **Réglages**, onglet **Dossiers et utilisateurs**, le crayon du dossier, **Changer**, puis **Enregistrer**. Les vidéos retrouvées au nouvel endroit gardent leur fiche et l'avancement de chacun.

## La catégorie réservée (films pour adultes)

Elle n'apparaît jamais sur l'accueil, dans « Reprendre » ni dans la recherche, et TMDB n'est jamais interrogé pour ses fichiers. Changez son **code à 4 chiffres** (0000 au départ) dans **Réglages**, onglet **Dossiers et utilisateurs**.

![Le code des catégories réservées](img/14-code.png)

Chaque profil choisit, dans **Réglages**, onglet **Mon profil**, bloc **Mon menu**, comment la voir :
- **Masquée** : elle n'existe pas pour ce profil.
- **Dans le menu** : avec le code à l'ouverture (profils administrateurs).
- **Discrète** : rien n'apparaît nulle part. Pour la faire apparaître : **5 appuis rapides sur le logo** Entracte (sur la télévision, 5 appuis sur OK quand le logo est sélectionné), ou un appui long sur le logo, ou le code tapé dans la recherche (site web), puis le code. Le code ne vous emmène nulle part : il ajoute seulement l'onglet de la catégorie dans la barre du haut. Pour la refermer, entrez dedans et choisissez **Masquer**. Un mauvais code ne montre rien.

  ![Les catégories dans Réglages](img/13-reglages-categories.png)

Dans cette catégorie, l'onglet **En ligne** cherche des vidéos sur les plateformes activées dans **Réglages**, onglet **APIs**, bloc **Vidéos en ligne**, toutes à la fois, avec favoris et vidéos déjà vues. Dans l'application, la lecture se fait sans publicité ni fenêtre surgissante.

![Vidéos en ligne dans Réglages](img/15-en-ligne.png)

## Votre seedbox

Dans **Réglages**, onglet **APIs**, bloc **Seedbox**, cliquez sur **Relier ma seedbox**, puis sur **Connecter ma seedbox** :

<img src="img/17-nouvelle-source.png" alt="Les trois champs de la seedbox" width="420">

1. **Adresse de ruTorrent** : copiez celle de votre navigateur (`https://…/rutorrent/`).
2. **Identifiant** et **mot de passe** : les mêmes que pour ouvrir ruTorrent.
3. Cliquez sur **Tester la connexion**. Entracte se connecte, lit la liste des torrents et essaie de copier un morceau d'un vrai film. Si une étape échoue, il dit laquelle et quoi corriger.
4. Choisissez votre **étiquette** (votre prénom, par exemple), ou **Tous** si vous êtes seul sur la seedbox, puis **Enregistrer**.

Aucun réglage FTP n'est nécessaire : les films passent par ruTorrent. Si votre hébergeur ne le permet pas, Entracte cherche seul un accès FTP ou SFTP, et ne vous demande l'adresse et le port que s'il ne trouve rien. Rien n'est enregistré tant que le test n'a pas réussi. Pour copier un simple dossier FTP, cliquez sur **J'ai un simple serveur FTP**.

![La seedbox connectée](img/16-synchronisation.png)

La connexion est vérifiée à chaque ouverture des réglages. Le bouton **Modifier** refait le même test.

**Rien ne se copie tout seul.** Entracte ne prend que ce que vous choisissez dans la page **Seedbox**, ou le torrent que vous envoyez depuis Entracte : il est copié sur le NAS dès qu'il est fini, puis rangé. Vos torrents restent en partage sur la seedbox. Dans **Où ranger**, choisissez le dossier des Films, des Séries et des Documentaires.

Dans la bande **En cours**, la flèche **↻** relance un téléchargement et la **croix** l'arrête et le retire, même en cours. Rien n'est supprimé sur la seedbox.

## Ce soir : trouver quoi regarder

L'onglet **Ce soir** (sur téléphone, l'icône en forme de lune en haut) aide à choisir un film ou une série en combinant des critères. Il faut la clé TMDB (voir le premier lancement).

1. Partez d'une **envie** enregistrée (par exemple « Soirée en amoureux ») ou d'une **ambiance** : Noël, histoire vraie, feel good, frissons, pépites méconnues, films cultes, twist final, années 80…
2. Affinez : films ou séries, **note minimale** (facultative), **genres** puis **sous-genres** (dans Fantastique : vampires, fantômes, loups-garous…), langue d'origine, et **Où** : déjà sur Entracte ou pas encore chez vous.
3. Le **Mode expert** ajoute : un acteur ou un réalisateur, des mots-clés, un studio ou une chaîne (Pixar, Ghibli, A24, Netflix, HBO…), des genres à exclure, le pays, l'époque, la durée, la popularité, l'âge conseillé, les séries terminées ou les mini-séries, et « pas encore vu par ce profil ».
4. Chaque affiche montre la note, les plateformes où le titre est disponible en France (un **+** doré signale un abonnement supplémentaire, comme une chaîne ajoutée à Prime Video), et si le titre est déjà sur Entracte. Pour les administrateurs, Entracte regarde aussi s'il est sur C411.
5. **Bande-annonce** la montre ; **Regarder** ouvre le titre s'il est déjà chez vous ; **Télécharger** ouvre la recherche C411 sur ce titre.

Pour garder une recherche, cliquez sur **+ Enregistrer cette recherche** : elle rejoint « Mes envies » de votre profil (sur téléphone, un appui long sur une envie la supprime).

## Chercher et télécharger sur C411

Entracte peut chercher un film, une série ou un documentaire sur [C411](https://c411.org/), puis l'envoyer à votre seedbox en un clic. Il vous faut un compte C411 et une seedbox déjà réglée (voir [Votre seedbox](#votre-seedbox) ci-dessus).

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
- **« C411 injoignable »**, avec « certificate is valid for synology, not c411.org » ou « le DNS de ce NAS envoie c411.org vers une autre machine » : la clé n'est pas en cause. Le DNS utilisé par le NAS (souvent celui du fournisseur d'accès) n'indique pas la bonne adresse pour C411. Pour le changer :
  1. Dans DSM, ouvrez **Panneau de configuration**, **Réseau**, onglet **Général**.
  2. Notez les serveurs DNS actuels, pour pouvoir y revenir.
  3. Cochez **Configurer manuellement le serveur DNS**, puis mettez `1.1.1.1` en DNS préféré et `8.8.8.8` en DNS alternatif.
  4. Cliquez sur **Appliquer**.
  5. Dans le **Centre de paquets**, arrêtez Entracte, démarrez-le, puis enregistrez de nouveau la clé.

  Si l'erreur revient, regardez si un DNS est donné en IPv6 (**Réseau**, **Interface réseau**), ou si un filtre comme AdGuard, Pi-hole ou DNS Server bloque `c411.org`.
- **Un téléchargement reste sur « Vers le NAS, 0 % »** : ouvrez **Réglages**, onglet **APIs**, bloc **Seedbox**, et cliquez sur **Tester** : Entracte dit ce qui ne va pas. Relancez ensuite le téléchargement avec la flèche ronde **↻** à côté de lui, dans la page Seedbox. La **croix** le retire de la liste, sans rien supprimer sur la seedbox.
- **« C411 bloque la connexion de ce NAS »** : C411 refuse la connexion avant même de regarder la clé. Réessayez plus tard.
- **« Aucune seedbox »** : réglez d'abord la seedbox dans **Réglages**, onglet **APIs**, bloc **Seedbox**.
- **La recherche met quelques secondes** : c'est normal, C411 n'accepte que 15 recherches par minute.

## Relier MyEpisodes

Facultatif. Si vous suivez vos séries sur [MyEpisodes](https://www.myepisodes.com/), Entracte garde les deux d'accord : un épisode vu dans Entracte est coché sur MyEpisodes, et un épisode coché là-bas devient vu ici. Les personnes externes (invités) ne sont jamais concernées.

L'administrateur choisit pour tout le NAS, dans **Réglages**, onglet **APIs**, bloc **MyEpisodes** :

- **Un compte par personne** (au départ) : chacun relie le sien, s'il le veut, et garde ses propres épisodes vus.
- **Un compte pour la maison** : une seule clé, donnée par l'administrateur. Un épisode vu par l'un est vu pour toute la maison, y compris ce qui a été vu avant. Les épisodes ainsi réunis le restent, même si vous revenez plus tard à un compte par personne.

1. Connectez-vous à MyEpisodes, puis ouvrez la page des **[clés d'API](https://www.myepisodes.com/account/apikeys/)**.
2. Créez une clé avec les droits **read et write** (lecture et écriture). Avec la lecture seule, Entracte refuse la clé : il ne pourrait pas cocher vos épisodes.
3. Copiez la clé : elle commence par `myeps_`.
4. Dans Entracte, ouvrez **Réglages**, onglet **APIs**, bloc **MyEpisodes**, **Relier mon compte** (ou **Mon profil** pour un profil non administrateur), collez la clé et cliquez sur **Vérifier et enregistrer**.

Au départ, les deux historiques sont réunis : un épisode vu d'un côté devient vu des deux, et rien n'est décoché. Ensuite, ce que vous regardez dans Entracte part en quelques secondes, et ce que vous cochez sur MyEpisodes arrive en 15 minutes au plus. **Vérifier maintenant** évite d'attendre.

> Gardez cette clé pour vous : elle permet de modifier votre compte MyEpisodes. Elle reste sur le NAS. **Débrancher** arrête la synchronisation sans rien effacer, ni ici ni là-bas.

- **« MyEpisodes refuse la clé »** : elle est incomplète ou a été supprimée. Créez-en une autre.
- **« Cette clé ne permet que la lecture »** : créez-en une avec **read et write**.
- **Séries non trouvées** : la liste est affichée dans le bloc. Elles restent suivies dans Entracte seulement.

## Regarder depuis l'extérieur

Entracte a son propre tunnel chiffré (WireGuard), intégré au serveur et à l'appli. **Aucune appli à installer, aucun compte à créer.** Il faut seulement, une fois, dire à la box de laisser passer Entracte : c'est l'ouverture d'un port.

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
Ouvrir Entracte une fois en Wi-Fi. Le téléphone s'appaire tout seul avec le NAS et retient son adresse sur Internet. Il apparaît dans *Réglages › Partages*.

### 5. Dehors
Ouvrir Entracte, rien d'autre : il bascule seul sur le tunnel et s'ouvre à l'empreinte (ou au code du téléphone). L'accès de l'extérieur se fait par l'appli ; un navigateur ne peut pas l'utiliser.

### Bon à savoir
- **Sécurité** : le port ouvert ne répond qu'aux appareils appairés. Pour le reste d'Internet, il n'y a rien à cet endroit.
- **Appareil perdu** : *Réglages › Partages*, bouton *Retirer*. Il ne peut plus se connecter.
- **Tout couper** : *Réglages › Partages*, interrupteur *Accès extérieur*, depuis la maison. Rien n'est effacé : rallumé, tout remarche comme avant.
- **Si l'adresse de la box change** (rare, et jamais avec une adresse fixe) : l'appli le dit dehors. Il suffit de l'ouvrir une fois en Wi-Fi à la maison pour qu'elle reprenne la nouvelle adresse.

## En cas de souci

- **Pour demander de l'aide** : **Réglages**, onglet **Système**, **Copier le rapport**, puis collez-le dans un message. Les mots de passe et les clés sont masqués.
- **Un film ajouté ou supprimé à la main n'est pas à jour** : cliquez sur la flèche ronde en haut de la page. Entracte vérifie aussi ses dossiers à chaque page affichée.
- **Entracte ne démarre pas** : Centre de paquets, Entracte, **Journal**. Envoyez ce qui s'affiche à la personne qui vous a installé Entracte.
- **Pas d'affiches** : vérifiez la clé TMDB dans l'assistant.
- **La vidéo saccade dans le navigateur** : utilisez l'application Android, qui lit tous les formats sans conversion.
