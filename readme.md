# BACKROOMS le jeu online tavu

Jeu d'horreur et d'exploration 3D à la première personne, directement jouable dans un navigateur
c jouable sur PC et tel
ya plusieurs levels inspirés des Backrooms et du dreamcore

Le projet est fourni sous la forme d'un **fichier HTML autonome** : le code du jeu, les styles, le moteur 3D et les bibliothèques nécessaires sont intégrés dans le document.

le code change h24 donc la description du jeu est souvent imprécise !!!! je surexploite Perplexity pour corriger ses bugs


## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Les 17 niveaux](#les-17-niveaux)
- [Personnages](#personnages)
- [Modes de jeu](#modes-de-jeu)
- [Installation et lancement](#installation-et-lancement)
- [Commandes](#commandes)
- [Déroulement d'un niveau](#déroulement-dun-niveau)
- [Options graphiques et audio](#options-graphiques-et-audio)
- [Sauvegarde](#sauvegarde)
- [Multijoueur et réseau](#multijoueur-et-réseau)
- [Dépannage](#dépannage)
- [Technologies](#technologies)
- [Licence](#licence)

## Fonctionnalités

- Exploration 3D à la première personne dans **17 niveaux** aux ambiances différentes : bureaux, entrepôts, hôtels, galeries, grottes, banlieue et Poolrooms.
- Présence d'entités hostiles. Le bruit produit par les déplacements peut attirer leur attention : courir n'est donc pas toujours la meilleure solution.
- Lampe torche avec batterie limitée, endurance, course et déplacement accroupi.
- Objets à récupérer, notes à lire, journal consultable et terminaux à déverrouiller.
- Énigmes variées : codes, devinettes, calculs, conversions binaires, Morse, chiffres romains, substitutions et acrostiches.
- Plaques à pression, dont certaines nécessitent la coopération de deux joueurs en multijoueur.
- Éléments interactifs dans certains niveaux, notamment des canards et des toboggans aquatiques.
- Carte du niveau, indicateurs de mission, jauges et messages contextuels.
- Dialogues et séquences narratives dans le mode histoire.
- Ambiances et effets sonores générés avec l'API audio du navigateur.
- Effets visuels configurables : VHS, grain, caméra embarquée (*bodycam*), halo lumineux, aberration chromatique, bandes cinéma, secousses et vignettage.
- Prise en charge des commandes tactiles sur mobile.
- Téléchargement du jeu depuis le menu pour conserver une copie HTML jouable hors ligne en solo.

## Les 17 niveaux

| Ordre | Niveau | Nom / ambiance |
|---:|---|---|
| 1 | LEVEL 0 | Le Hall (*The Lobby*) |
| 2 | LEVEL 0.2 | Les Collines (*Dreamcore*) |
| 3 | LEVEL 1 | Zone Habitable (*Habitable Zone*) |
| 4 | LEVEL 2 | Pipe Dreams |
| 5 | LEVEL 3 | Station Électrique |
| 6 | LEVEL 4 | Bureaux Abandonnés |
| 7 | LEVEL 5 | Hôtel de la Terreur |
| 8 | LEVEL 6 | Lights Out — Panne Totale |
| 9 | LEVEL 7 | Poolrooms — Sublimity |
| 10 | LEVEL 8 | Poolrooms Sombres (*37.2*) |
| 11 | LEVEL 9 | Réseau de Grottes (*Cave System*) |
| 12 | LEVEL 10 | Banlieue Obscure (*Darkened Suburbs*) |
| 13 | LEVEL 11 | Parc Aquatique (*Water World*) |
| 14 | LEVEL 12 | Terminal Désert (*Desolate Terminal*) |
| 15 | LEVEL 13 | Centre Commercial Mort (*Dead Mall*) |
| 16 | LEVEL 14 | Le Grand Bain (*The Deep End*) |
| 17 | LEVEL ! | La Sortie |

Chaque niveau possède sa propre ambiance, sa configuration, ses objectifs et ses dangers. Le nombre et la nature des objets à récupérer varient selon le niveau.

## Personnages

Quatre personnages sont disponibles. Chacun possède une capacité particulière :

| Personnage | Rôle | Particularité |
|---|---|---|
| **Léa** | Journaliste | Endurance augmentée de 30 %. |
| **Marc** | Maître-nageur | Nage sans ralentissement lié à l'eau. |
| **Inès** | Ingénieure | Repère les objets proches sur la carte grâce à son radar. |
| **Sam** | Urgentiste | Produit 40 % de bruit en moins avec ses pas. |

Le personnage se choisit depuis le menu principal, avant de lancer une partie.

## Modes de jeu

### Mode histoire

Parcourez les niveaux dans l'ordre et découvrez les dialogues, les événements et les éléments narratifs. Une progression locale permet de reprendre à partir du dernier niveau atteint.

### Partie libre

Choisissez directement le niveau de départ dans le menu. Ce mode permet d'explorer les environnements sans suivre la progression scénarisée.

### Multijoueur

Jouez en coopération avec **2 à 4 joueurs** :

1. Un joueur crée une salle et obtient un code.
2. Les autres joueurs saisissent ce code pour rejoindre la salle.
3. L'hôte choisit le mode histoire ou la partie libre, puis lance la partie depuis le salon.

Le salon dispose d'une liste des joueurs et d'un chat. Un chat d'équipe et des appels rapides sont également disponibles pendant la partie. Certaines plaques à pression demandent à deux joueurs d'agir simultanément.

> Le multijoueur nécessite une connexion Internet. Le mode solo peut être lancé depuis le fichier HTML local.

## Installation et lancement

### Méthode simple : ouvrir le fichier

Aucune installation ni compilation n'est nécessaire.

1. Récupérez le fichier HTML du jeu.
2. Ouvrez-le avec un navigateur récent compatible WebGL.
3. Saisissez un nom si vous le souhaitez.
4. Sélectionnez un personnage, puis choisissez **Mode histoire** ou **Partie libre**.

Le jeu peut également être hébergé sur un site statique. Pour un hébergement classique (par exemple GitHub Pages), il est pratique de placer le fichier à la racine du dépôt et de le nommer `index.html`.

### Télécharger une copie hors ligne

Le menu principal contient un bouton **Télécharger le jeu**. Il crée une copie du document HTML. Cette copie peut être ouverte plus tard dans un navigateur, sans hébergement web, pour jouer en solo.

Le multijoueur, lui, reste dépendant d'Internet et des services de connexion utilisés par PeerJS.

## Commandes

### Ordinateur

| Action | Commande |
|---|---|
| Avancer / reculer | `Z` / `S` ou `W` / `S` |
| Aller à gauche / à droite | `Q` / `D` ou `A` / `D` |
| Déplacements alternatifs | Touches fléchées |
| Regarder autour de soi | Souris |
| Courir | `Maj` (`Shift`) |
| S'accroupir | `C` ou `Ctrl gauche` |
| Interagir / ramasser / utiliser | `E` |
| Allumer ou éteindre la lampe | `F` |
| Ouvrir le journal | `J` |
| Ouvrir le chat | `T` ou `Entrée` |
| Envoyer un appel rapide | `V` |
| Mettre en pause | `Échap` |

Sur ordinateur, cliquez dans la zone de jeu pour reprendre le contrôle de la souris après l'avoir libérée.

### Téléphone et tablette

Le jeu détecte les appareils tactiles et affiche des commandes adaptées :

- **Zone gauche / joystick** : déplacement ; poussez le joystick au maximum pour courir.
- **Zone droite** : orienter la caméra.
- **E** : interagir.
- **LAMPE** : activer ou désactiver la lampe.
- **ACCROUPI** : s'accroupir.
- **J** : journal.
- **CHAT** : ouvrir le chat.
- **CARTE** : agrandir ou réduire la carte.
- **Bouton pause** : ouvrir les réglages et reprendre la partie.

Le **mode paysage** est recommandé sur téléphone ; le jeu affiche un rappel lorsque l'appareil est en mode portrait.

## Déroulement d'un niveau

Les objectifs précis changent d'un niveau à l'autre, mais le principe général est le suivant :

1. **Explorer** les salles et repérer les chemins, les notes et les points d'intérêt sur la carte.
2. **Récupérer** la quantité d'objets demandée par l'objectif du niveau.
3. **Lire les notes** : certaines contiennent des indices indispensables pour résoudre les énigmes.
4. **Activer les plaques à pression** pour alimenter le mécanisme de sortie. En coopération, certaines plaques doivent être maintenues par deux joueurs.
5. **Atteindre le terminal** et résoudre les différentes étapes de l'énigme pour déverrouiller la porte.
6. **Éviter l'entité** et rejoindre la sortie.

La lampe peut aider à voir dans les zones sombres, mais sa batterie est limitée. La course consomme de l'endurance et peut augmenter le bruit : adaptez votre déplacement à la situation.

## Options graphiques et audio

Le menu principal permet de choisir un niveau de qualité : **Mobile (auto), Basse, Moyenne, Haute ou Ultra**. Le réglage peut aussi être modifié depuis le menu pause.

Depuis ce même menu, les effets suivants peuvent être activés ou désactivés individuellement :

- Effet VHS
- Grain / bruit
- Bodycam
- Halo des lampes
- Frange couleur
- Bandes cinéma
- Secousses
- Vignette sombre

Le son est produit dans le navigateur à l'aide de l'API Web Audio. Un casque est recommandé pour mieux percevoir les sons d'ambiance et les indices sonores.

## Sauvegarde

La progression du mode histoire et les préférences des effets visuels sont conservées dans le `localStorage` du navigateur.

Cela implique que :

- la progression est propre au navigateur et à l'appareil utilisés ;
- effacer les données du site ou le stockage local du navigateur peut supprimer cette progression ;
- ouvrir le jeu dans un autre navigateur ou sur un autre appareil ne transfère pas automatiquement la sauvegarde.

Le fichier HTML ne contient pas de compte utilisateur ni de sauvegarde en ligne.

## Multijoueur et réseau

Le multijoueur utilise **PeerJS** et les mécanismes **WebRTC** du navigateur. Les données de jeu sont échangées directement entre les participants une fois la connexion établie, tandis que le service PeerJS sert à établir cette connexion.

Pour jouer en ligne, chaque participant doit disposer :

- d'un navigateur compatible WebRTC ;
- d'une connexion Internet ;
- d'un accès réseau permettant la connexion au service PeerJS et aux connexions WebRTC.

Un pare-feu, un VPN, un réseau scolaire ou professionnel restrictif, ou une indisponibilité du service de signalisation peuvent empêcher la création ou la connexion à une salle. La partie solo ne dépend pas de ce service.

## Dépannage

| Problème | À essayer |
|---|---|
| Écran noir ou scène 3D absente | Utiliser un navigateur récent, vérifier que WebGL est activé et mettre à jour le pilote graphique. |
| Aucun son au lancement | Cliquer dans le jeu et vérifier le volume ainsi que les autorisations audio du navigateur. |
| Impossible de rejoindre une salle | Vérifier le code, la connexion Internet, le VPN et les règles du pare-feu. Réessayer plus tard si le service PeerJS est indisponible. |
| Commandes mobiles difficiles à utiliser | Tourner l'appareil en mode paysage et utiliser les zones tactiles indiquées. |
| Progression non retrouvée | Vérifier que le jeu est ouvert dans le même navigateur et que ses données locales n'ont pas été effacées. |

## Technologies

- **HTML5 / CSS** : interface, menus, HUD et commandes tactiles.
- **JavaScript** : logique du jeu, interactions, progression, IA et génération des niveaux.
- **Three.js r160** : rendu et scènes 3D avec WebGL.
- **PeerJS 1.5.4 / WebRTC** : connexions multijoueur.
- **Web Audio API** : génération des ambiances et effets sonores.
- **localStorage** : sauvegarde locale de la progression et des préférences visuelles.

Les bibliothèques Three.js et PeerJS sont intégrées directement au fichier HTML : il n'y a pas de gestionnaire de paquets, de serveur applicatif ou d'étape de compilation à lancer pour jouer en solo.

## Licence

Le fichier fourni ne déclare pas de licence pour le code propre du jeu. Il ne faut donc pas supposer que celui-ci est librement réutilisable ou redistribuable sans autorisation.

Les bibliothèques tierces intégrées conservent leurs licences respectives ; Three.js et PeerJS sont distribués sous licence MIT. En cas de publication ou de redistribution du projet, vérifiez et conservez les avis de licence correspondants, et ajoutez une licence explicite pour le code du jeu si vous en êtes l'auteur et souhaitez en définir les conditions d'utilisation.
