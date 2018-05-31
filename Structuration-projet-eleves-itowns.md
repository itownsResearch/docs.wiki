Dans tout ce qui suit, on va supposer qu'un dépôt est déjà crée sur GitHub, par exemple `monProjetItowns`. Il est vide à ce stade et son URL est du type https://github.com/johndoe/monProjetItowns.git

Une connaissance basique de Git/GitHub est requise (dépôts, branches).

Exemple de [tutoriels](https://www.atlassian.com/git/tutorials/what-is-version-control).

On va voir trois manières de structurer un projet, du plus simple au plus compliqué.
1. [Projet sans Webpack](#projet-sans-webpack)
2. [Projet Webpack *sans* modifications dans *itowns*](#projet-webpack-sans-modifications-dans-itowns)
3. [Projet Webpack *avec* modifications dans *itowns*](#projet-webpack-avec-modifications-dans-itowns)

***

## 1. Projet sans Webpack
Le projet n'a pas besoin de modifier *itowns*, et ne fait que l'utiliser : on peut inclure une release d'itowns directement dans le code source de la page (téléchargeable [ici](https://github.com/iTowns/itowns/releases/)), et il n'y a pas besoin de "tooling" supplémentaire pour le faire fonctionner (tel que webpack). 
On l'organise alors comme un projet HTML classique, par exemple : 

<img src="images/eleves/simplest.png"/>

avec le fichier `index.html` ressemblant typiquement à : 

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Simplest</title>
    <link rel="stylesheet" type="text/css" href="styles/style.css">
    <style type="text/css">
    </style>
    <script src="scripts/itowns.js"></script>
</head>

<body>
    <div id="viewerDiv"></div>
    <script type="text/javascript">
        let positionOnGlobe = { longitude: 2.351323, latitude: 48.856712, altitude: 25000000 };
        let viewerDiv = document.getElementById('viewerDiv');
        let globeView = new itowns.GlobeView(viewerDiv, positionOnGlobe);


        let promises = [];
        itowns.Fetcher.json('./layers/JSONLayers/DARK.json').then(function (result) {
            return globeView.addLayer(result);
        });

        globeView.addEventListener(itowns.GLOBE_VIEW_EVENTS.GLOBE_INITIALIZED, () => {
            Promise.all(promises).then(function () {
                console.log("loading layers done - el maracana")
            })
        });

    </script>
</body>

</html>
```

## 2. Projet Webpack sans modifications dans itowns

Au lieu de mettre un lien direct vers une release d'itowns, on va créer un projet s'appuyant sur des outils plus modernes de JavaScript : npm, node.js, et webpack.

Ainsi, itowns sera ajouté comme une dépendance que l'on pourra importer comme un module dans le code Javascript.

Cette manière de faire est plus rationnelle si le projet est plus conséquent, nécessite une meilleure organisation du code et/ou désire s'appuyer sur des librairies javascript déployées sur [www.npmjs.com](https://www.npmjs.com/).

Voir tutoriel [ici](Mise-en-place-d'un-environnement-de-d%C3%A9veloppement).

## 3. Projet Webpack avec modifications dans itowns

Cette partie suppose qu'on soit familiarisé au développement avec npm/webpack, comme décrit à la section précédente.

Le but est d'organiser un projet basé sur **itowns**, comme un dépôt Git dont une branche contiendra le code source d'itowns, et la branche master contiendra le code source du projet. Un exemple est disponible [ici](https://github.com/itownsResearch/projet_eleve_branche_itowns/tree/master).

<img src="images/eleves/itowns_master.png">

Une manière de faire est la suivante : 
* On clone itowns dans le répertoire du futur projet
```sh
~/code/js$ git clone --single-branch https://github.com/iTowns/itowns.git monProjet
```
* On renomme la branche *master* en *itowns*
```sh
~/code/js$ cd monProjet/
~/code/js/monProjet$ git branch -m itowns
```
* On crée une branche vide *master*
```sh
~/code/js/monProjet$ git checkout --orphan master
Basculement sur la nouvelle branche 'master'
~/code/js/monProjet$ git rm -rf .
```

On va ensuite changer l'url de *origin* (qui pointait sur https://github.com/iTowns/itowns.git, puisqu'on est parti de là avec le `git clone` du départ) vers notre dépôt GitHub : 
```sh
~/code/js/monProjet$ git remote set-url origin https://github.com/johndoe/monProjetItowns.git
```
Enfin, on pourra créer notre projet dans master sur le modèle du tutoriel [précédent](Mise-en-place-d'un-environnement-de-d%C3%A9veloppement) basé sur npm/webpack.

À la différence qu'on installera la dépendance itowns à partir notre propre branche (adéquatement nommée *itowns*, et non plus celle déployée sur le registry de **npm**.

Pour se faire, on se place sur la branche *itowns*, et on va fabriquer une archive (tarball tgz) contenant le module en  utilisant encore une fois npm : 

```sh
~/code/js/monProjet$ git checkout itowns
Basculement sur la branche 'itowns'
~/code/js/monProjet$ npm pack
```
Ceci va créer un fichier appelé `itowns-2.x.y.tgz` à la racine du projet. Et c'est à partir de lui qu'on va installer itowns dans notre branche *master*. 

En pushant nos modifications sur le dépôt github on le rend accessible en ligne (ce qui évite de le copier, mais on peut aussi faire comme ça, en copiant l'archive quelque part et en la collant dans la branche *master* manuellement...)
```sh
~/code/js/monProjet$ git push origin itowns
```
À cette étape, le `npm pack` aura créé des fichiers (un dossier `lib` et des fichiers `itowns*.js` et `debug*.js`) ignorés sur la branche *itowns* à cause du `.gitignore`, mais qui vont se retrouver sur la branche *master*.
On prendra soin de ne pas les commiter non plus, en ajoutant dans le `.gitignore` du *master* (après avoir rebasculé sur *master* via un `git checkout master`) :
```sh
/lib/
/dist/itowns*
/dist/debug*
```

Pour installer notre module *itowns* fraîchement déployé sur GitHub, on fera alors :
```sh
~/code/js/monProjet$ npm install https://github.com/johndoe/monProjetItowns/raw/itowns/itowns-2.x.y.tgz --save
```
Si tout se passe bien, l'entrée correspondante dans le `package.json` sera comme suit :
```
...
  "dependencies": {
    "itowns": "https://github.com/johndoe/monProjetItowns/raw/itowns/itowns-2.3.0.tgz",
    "proj4": "^2.4.4",
    "three": "^0.89.0",
    "three.meshline": "^1.0.3"
  }
...
```
Quant aux modifications du projet(sur la branche *master*), on les "pushera" vers le dépôt en faisant : 
```sh
~/code/js/monProjet$ git push origin master
```

***

 ## Astuce: Utilisation de github pour mettre en place une démo en ligne
Pour avoir une démo "live" du site, il suffit ensuite, dans les paramètres du projet (onglet "Settings" du dépôt GitHub), à l'entrée "GitHub Pages", de changer la configuration de "Source" de "None" à "master branch"

<img src="images/eleves/github_pages.png" >
Settings > Github pages > Source > master branch (puis "Save")

pour que le site soit accessible à l'adresse https://johndoe.github.io/monProjetItowns

Si le projet est du type webpack, on n'oubliera pas de commiter le bundle (en général dans le dossier dist/), et donc de ne pas le mettre dans le fichier `.gitignore`...