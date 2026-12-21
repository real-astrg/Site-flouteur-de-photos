# Flouteur d’image

**Site en ligne : <https://real-astrg.github.io/Site-flouteur-de-photos/>**

Un petit site pour **flouter, pixeliser ou masquer une image, ou seulement une partie de l’image**, directement dans le navigateur.

**Vos images ne quittent jamais votre appareil** : aucun envoi, aucun serveur, aucun compte, aucun cookie, aucun outil de statistiques.

## Fonctionnalités

- Ouvrir une image par le bouton, par glisser-déposer ou en la collant avec `Ctrl+V`.
- Trois effets : **pixelisation**, **flou gaussien** et **aplat de couleur** (noir par défaut, pour cacher pour de bon). Un curseur règle la taille des pixels ou l’intensité du flou.
- Six façons de choisir la zone : **pinceau** (taille et douceur des bords réglables), **gomme** (remet l’image d’origine), **rectangle**, **ellipse**, **lasso** (contour à main levée) ou **image entière**.
- **Appliquer à tout sauf la zone** : pour rectangle, ellipse et lasso, une case permet d’inverser la sélection.
- **Détecter les visages** : un bouton repère automatiquement les visages et leur applique l’effet choisi (voir les limites plus bas).
- **Voir l’original** : un bouton à maintenir enfoncé (ou la touche `O`) pour comparer avant et après.
- Annuler / rétablir, retour à l’image d’origine.
- Zoom à la molette (ou au pincement sur écran tactile), déplacement avec `Espace` + glisser, bouton du milieu ou deux doigts.
- **Copier** l’image dans le presse-papiers ou la **télécharger** en PNG ou JPEG, dans sa taille d’origine.
- Utilisable **hors connexion** après une première visite, et installable comme une application.

## Raccourcis clavier

| Touche | Action |
| --- | --- |
| `B`, `G`, `R`, `E`, `L`, `T` | Pinceau, gomme, rectangle, ellipse, lasso, image entière |
| `[` et `]` | Réduire / agrandir le pinceau |
| `O` (maintenir) | Voir l’image d’origine |
| `Espace` + glisser | Déplacer l’image |
| `+`, `-`, `0` | Zoom avant, zoom arrière, ajuster à la fenêtre |
| `Ctrl+Z`, `Ctrl+Maj+Z` | Annuler, rétablir |
| `Ctrl+C` | Copier l’image |

Sur Mac, utilisez `Cmd` à la place de `Ctrl`.

## Comment ça marche

1. L’image est lue par le navigateur et dessinée dans un `<canvas>`.
2. L’effet choisi est calculé sur toute l’image :
   - **pixelisation** : l’image est découpée en carrés, chacun est remplacé par la couleur moyenne de ses pixels ;
   - **flou** : un flou gaussien approché par trois passes de flou « de boîte » ;
   - **aplat** : une couleur unie.
3. Le pinceau, le rectangle, l’ellipse ou le lasso révèlent ensuite cet effet uniquement à l’endroit choisi. La gomme fait l’inverse avec l’image d’origine.
4. L’export (copie ou téléchargement) ré-encode l’image à neuf : les métadonnées d’origine, comme la position GPS ou le modèle d’appareil, ne sont pas conservées.

### Le vérifier soi-même

- Le code est entièrement lisible dans ce dépôt, et la page ne charge aucune ressource venant d’un autre site.
- Dans les outils de développement du navigateur (`F12`), l’onglet « Réseau » ne montre aucune requête vers l’extérieur quand on floute une image.

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `index.html` | Le site (page, styles et code) |
| `pico.js`, `facefinder.bin` | Détection de visages, voir [`THIRD_PARTY.md`](THIRD_PARTY.md) |
| `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` | Installation et mode hors connexion |
| `THIRD_PARTY.md` | Crédits et licence des composants tiers |

Tous ces fichiers doivent rester ensemble, à la racine du dépôt.

## Utiliser le site

### En local

Pour tout tester (détection de visages, bouton « Copier », mode hors connexion), servez le dossier avec un petit serveur local, par exemple :

```bash
python3 -m http.server 8000
```

puis ouvrez <http://localhost:8000>. Si vous ouvrez `index.html` directement depuis le disque, les effets fonctionnent, mais la détection de visages, la copie et le mode hors connexion peuvent être bloqués par le navigateur.

### Le publier avec GitHub Pages

1. Placez tous les fichiers du tableau ci-dessus à la racine du dépôt et faites un commit.
2. Dans le dépôt, allez dans **Settings → Pages**.
3. Choisissez la branche `main` et le dossier `/ (root)`, puis enregistrez.
4. Le site est disponible quelques minutes plus tard à l’adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

### Le lien vers le dépôt sur le site

Le lien « Code source sur GitHub » affiché en bas de page et dans la fenêtre « Comment ça marche » vient de la constante `REPO_URL` dans `index.html`. Si vous réutilisez ce projet dans un autre dépôt, modifiez-la :

```js
const REPO_URL = 'https://github.com/votre-compte/votre-depot';
```

### Recevoir les signalements de problèmes

Le lien « Signaler un problème » en bas de page ouvre un nouveau signalement (une « issue ») sur le dépôt, avec un modèle à remplir. Il faut que l’onglet **Issues** soit activé : dans le dépôt, **Settings → General → Features**, case « Issues ». Les visiteurs ont besoin d’un compte GitHub gratuit.

Pour ajouter aussi un contact par e-mail, renseignez la constante `CONTACT_EMAIL` dans `index.html` (vide par défaut, donc aucun lien affiché) :

```js
const CONTACT_EMAIL = 'vous@exemple.fr';
```

### Installer l’application

Sur Chrome, Edge et Android, un bouton « Installer l’application » apparaît en bas de page. Sur iPhone et iPad, utilisez le bouton de partage de Safari puis « Sur l’écran d’accueil ».

## Limites

- **La détection de visages est imparfaite.** Elle repère surtout les visages de face, de taille moyenne ou grande, et peut en rater ou se tromper. Vérifiez toujours le résultat et complétez avec le pinceau ou le lasso.
- **Masquer des informations sensibles** (texte, plaque, visage) : un flou léger ou de petits pixels peuvent laisser deviner le contenu. Utilisez l’aplat, ou choisissez une grande taille de pixels ou un flou fort, et vérifiez le résultat avant de partager l’image.
- Les images de plus de 16 millions de pixels sont réduites pour que le navigateur reste fluide.
- L’historique d’annulation garde jusqu’à 30 étapes, moins sur les très grandes images.
- La douceur des bords ne s’applique qu’au pinceau et à la gomme ; rectangle, ellipse et lasso ont un bord net.

## Crédits

Détection de visages : [pico](https://github.com/nenadmarkus/pico) de Nenad Markuš, sous licence MIT. Détails dans [`THIRD_PARTY.md`](THIRD_PARTY.md).
