##  Utiliser une version plus à jour (ou spécifique) de itowns que celle présente dans les dépôts npm

Au lieu de faire l'habituel
```sh
npm install itowns --save
```
pour télécharger la version la plus récente déployée du package, on va plutôt d'abord cloner le dépôt itowns (et éventuellement se placer sur la branche qui nous intéresse), puis à la base du répertoire, on va lancer

```sh
npm pack
```
ce qui aura pour effet de créer une archive (tarball en .tgz) avec un nom comme `itowns-2.3.0.tgz`

On peut ensuite dans notre projet installer cette version d'itowns directement du tarball : 
```sh
npm install itowns-2.3.0.tgz
```
Dans le `package.json` de notre projet la dépendance à itowns aura alors la forme suivante
```js
...
  },
  "dependencies": {
    "itowns": "file:itowns-2.3.0.tgz",
    "proj4": "^2.4.4",
    "three": "^0.89.0",
    "three.meshline": "^1.0.3"
  }}
```