# TON 618, l'application

[English](README.md)

Décris une idée. Ton IA construit le jeu Roblox avec ton vault, puis l'application le pose dans Studio et le teste.

## Ouvrir
- **Windows, installateur** : [télécharge la dernière version](https://github.com/warpl/ton618-app/releases/latest), puis ouvre `TON618-Installateur-….exe`. Il ne demande pas les droits d'administrateur et garde tes projets si tu désinstalles.
- **Linux** : `TON618-Linux-….AppImage` marche sur la plupart des distributions (`chmod +x`, puis ouvre-la) et se met à jour toute seule. Sur Ubuntu et Debian, prends plutôt le `.deb`. L'application marche avec [RuStudio](https://github.com/rustudio-org/rustudio) (un Studio natif, sans Wine) et avec Roblox Studio dans [Vinegar](https://vinegarhq.org) : ouvre-le une fois avant d'installer le plugin. RuStudio ne sait pas encore lancer un test à plusieurs joueurs.
- L'application n'est pas encore signée : Windows peut afficher « Windows a protégé votre ordinateur » (Informations complémentaires, puis Exécuter quand même).

## Relier
1. L'app s'ouvre sur une seule page : ta clé. Sans clé, rien d'autre ne s'ouvre. Colle ta clé **TON 618 App** et clique « Ouvrir ». Les 450 312 notes se téléchargent, s'ouvrent et se relient toutes seules. Obsidian n'est pas nécessaire, mais il faut [Python 3](https://www.python.org/downloads/) : ton IA s'en sert pour lire les notes.
   - La clé commence par `TON618-APP-`. Sur Discord, presse **TON 618 App** ou tape `/myapp`.
   - Ce n'est pas la clé du vault. La clé du vault ouvre Obsidian, la clé App ouvre l'application.
   - Elle marche sur un seul ordinateur. Pour changer, presse **Reset key** sur Discord.
   - L'app revérifie ta clé au moins une fois tous les 7 jours. Il faut internet pour ça.
   - La V1 repart de zéro : au premier lancement, elle te déconnecte et redemande ta clé App. Tes projets restent.
   - La clé collée n'est pas gardée et aucun agent ne la reçoit.
2. Installe au moins une IA et connecte-toi : Claude Code, Codex, Gemini CLI ou OpenCode (qui sait aussi se servir de Grok). L'application utilise ton propre compte et ses limites.
3. Clique « Installer le plugin », puis ferme et rouvre Studio. Accepte la connexion à 127.0.0.1. Après une mise à jour de l'application, redémarre juste Studio.

## Les sections
- **Pilote automatique** (allumé au départ, sous la barre de l'accueil et dans Agents) : tu écris une demande et ton IA fait tout. Elle cherche dans le vault, construit, crée jusqu'à trois aides, met tout dans la place ouverte, joue au jeu, lit les erreurs, corrige et recommence. Les agents se parlent, et un fichier n'a qu'un seul auteur à la fois. « Tout arrêter » coupe tout. Il ne publie jamais ton jeu. Images, sons et modèles Blender ont besoin de ta clé Roblox dans Réglages. Une équipe utilise plus vite ton abonnement.
- **Images dans la discussion** : un agent peut te montrer une image du projet ou ce qu'il voit dans Studio. Clique dessus pour la voir en plein écran, zoomer et passer à la suivante.
- **Permissions** : quand Claude a besoin de ton accord, une carte montre la commande ou le fichier en entier. Choisis Autoriser, Refuser ou Toujours. « Toujours » ne couvre que cette action exacte, et Réglages peut l'oublier. Sans réponse pendant une heure, c'est refusé. Codex, Gemini et OpenCode ne peuvent pas demander : ils restent bloqués. « Tout autoriser », éteint au départ, arrête les questions : Claude lance alors ses commandes et change des fichiers sans demander, donc garde une copie de ce qui compte.
- **Écrire pendant qu'il travaille** : ton message attend dans une file et part quand ton IA a fini. « Envoyer maintenant » (ou `Ctrl+Entrée`) l'interrompt : elle lit ton message d'abord, puis continue.
- **Tes images** : choisis-en plusieurs à la fois, colle-les avec `Ctrl+V` ou glisse-les dans la discussion. Dix par message.
- **Annuler** : « Annuler ces changements » sous une réponse remet tout le jeu comme avant elle. « Rétablir » le ramène.
- **Bruitages** : tes agents les font avec Quasar, dans l'app. Écoute-les dans Assets. Les mettre en ligne demande ta clé Roblox.
- **Retrouver** : `Ctrl+K` cherche dans tes projets et toutes tes discussions. Épingle un projet pour le garder en premier. `Ctrl+1` à `Ctrl+6` ouvrent un agent.
- **Ta limite Claude** s'affiche en haut après la première réponse, avec un abonnement Claude.
- **Agents**, sans le pilote automatique : ton IA cherche d'abord dans le vault, puis te montre un plan. Décoche une étape, change le plan, ou clique « Construire ». Un petit changement se fait sans attendre. Les deux se coupent dans Réglages.
  Un ou plusieurs agents en même temps (six au plus), chacun avec son rôle et son IA. Tape `/` pour tes macros, ou clique sur le micro pour dicter. Une équipe se garde et se relance ailleurs.
- **Vault** : les titres de tes notes. Choisis-en pour les donner à Claude.
- **Assets** : modèles 3D, écrans cliquables sur cinq appareils, images, sons, GIF. « Ajouter un asset » ouvre la création, la boutique Roblox, ta banque et tes fichiers. Sans le pilote automatique, rien n'entre dans Studio sans ton accord.
- **Carte** : les systèmes du jeu, lus dans le code. Glisse pour bouger, molette pour zoomer, clic sur une famille pour t'en approcher, clic sur une fiche pour ouvrir son code.
- **Test** : le jeu tourne dans Studio et l'application dit ce qui est réussi ou raté. Elle peut faire corriger Claude toute seule, trois fois au plus.
  Ton agent peut aussi jouer lui-même : il marche, clique, vérifie, et garde des scénarios que tu rejoues d'un clic.
- **Publier** : envoie ta place à Roblox, garde l'historique et l'annonce sur Discord. Toujours en deux clics, jamais par un agent.
- **Équipe** : le projet dans un dossier OneDrive, Google Drive ou Dropbox. Il est sauvegardé en ligne et vous travaillez à plusieurs.
- **Stats** : joueurs, Robux, temps de jeu, retours, avis, et des conseils quand un chiffre les justifie.
- **Notes, Versions, Réglages** : en haut à droite. Les 50 dernières versions se retrouvent. `Ctrl+K` va partout.
- **L'interface** : des panneaux en verre liquide noir qui réagissent à ta souris, avec le menu dans un dock en bas.
- **L'ouverture** : tu traverses la galaxie au démarrage. Un clic ou une touche la passe, et Réglages peut la couper.

La première fois, le bouton de test relie le projet à la place ouverte dans Studio. Ensuite, le code part seul à chaque travail fini. Garde une copie de ta place avant.

## Blender
Facultatif. Installe [Blender](https://www.blender.org/download/) (3.6 ou plus), l'application le trouve. Elle le lance toujours en arrière-plan (`blender -b`) : aucune fenêtre ne s'ouvre. Les scripts de ton IA ne peuvent faire que des formes et des couleurs, pas lire tes fichiers ni aller sur Internet. Pour entrer dans Studio, un modèle Blender passe d'abord par Roblox : il faut ta clé Roblox. Les boss et les créatures peuvent être animés (repos, marche, attaque), et les modèles peuvent prendre les textures de Studio (bois, ardoise, lave…), visibles seulement dans Studio.

## Boutique, vidéos, compteur
- **Boutique** (dans Publier) : ton IA propose un pass ou un produit avec son prix. Tu le crées chez Roblox en deux clics ; sa clé Open Cloud a besoin de « game-pass:write » et « developer-product:write ».
- **Vidéo verticale** (dans Assets) : 8 secondes de ton modèle qui tourne, prêtes pour TikTok.
- **Compteur** (dans Agents) : les jetons utilisés aujourd’hui sur ce jeu, quand l’IA les dit (Claude).

## Langue
Français ou anglais : dans Réglages, ou sur l'écran de connexion. Tes agents répondent dans la même langue.

## Ce qui demande quelque chose à toi
Tout est facultatif, dans Réglages. Les clés sont chiffrées sur ton ordinateur et aucun agent ne les voit.
| Pour | Il faut |
|---|---|
| Publier, mettre en ligne images et sons | une clé Roblox Open Cloud (droits : assets en lecture et écriture, places en écriture) et ton numéro de joueur ou de groupe |
| Voir tes chiffres | la même clé, avec en plus « universe-analytics » en lecture |
| Images peintes | une clé Gemini, payée à Google |
| Sons et musiques réalistes | une clé ElevenLabs, payée à ElevenLabs |
| Annoncer sur Discord | l'adresse d'un webhook de ton salon |
| Dicter | un téléchargement de 208 Mo, une seule fois. Ta voix reste sur ton ordinateur |

Sans clé, ton agent dessine quand même des icônes et compose des sons.

## Tes fichiers
Chaque projet est un dossier dans `Documents/TON 618/Jeux` : `src` (code), `modeles` (3D), `blender` et `maillages` (Blender), `interfaces` (écrans), `images`, `sons`, `boutique`, `essais` (scénarios), `notes`, `apercus` (GIF).
Le plugin ne remplace que ce que l'application a posé. Un objet à toi du même nom reste intact.

## Mises à jour
L'application cherche ici ses nouvelles versions. Elle les télécharge en silence, les vérifie, et ne les installe que quand tu cliques.

Sans lien avec Roblox, Anthropic, OpenAI, Google ou Blender.
