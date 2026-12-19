# Flouteur d’image

**Site en ligne : <https://real-astrg.github.io/Site-flouteur-de-photos/>**

Un petit site pour **flouter ou pixeliser une image, ou seulement une partie de l’image**, directement dans le navigateur.

**Vos images ne quittent jamais votre appareil** : aucun envoi, aucun serveur, aucun compte, aucun cookie, aucun outil de statistiques.

## Fonctionnalités

- Ouvrir une image par le bouton, par glisser-déposer ou en la collant avec `Ctrl+V`.
- Deux effets au choix : **pixelisation** et **flou gaussien**, avec un curseur pour régler la taille des pixels ou l’intensité du flou.
- Cinq façons de choisir la zone : **pinceau** (taille et douceur des bords réglables), **rectangle**, **ellipse**, **lasso** (on dessine le contour à main levée) ou **image entière**.
- Annuler / rétablir, retour à l’image d’origine, zoom.
- **Copier** l’image dans le presse-papiers ou la **télécharger** en PNG ou JPEG, dans sa taille d’origine.

## Raccourcis clavier

| Touche | Action |
| --- | --- |
| `B`, `R`, `E`, `L`, `T` | Pinceau, rectangle, ellipse, lasso, image entière |
| `[` et `]` | Réduire / agrandir le pinceau |
| `+`, `-`, `0` | Zoom avant, zoom arrière, ajuster à la fenêtre |
| `Ctrl+Z`, `Ctrl+Maj+Z` | Annuler, rétablir |
| `Ctrl+C` | Copier l’image |

Sur Mac, utilisez `Cmd` à la place de `Ctrl`.

## Comment ça marche

Le site tient dans un seul fichier, [`index.html`](index.html), sans bibliothèque externe.

1. L’image est lue par le navigateur et dessinée dans un `<canvas>`.
2. L’effet choisi est calculé sur toute l’image :
   - **pixelisation** : l’image est découpée en carrés, chacun est remplacé par la couleur moyenne de ses pixels ;
   - **flou** : un flou gaussien approché par trois passes de flou « de boîte ».
3. Le pinceau, le rectangle, l’ellipse ou le lasso révèlent ensuite cette version transformée uniquement à l’endroit choisi.
4. L’export (copie ou téléchargement) ré-encode l’image à neuf : les métadonnées d’origine, comme la position GPS ou le modèle d’appareil, ne sont pas conservées.

### Le vérifier soi-même

- Le code est entièrement lisible dans `index.html`.
- Dans les outils de développement du navigateur (`F12`), l’onglet « Réseau » ne montre aucune requête quand on floute une image.

## Utiliser le site

### En local

Ouvrez `index.html` dans votre navigateur. Tout fonctionne, sauf peut-être le bouton « Copier » : certains navigateurs ne l’autorisent que sur une page en HTTPS ou sur `localhost`. Pour tester avec la copie, lancez un petit serveur local, par exemple :

```bash
python3 -m http.server 8000
```

puis ouvrez <http://localhost:8000>.

### Le publier avec GitHub Pages

1. Placez `index.html` à la racine du dépôt et faites un commit.
2. Dans le dépôt, allez dans **Settings → Pages**.
3. Choisissez la branche `main` et le dossier `/ (root)`, puis enregistrez.
4. Le site est disponible quelques minutes plus tard à l’adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

### Le lien vers le dépôt sur le site

Le lien « Code source sur GitHub » affiché en bas de page et dans la fenêtre « Comment ça marche » vient de la constante `REPO_URL` dans `index.html`. Si vous réutilisez ce projet dans un autre dépôt, modifiez-la :

```js
const REPO_URL = 'https://github.com/votre-compte/votre-depot';
```

## Limites

- Les images de plus de 16 millions de pixels sont réduites pour que le navigateur reste fluide.
- L’historique d’annulation garde jusqu’à 30 étapes, moins sur les très grandes images.
- **Masquer des informations sensibles** (texte, plaque, visage) : un flou léger ou de petits pixels peuvent laisser deviner le contenu. Choisissez une grande taille de pixels ou un flou fort, et vérifiez le résultat avant de partager l’image.
