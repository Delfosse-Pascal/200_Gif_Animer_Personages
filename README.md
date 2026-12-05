# Site hors-ligne — Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 200_Gif_Animer_Personages »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/200_Gif_Animer_Personages/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 4 · images : 200 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique entièrement hors-ligne, navigable depuis le système de fichiers local
(`file://`). HTML/CSS/JS pur, sans framework, sans serveur. Charte turquoise / or /
rouge terre / vert jade, motifs glyphes/pyramides/géométriques.

## Ouverture locale

Double-cliquez sur **`index.html`** à la racine du dossier. Chrome, Firefox ou Edge
récent. Aucune installation requise.

## Structure

```
.
├── index.html              ← Accueil racine (hub de navigation)
├── README.md               ← ce fichier
├── image/
│   ├── index.html          ← Page 1/4 — 50 GIFs
│   ├── page-2.html         ← Page 2/4
│   ├── page-3.html         ← Page 3/4
│   ├── page-4.html         ← Page 4/4
│   └── 001.gif … 200.gif   ← 200 GIFs animés
└── musique/
    ├── index.html          ← Lecteurs audio HTML5
    └── Musique (1).mp3 … (7).mp3
```

## Fonctionnalités

### Trois menus (toutes les pages)

1. **Menu principal** (`nav.main-menu`) — 11 entrées vers les sections du site
   Pascal Delfosse (Accueil, Menu Rapide, Aleatoire, Mes Bannieres, Musique Pascal,
   Menu Sociaux, Mon Arts, Video en ligne, Clips Video, Folie De Pascal, Illution
   Optique). Liens externes, `target="_blank"`.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons sur une ligne :
   - **Musique** : ouvre `/musique/index.html` dans une fenêtre nommée
     (`lecteurMusique`, 480×380) — la même fenêtre est réutilisée entre pages,
     ce qui permet à l'audio de continuer pendant la navigation.
   - **Police** : cycle 5 polices (Special Elite calligraphique → Courier →
     Georgia → Trebuchet → Verdana). Persistance `localStorage["pd_font"]`.
   - **Accueil** : retour à `/index.html` racine (chemin relatif).
   - **Mode clair/sombre** : bascule `data-theme="light|dark"`.
     Persistance `localStorage["pd_theme"]`.

Centrage horizontal garanti par triple verrouillage : CSS inline avec `!important`,
attributs `style=""` directs sur les éléments, JS one-shot via
`element.style.setProperty(..., 'important')`. Idempotent, pas de
`MutationObserver` cumulatif, pas de `cssText += `.

### Lightbox

Clic sur n'importe quelle image ouvre une visionneuse plein écran.
- **Échap** : ferme.
- **Flèche gauche / droite** : navigue dans la collection.
- Bouton **×** : ferme.

### Pagination

Sur chaque dossier contenant plus de 50 médias, pages de 50 maximum avec
navigation Précédent · 1 · 2 · … · Suivant. La page courante affichée en
style distinct, non cliquable.

### Variation visuelle

Chaque page est unique : forme des tuiles (rond, hexagone, losange, trapèze,
rectangle, carré), gradient d'en-tête, motif SVG d'arrière-plan, dérivés d'un
hash MD5 du nom de collection. Idempotent : même hash → même style.

## Ressources externes

Le site embarque tout son CSS et son JS critique en inline. Les ressources
distantes (`https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Site_Web/...`) viennent
**enrichir** le rendu sans être nécessaires. Chaque balise externe a
`onerror="this.remove()"` — si la connexion échoue ou si le serveur est
inaccessible, la balise se supprime silencieusement et la page reste
fonctionnelle.

Audit pré-flight des scripts distants :
- `style.css` — décoration du menu social (gradient pill animé). Conservé.
- `script.js` — IIFE qui enrichit `.social-menu` (icônes SVG + ripple).
  MutationObserver borné à la sous-arborescence du menu social. Conservé,
  ne touche pas à `header.toolbar`.
- `basedusite.css` — style `.menu` (classe non utilisée par ce site).
  Conservé, inoffensif.
- `menu.js` distant **exclu** : il exécute `header.innerHTML = menuContent +
  header.innerHTML`, ce qui écraserait les boutons de la barre d'outils.
  Le menu principal est reproduit en HTML inline à la place.

## Curseurs (si présents)

Pour les dossiers de curseurs `.cur` / `.ani` :
1. Clic droit sur le lien → **Enregistrer sous**.
2. Windows : Paramètres → Périphériques → Souris → Options de souris
   supplémentaires → Pointeurs → Parcourir → sélectionner le fichier.

## Récapitulatif

| Métrique             | Valeur |
|----------------------|--------|
| Collections          | 2      |
| Médias indexés       | 207    |
| Pages HTML produites | 6      |
| Pagination max       | 4 pages (collection `image`) |

## Compatibilité

Chrome, Firefox, Edge récents (≤ 2 ans). HTML5 natif pour audio/vidéo.
Aucune dépendance externe obligatoire.
