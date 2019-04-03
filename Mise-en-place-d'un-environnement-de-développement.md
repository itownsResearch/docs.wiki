## Javascript

Version utilisée >= ECMAScript 2015

## Outils
* **Node.js**: plateforme JavaScript permettant de développer en dehors du navigateur (et accessoirement avoir npm).  [version 10.x.x LTS](https://nodejs.org/)
* **npm**: gestionnaire de paquets JavaScript. À la fois dépôt de librairies JavaScript et gestionnaire de dépendances (sorte de Maven pour JavaScript)
* **webpack**: Permet de créer un "bundle" JavaScript à partir d'un code organisé en modules : fichier unique qui contiendra tout le code des dépendances et chargé par le navigateur. Il y a donc une phase de build pour le créer. Version 4.x.x utilisée au moment de l'écriture
* **webpack-dev-server**: serveur web de développement qui permet de recharger automatiquement le code dans le navigateur lorsqu'il est modifié<br>
Alternative : **http-server**

## Création d'un projet

- créer le répertoire de base (ex : `mkdir myproj`)
- créer un fichier package.json à la base du projet (ici myproj/) avec `npm init` (parmi les questions posées, "entry point" correspondra au point d'entrée du programme à "bundler", typiquement le "main" dans un dérivé de C)

<img src="images/npm_init.png" width=500 />

-   ajouter les outils utiles au développement 
    -   *webpack* comme dépendance de développement : `npm install webpack --save-dev` puis `npm install webpack-cli --save-dev`
    -   même chose pour *webpack-dev-server* : `npm install webpack-dev-server --save-dev`
    -   alternativement, on peut installer *http-server* de manière globale : `sudo npm install http-server -g` sur une distribution Linux utilisant `sudo`

L'option `--save-dev` indique que la dépendance ne sert qu'au développement et ne sera pas bundlé dans le fichier qu'on obtiendra en fin de "compilation"..

Le fichier `package.json` aura été modifié en conséquence

-   On ajoute **itowns** comme dépendance : `npm install itowns --save`
-   Un certain nombre de dépendances doivent être installées, la version requise est précisée par npm lorsqu'on installe **itowns** par un message comme : 
```sh
itowns@2.9.0 requires a peer of three@^0.102.1 but none is installed. You must install peer dependencies yourself.
```

- On les installe donc de la même manière que précédemment : 
    -   `npm install three@0.102.1 --save`
    -   ~`npm install proj4 --save`~
    -   ~`npm install three.meshline --save`~
    -   ~`npm install earcut --save` (**itowns 2.4.0**)~

Idem, le fichier `package.json` sera modifié, et à ce stade ressemble à ceci (les numéros de verions sont seulement indicatifs) : 
```sh
{
  "name": "monproj",
  "version": "1.0.0",
  "description": "mon projet itowns avec webpack",
  "main": "src/main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
  },
  "author": "imran",
  "license": "ISC",
  "devDependencies": {
    "webpack": "^4.29.6",
    "webpack-cli": "^3.3.0",
    "webpack-dev-server": "^3.2.1"
  },
  "dependencies": {
    "itowns": "^itowns-2.9.0",
    "three": "^0.102.1",
  }
}

```
Toutes les dépendances installées par `npm install` sont téléchargées dans `myproj/node_modules`

## Structure du projet

<img src="images/structure_dossier.png"/>

-   un fichier html minimal qui appellera le bundle contenant notre code
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>minimal html file</title>
</head>
<body>
    <div id="viewerDiv"></div>
    <script src="dist/bundle.js"></script>
</body>
</html>
```
-   un fichier javascript (par exemple `src/main.js`) qui sera "bundle-ifié" par webpack (on obtiendra un fichier `bundle.js`) dans lequel on importe itowns (ou d'autres librairies) au début via

```js
import * as itowns from 'itowns';
...
```

-  Éventuellement d'autres dossiers pour le css, les données, etc..

### Création du bundle JavaScript

On peut construire le bundle en invoquant directement *webpack*, par exemple comme suit :
```sh
./node_modules/.bin/webpack --mode development src/main.js --output dist/bundle.js
```
Mais c'est vite fastidieux, et on peut l'automatiser en créant un fichier de configuration nommé `webpack.config.js` à la base du projet pour indiquer les chemins du fichier en entrée et du bundle à construire :
```js
const path = require('path');

module.exports = {
    entry: './src/main.js',
    output: {
        path: path.resolve(__dirname, "dist"),
        filename: 'bundle.js'
    },
};
```
Il suffira maintenant de lancer webpack sans indiquer les chemins des fichiers source et du bundle :
```sh
./node_modules/.bin/webpack --mode development
```
C'est mieux mais encore fastidieux. On peut encore automatiser le processus en utilisant un script npm en ajoutant (ou en créant) dans une partie `scripts` de package.json :  

```js
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack --mode development --progress",
    "autobuild": "webpack --mode development --progress --watch"
  },
```
Maintenant on pourra "compiler" le bundle via :
```sh
npm run build
```
ou 
```sh
npm run autobuild
```
La seule différence entre ces deux scripts (qu'on aurait pu appeler comme on veut..) est l'option `--watch` qui provoque la recompilation du bundle à chaque fois qu'on modifie et sauvegarde le code, ce qui est fort pratique.

Une fois le bundle construit, on observe le résultat dans un navigateur en ayant un petit serveur web qui sert le contenu de notre projet. Par exemple, si on a installé http-server on le lance à la base du projet : 
```sh
user@machine:~/code/js/monproj$ http-server 
Starting up http-server, serving ./
Available on:
  http://127.0.0.1:8080
  http://172.16.2.170:8080
Hit CTRL-C to stop the server
```
On pourrait aussi utiliser à cet effet le serveur de développement webpack-dev-server qui permet de recharger le code en live dans le navigateur à chaque modification (ça buggue quand même parfois, et il faut forcer le rechargement...). On ajoute dans package.json, toujours dans la partie scripts :
```js
  "server": "webpack-dev-server --open --hot --inline"
```
qu'on lancera de la même manière que précédemment, soit :
```sh
npm run server
```

***
**NB :** sous linux, si la recompilation ne se lance plus à la modif/sauvegarde, c'est peut être que la limite de watchers de inotify a été dépassée (8192 sous un ubuntu 16.04, d'après `cat /proc/sys/fs/inotify/max_user_watches`). On pourra l'augmenter par exemple en faisant :
```sh
sudo sysctl fs.inotify.max_user_watches=524288
puis
sudo sysctl -p
```
ou l'ajouter de manière permanente dans `/etc/sysctl.conf`
***

Le fichier `package.json` ressemble à ceci normalement à cette étape :

```js
{
 "name": "myproj",
 "version": "1.0.0",
 "description": "",
 "main": "./src/main.js",
 "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack --mode development --progress",
    "autobuild": "webpack --mode development --progress --watch"
  },
  "author": "imran",
  "license": "ISC",
  "devDependencies": {
    "webpack": "^4.15.1",
    "webpack-cli": "^3.0.8",
    "webpack-dev-server": "^3.1.4"
  },
  "dependencies": {
    "itowns": "file:itowns-2.3.0.tgz",
    "proj4": "^2.4.4",
    "three": "^0.89.0",
    "three.meshline": "^1.0.3"
  }
}
```
La manière typique de fonctionner est de lancer dans un terminal, à la base du projet, le script de build ou d'autobuild, et dans un autre, le serveur web de développement : 

<img src="images/itowns_dev_workflow.png"/>
