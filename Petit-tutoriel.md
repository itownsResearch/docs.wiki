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