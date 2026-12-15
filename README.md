# Liseuse

Visionneuse de bandes dessinées et de mangas qui tourne entièrement dans le navigateur.

On lui dépose un dossier d'images ou une archive `.cbz`, elle affiche les planches. Aucun fichier ne quitte la machine : il n'y a pas de serveur, pas d'envoi, pas de compte. Tout est lu et décompressé localement dans l'onglet.

## Utilisation

[https://github.com/Lulutoutnu/planche/settings/pages](https://lulutoutnu.github.io/liseuse/)

Ouvrir `index.html` dans un navigateur. Pas de build, pas d'installation, pas de dépendance à récupérer.

Puis au choix :

- glisser un dossier d'images sur la zone de dépôt ;
- glisser une archive `.cbz` (elle est décompressée à la volée, rien n'est écrit sur le disque) ;
- passer par les boutons de sélection.

## Formats acceptés

| Type | Extensions |
|---|---|
| Images | `.png` `.jpg` `.jpeg` `.webp` `.gif` `.bmp` `.avif` |
| Archives | `.cbz` `.zip` `.cbt` |

Les `.cbr` ne sont pas gérés : ce sont des archives RAR, format propriétaire qu'aucun navigateur ne sait ouvrir nativement. Les convertir en `.cbz` au préalable.

## Raccourcis clavier

| Touche | Effet |
|---|---|
| `←` `→` | planche suivante / précédente (suit le sens de lecture) |
| `Espace` `PgDn` | avancer |
| `PgUp` | reculer |
| `Début` `Fin` | première / dernière planche |
| `D` | double page |
| `M` | sens de lecture (droite→gauche ou gauche→droite) |
| `W` | ajustement : hauteur → largeur → zoom libre |
| `+` `−` | zoom |
| `T` | grille de vignettes |
| `F` | plein écran |
| `Échap` | fermer la grille |

Les clics dans le tiers gauche ou droit de l'image tournent les pages, eux aussi dans le sens de lecture courant.

## Comportement

- **Tri naturel des noms de fichiers.** `page2.png` vient avant `page10.png`, contrairement à un tri alphabétique bête.
- **Sens manga par défaut** (droite → gauche). Le réglage est retenu d'une session à l'autre.
- **Double page avec couverture isolée.** La première planche est affichée seule, ce qui remet les suivantes en vis-à-vis comme dans le volume imprimé. Désactivable.
- **Reprise de lecture.** La dernière planche vue est mémorisée par document, via `localStorage`. C'est donc propre au navigateur et à la machine, et ça ne sort pas de là.
- **Préchargement** de la planche suivante, pour que la pagination ne marque pas.

## Dépendance

Une seule, et uniquement pour la lecture des `.cbz` : [JSZip](https://stuk.github.io/jszip/), chargé depuis un CDN. Pour un fonctionnement hors ligne complet, télécharger `jszip.min.js` à côté de `index.html` et remplacer l'URL du `<script>` par un chemin relatif. Les dossiers d'images, eux, fonctionnent déjà sans réseau.

## Limites connues

- Pas de défilement vertical continu (lecture page à page uniquement).
- Les très grosses archives sont décompressées en mémoire : au-delà de quelques centaines de planches en haute définition, mieux vaut extraire le dossier une fois pour toutes.
- Pas de gestion des métadonnées `ComicInfo.xml`.
