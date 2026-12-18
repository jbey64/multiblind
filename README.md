# Multiblind

Le blind test où **toutes les musiques jouent en même temps**. Au début, c'est un brouhaha. Chaque morceau trouvé quitte le mix, qui devient de plus en plus lisible : à vous de tout retrouver.

Jeu de soirée en équipes, pensé pour être projeté sur une télé ou un ordinateur. Un jeu **Tombey Studio**.

![Icône](icons/icon-192.png)

## Fonctionnalités

- **Musique** : thèmes prêts à l'emploi (années 80, 2000, rap FR, rock…) qui piochent dans des playlists officielles de Deezer (par exemple « Rapstars » années 1990 à 2020 pour le rap FR, les « Bleu blanc hits » pour la chanson française), soit 170 à 310 morceaux par thème, vos propres playlists Deezer publiques (par lien ou par recherche), ou vos propres MP3. Les morceaux déjà joués sont mémorisés pour éviter les répétitions, avec un bouton pour les oublier.
- **Préparation du mix** : 2 à 8 pistes, point de départ réglable pour chaque morceau, cadenas pour garder une chanson quand on relance le tirage, volumes égalisés automatiquement et pré-écoute.
- **En jeu** : `Entrée` pour valider une réponse (on tape ce que le joueur a dit et le jeu retrouve la piste, même avec des fautes), `Espace` pour mettre en pause.
- **Score** : un morceau vaut autant de points qu'il reste de pistes dans le mix, donc le premier trouvé rapporte le plus. Podium à la fin de chaque manche.
- **Application installable (PWA)** : icône sur l'écran d'accueil, plein écran, et ouverture hors connexion (seuls les MP3 locaux sont alors jouables).

## Jouer

- **En ligne** : ouvrez l'adresse du site (voir ci-dessous), puis « Installer l'application » dans le menu du navigateur. Sur iPhone : Partager, puis « Sur l'écran d'accueil ».
- **En local** : ouvrez simplement `index.html` dans Chrome, Firefox ou Safari. Tout fonctionne, sauf l'installation en tant qu'application.

## Mettre en ligne avec GitHub Pages

1. Dans le dépôt : **Settings**, puis **Pages**.
2. Sous **Build and deployment**, choisissez **Deploy from a branch**, la branche `main` et le dossier `/ (root)`, puis **Save**.
3. Au bout d'une minute environ, le site est disponible à l'adresse `https://<votre-pseudo>.github.io/<nom-du-depot>/`.

Ça marche aussi tel quel sur Netlify, Cloudflare Pages, Vercel ou Render (« Static Site ») : il n'y a aucune étape de compilation, le dossier se publie tel quel.

## Structure

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le jeu : interface, styles et code |
| `manifest.webmanifest` | Nom, couleurs et icônes de l'application installée |
| `sw.js` | Service worker : cache de l'application pour l'ouverture hors connexion |
| `icons/` | Icônes de l'application (classique, adaptative Android, Apple) |
| `assets/tombey-studio.png` | Logo du studio (blanc sur fond transparent) |

Après une modification de `index.html`, la nouvelle version est prise automatiquement dès que l'appareil est en ligne. Si vous ajoutez des fichiers à l'application, ajoutez-les à la liste `SHELL` de `sw.js` et changez le numéro de `CACHE` (`multiblind-v2`…).

## Notes

- Les extraits viennent de l'API publique de Deezer (30 secondes par morceau). Les morceaux ne sont pas stockés : ils sont lus directement depuis Deezer.
- Les équipes, les scores et les playlists ajoutées sont gardés dans le navigateur de l'appareil.
