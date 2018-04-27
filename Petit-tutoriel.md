On supposera que l'environnement de travail a été configuré (voir [ici](https://github.com/itownsResearch/docs-misc/wiki/Mise-en-place-d'un-environnement-de-d%C3%A9veloppement)), et on se place dans le cadre d'un projet qu'on va architecturer avec webpack (comme l'[exemple](https://github.com/itownsResearch/simplest_webpack_example)).

Le but de ce tutoriel, est de voir comment intégrer quelques sources de données, et de manière générale, manipuler **itowns** et un peu de JavaScript. Il ne fait aucunement figure d'autorité.

## Structure de base
Outre les habituels fichiers `package.json` et `webpack.config.js`, caractéristiques d'un développement node/npm/webpack , le projet est structuré de manière classique : 
* Un fichier `index.html` à la racine
* Un sous-dossier css
* Un sous-dossier src pour le code JavaScript

Le fichier html contiendra un élément `div` pour la fenêtre de visualisation d'**itowns**, et une balise `<script>` pour le code JavaScript.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Basic tuto</title>
</head>
<body>
    <div id="viewerDiv"></div>
    <script src="dist/bundle.js"></script>
</body>
</html>
```
Le fichier css pourra ressembler à ceci : 
```css
html {height: 100%}
body { margin: 0; overflow:hidden; height:100%}
#viewerDiv {margin : auto auto; width: 100%; height: 100%; padding: 0;}
```
On va utiliser la version courante d'itowns en clonant la branche [master](https://github.com/iTowns/itowns.git) et en créant le module npm nous-même  (procédure décrite [ici](https://github.com/itownsResearch/docs-misc/wiki/Tips-and-Tricks)).

Notre projet, à ce stade ressemble à ceci : 

<img src="images/tuto/tuto_initial.png"/>

## Création du globe

Dans le fichier `src/main.js`, on va importer **itowns** comme un module ES6, puis créer le globe.

Un élément <div> (#viewerDiv dans notre cas) de la page contiendra le viewer, qui sera de type Globe : 
il sera crée en utilisant le constructeur `itowns.Globeview(viewerDiv, positionInitiale)` qui attend en paramètres le <div> conteneur, et une position initiale définie via un objet JavaScript : 

```js
import * as itowns from 'itowns';

let positionOnGlobe = { longitude: 2.351323, latitude: 48.856712, altitude: 25000000 };
let viewerDiv = document.getElementById('viewerDiv');

let globeView = new itowns.GlobeView(viewerDiv, positionOnGlobe);
```

En compilant le bundle, et en visionnant le résultat en local, on aura dans notre navigateur un globe, assez vide : 

<img src="images/tuto/globe_vide.png" width=500 />

## Ajout d'un fond de carte sur le globe

De manière générale, on ajoute un layer à la vue (le `globeView`), en utilisant la méthode `addLayer` de l'objet `GlobeView`, en lui passant un objet JavaScript décrivant ce layer.

On va créer dans `src` un sous-répertoire `layers`, qui contiendra un tel fichier. Il permettra d'afficher un fond de carte stylisé d'OpenStreetMap. On appellera ce fichier `DARK.json` (c'est le même que celui qui est disponible dans les exemples du dépôt itowns [ici](https://raw.githubusercontent.com/iTowns/itowns/master/examples/layers/JSONLayers/DARK.json)) : 
```js
{
    "type": "color",
    "protocol": "xyz",
	"networkOptions": { "crossOrigin" : "anonymous" },
    "id": "DARK",
    "url": "http://a.basemaps.cartocdn.com/dark_all/${z}/${x}/${y}.png",
    "format": "image/png",
    "options": {
    	"attribution": {
    		"name":"CARTO",
    		"url": "https://carto.com/"
    	},
        "tileMatrixSet": "PM"
    }
}

```
Il décrit ici des tuiles images au format "xyz" (voir doc [OSM](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames)).

On peut importer directement un fichier json dans une variable avec webpack, en utilisant une syntaxe du type
```js
import variable from '/chemin/vers/fichier.json' 
/* ou plus simplement, sans l'extension : */
import variable from '/chemin/vers/fichier' 
```

Notre fichier `src/main.js` ressemble alors à : 
```js
import * as itowns from 'itowns';
import DARK from './layers/DARK'

let positionOnGlobe = { longitude: 2.351323, latitude: 48.856712, altitude: 25000000 };
let viewerDiv = document.getElementById('viewerDiv');

let globeView = new itowns.GlobeView(viewerDiv, positionOnGlobe);
globeView.addLayer(DARK) ;
```
Et on a en "recompilant" : 

<img src="images/tuto/globe_black.png" width=500 />

## Ajout d'un flux WFS
On va maintenant ajouter des bâtiments de la BDTopo, toujours en utilisant la méthode `addLayer`.

Pour se faire, toujours dans `src/layers/` on va créer un fichier `bati.js`, dans lequel on va décrire la couche WFS (de manière similaire à ce qu'on peut voir dans les exemples d'**itowns**, comme [ici](https://github.com/iTowns/itowns/blob/master/examples/globe_wfs_extruded.js)) : 
```js
import * as itowns from 'itowns';
import * as THREE from 'three';

function extrudeBuildings(properties) {
    return properties.hauteur;
}

let bati ={
    type: 'geometry',
    update: itowns.FeatureProcessing.update,
    convert: itowns.Feature2Mesh.convert({
        color: () => new THREE.Color(0xcab0ff),
        extrude: extrudeBuildings,
        altitude: () => 0, }),
    //onMeshCreated: ,
    //filter: acceptFeature,
    url: 'http://wxs.ign.fr/72hpsel8j8nhb5qgdh07gcyp/geoportail/wfs?',
    networkOptions: { crossOrigin: 'anonymous' },
    protocol: 'wfs',
    version: '2.0.0',
    id: 'WFS Buildings',
    typeName: 'BDTOPO_BDD_WLD_WGS84G:bati_remarquable,BDTOPO_BDD_WLD_WGS84G:bati_indifferencie,BDTOPO_BDD_WLD_WGS84G:bati_industriel',
    level: 15,
    projection: 'EPSG:4326',
    ipr: 'IGN',
    format: 'application/json',
}

export default bati;
```
La couche est de type 'geometry', et on peut lui passer un certain nombre de paramètres, outre ceux du flux wfs, notamment, le 'level' à partir duquel on affiche la couche.

Les attributs 'update' et 'convert' font référence à des fonctions de callbacks qui seront utilisés pour le rendu et la mise à jour de l'affichage des features récupérées du flux.

Seule 'update' est obligatoire, et on lui passera généralement une fonction pré existante, `itowns.FeatureProcessing.update`.

Pour l'attribut 'convert', on pourra lui passer la fonction `itowns.Feature2Mesh.convert` avec un certain nombre d'options, pour l'extrusion, la couleur et l'altitude (Ces options sont elles-mêmes des fonctions, pouvant par exemple utiliser une propriété de la feature, comme ici pour la fonction d'extrusion, qui cherche une propriété 'hauteur').

Dans notre `main.js`, on importe l'objet `bati` et on l'ajoute comme précédemment : 
```js
import * as itowns from 'itowns';
import DARK from './layers/DARK';
import bati from './layers/bati';

let positionOnGlobe = { longitude: 2.351323, latitude: 48.856712, altitude: 25000000 };
let viewerDiv = document.getElementById('viewerDiv');

let globeView = new itowns.GlobeView(viewerDiv, positionOnGlobe);

globeView.addLayer(DARK);
globeView.addLayer(bati);
```

En "recompilant", puis en zoomant suffisamment, on a : 

<img src="images/tuto/bati_wfs.png" width=500 />

### Code asynchrone
Ajouter un layer se fait de manière asynchrone : `globeView.addLayer` renvoie en fait une [`Promise`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_promesses), et il n'y a pas de garantie sur l'ordre d'exécution des instructions.

On va organiser le code pour indiquer le fait que  globe soit initialisé et les données chargées.
Pour se faire, on attache un listener sur l'événement `GLOBE_VIEW_EVENTS.GLOBE_INITIALIZED`, et on gère les promesses avec des [async](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Instructions/async_function)/[await](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Op%C3%A9rateurs/await) (ES2017, supportés par les navigateurs récents). 

On peut aussi utiliser l'objet `Promise`, comme dans les exemples d'**itowns**, voir [ici](https://raw.githubusercontent.com/iTowns/itowns/master/examples/globe_wfs_extruded.html) ou ailleurs...).

Notre `main.js` devient alors : 
```js
import * as itowns from 'itowns';
import DARK from './layers/DARK';
import bati from './layers/bati';

let positionOnGlobe = { longitude: 2.351323, latitude: 48.856712, altitude: 2500 };
let viewerDiv = document.getElementById('viewerDiv');

let globeView = new itowns.GlobeView(viewerDiv, positionOnGlobe);

let layersLoaded = async function loadLayers() {
    console.log('loading dark');
    const dark = await globeView.addLayer(DARK).then(() => true).catch((r) => { console.error(r); return false });
    console.log('--dark done');
    console.log('loading bati');
    const batitopo = await globeView.addLayer(bati).then(() => true).catch((r) => { console.error(r); return false });
    console.log('--bati done');
    return dark && batitopo;
}();

globeView.addEventListener(itowns.GLOBE_VIEW_EVENTS.GLOBE_INITIALIZED, async () => {
    console.log('globe initialized');   
    if (await layersLoaded) {
        console.log('layers loaded!');
    } else {
        console.error('something bad happened during layers loading..');
    }
});
```
et on doit voir dans la console du navigateur quelque chose comme : 
```
main.js:17 loading dark
main.js:19 --dark done
main.js:20 loading bati
main.js:22 --bati done
main.js:27 globe initialized
main.js:29 layers loaded!
```

## Ajout d'une couche rasterisée à partir d'un fichier GeoJson

Créer un répertoire `data` à la base du projet, et y copier ce fichier json.

C'est un ensemble de multipolygones, représentant quelques parcelles.

On va ajouter dans `src/layers`, un fichier `parcelles_raster.json` qui va permettre de le charger avec `globeView.addLayer` :
```js
{
    "type": "color",
    "url": "./data/parcelles_sample.json",
    "protocol": "rasterizer",
    "id": "nra_rasterized",
    "name": "nras",
    "transparent": true,
    "zoom" : {
        "min": 8,
        "max": 14
    },
    "style": {
        "fill": "red",
        "fillOpacity": 0.8,
        "stroke": "cyan",
        "stroke-width": 50
    }
}
```
Le format est assez explicite, et ce qui permet de rasteriser la couche est l'attribut `protocol` mis à la valeur "rasterizer".

On peut styliser à minima avec un attribut "style" correspondant à un sous-ensemble d'attributs de ce que l'on peut faire avec `<canvas>`.

On l'importe, et on le passe à `addLayer` de manière tout à fait similaire à tout ce qui précède, dans le `main.js`, en changeant les coordonnées de départ pour centrer la vue sur les parcelles (du côté de Joinville-le-Pont) :
```js
/* ... */
import parcelles_raster from './layers/parcelles_raster';
/* ... */

let positionOnGlobe = { longitude: 2.46315, latitude: 48.819609, altitude: 5500 };
/*...... */

let layersLoaded = async function loadLayers() {
    console.log('loading dark');
    const dark = await globeView.addLayer(DARK).then(() => true).catch((r) => { console.error(r); return false });
    console.log('--dark done');
    console.log('loading bati');
    const batitopo = await globeView.addLayer(bati).then(() => true).catch((r) => { console.error(r); return false });
    console.log('--bati done');
    console.log('loading parcelles');
    const parcelles = await globeView.addLayer(parcelles_raster).then(() => true).catch((r) => { console.error(r); return false });
    console.log('--parcelles done');
    return dark && batitopo && parcelles;
}();
/* ... */
```