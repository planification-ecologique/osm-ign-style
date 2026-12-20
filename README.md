# OSM en rendu IGN

Comparateur cartographique : à gauche (ou sous le rideau), des tuiles [OpenStreetMap](https://www.openstreetmap.org/) rendues dans un style proche du **PLAN IGN** ; à droite, le PLAN IGN officiel de la [Géoplateforme](https://data.geopf.fr/).

Le comparateur est le fichier [`osm-vs-ign-comparateur.html`](osm-vs-ign-comparateur.html). Pas de build, pas de dépendance npm. [`robots.txt`](robots.txt) interdit l’exploration (`Disallow: /`) ; la page HTML porte aussi `<meta name="robots" content="noindex, nofollow">`.

## Ouvrir le comparateur

Version publiée (GitHub Pages) :

https://planification-ecologique.github.io/osm-ign-style/osm-vs-ign-comparateur.html

La racine du site Pages (`/osm-ign-style/`) ne sert pas de page d’accueil : il n’y a pas de `index.html`.

En local, servir le fichier plutôt que l’ouvrir en `file://` (les tuiles et les polices sont chargées en HTTP) :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000/osm-vs-ign-comparateur.html.

Une connexion réseau est nécessaire : MapLibre GL JS, les tuiles OSM, le style PLAN IGN et les glyphes viennent de services distants.

## Comparaison

Les deux cartes partagent centre, zoom, orientation et inclinaison.

- **Copie** (mode par défaut) : les deux vues côte à côte.
- **Rideau** : les deux cartes superposées ; glisser la poignée, ou la sélectionner puis utiliser les flèches (Maj pour un pas plus grand), Début et Fin. Un double-clic recentre le rideau.

Le curseur et les boutons **−** / **+** règlent le zoom (pas de 0,5). La vue initiale est centrée sur la frontière franco-italienne, zoom 8. La carte OSM écrit la vue dans le fragment d’URL (`#`).

En cas d’échec de chargement (tuiles OSM, style, police), un bandeau orange en bas à gauche affiche le message.

## Sources et rendu

| Côté | Données | Style |
| --- | --- | --- |
| OSM | Tuiles vectorielles [Shortbread v1](https://vector.openstreetmap.org/shortbread_v1/) de l’OSMF | Style MapLibre défini dans le HTML, calé sur les couleurs et largeurs du PLAN IGN |
| IGN | Style officiel [`PLAN.IGN` / `standard.json`](https://data.geopf.fr/annexes/ressources/vectorTiles/styles/PLAN.IGN/standard.json) | Celui de la Géoplateforme |

Autres ressources chargées par la page :

- [MapLibre GL JS 4.7.1](https://unpkg.com/maplibre-gl@4.7.1/dist/maplibre-gl.js) (unpkg)
- Glyphes [Noto Sans](https://protomaps.github.io/basemaps-assets/fonts/) (Regular, Medium, Italic) via `basemaps-assets` de Protomaps
- Quelques toponymes absents de Shortbread (mers, parcs, villes à petit zoom), codés en dur dans le HTML

Le style OSM approxime le PLAN IGN ; ce n’est pas un produit IGN. Les limites administratives Shortbread ne portent que les niveaux 2 (pays) et 4 (région) : les départements ne sont pas tracés. Les tuiles OSM sont demandées jusqu’au zoom 14.

## Attribution

© les contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) · PLAN IGN © IGN
