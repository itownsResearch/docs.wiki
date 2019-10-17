In all of the following,
* **upstream iTowns** refers to the [original itowns](https://github.com/iTowns/itowns)
* **iTownsResearch/iTowns** refers to the [forked version in itownsResearch](https://github.com/itownsResearch/itowns)
* **using directly the JavaScript library** means when your code setup directly references the library via a <script> tag in an HTML file. All the code you can find in iTowns's [examples](https://github.com/itownsResearch/itowns/tree/master/examples) are developed this way.
* **installing as a npm package** means, obviously, using npm, for example it is how it's done in this ["petit tutoriel"](Petit-tutoriel)
* some familiarity with git is required

***

* [Projects using iTowns](#using_iTowns)
  * [released version of upstream iTowns](#released_upstream_iTowns)
  * [specific commit of upstream iTowns](#specific_upstream_iTowns)
  * [released version of iTownsResearch/iTowns](#released_iTownsR)
  * [specific commit or branch of iTownsResearch/iTowns](#specific_iTownsR)
* [Your code is modifying iTownsResearch/iTowns](#modif_iTowns)

***

<a id="using_iTowns"/>

# Projects using iTowns
Here we suppose you're developing a project based on iTowns and not modifying it.

We assume you have the rights to create a repository in the itownsResearch Organization, and you did so.

In the root_directory of you project you'll create an `ITOWNS_VERSION` text file with information on which iTowns you're using.
It will look like : 
```
source: https://github.com/itownsResearch/itowns
branch: master
version/commit: v2.9.0-R
```
<a id="released_upstream_iTowns"/>

## The project is based on a released version of upstream iTowns
Nothing special, either : 
* you use the npm package available in the npm registry if you develop that way, 
* you get the release from their [releases page](https://github.com/iTowns/itowns/releases) if you include directly the JavaScript libraries
Your `ITOWNS_VERSION` file resembles this : 
```
source: https://github.com/iTowns/itowns
branch: master
version/commit: v2.15.3
```

<a id="specific_upstream_iTowns"/>

## The project is based on a specific commit of upstream iTowns, for example the current master not yet released.
**THIS IS NOT RECOMMENDED**

* You'll have to build the dependency yourself as hinted in this [wiki entry](https://github.com/itownsResearch/docs/wiki/Tips-and-Tricks)

For example, for the current upstream master branch the process looks like :
1. Clone iTowns repository : 
```sh
git clone https://github.com/iTowns/itowns.git local_itowns
```
2. Build it on your local filesystem : 
```sh     
imran@imran-XXX:~/path/to/local_itowns$ npm install && npm run prepublishOnly
```
Then, If you use npm, you can install the dependency in your project with : 
```js
imran@imran-XXX:~/path/to/my_project$ npm install /path/to/local_itowns
```
Or if you simply use the js files, you can grab them from `/path/to/local_itowns/dist`

* put the commit hash in your `ITOWNS_VERSION` file, example : 
```
source: https://github.com/iTowns/itowns
branch: master
version/commit: 5f3db8c4f5fc97d075013a2e9f9b260d008f2241
```

<a id="released_iTownsR"/>

## The project is based on a released version of iTownsResearch/iTowns (thus from the master branch)
For now the builds are only released on the [releases page](https://github.com/itownsResearch/itowns/releases) page. 

So only JavaScript libraries, nothing on a public registry.

* You can grab them from there if you directly references the library via a <script> tag in an HTML file 
* If you'd rather use npm, you can do exactly as in the previous point (clone and build the dependency yourself)
Your `ITOWNS_VERSION` file resembles this : 
```
source: https://github.com/itownsResearch/itowns
branch: master
version/commit: v2.9.0-R
```

<a id="specific_iTownsR"/>

## The project is based on a specific commit or branch of iTownsResearch/iTowns (like your own modified branch for example)
You obviously can't grab anything ready, so you'll have to build it yourself as before, and your `ITOWNS_VERSION` file shall resemble this : 
```
source: https://github.com/itownsResearch/itowns
branch: my_branch
version/commit: 075013aSomeHashCommitd2e9f9b260d008f2241
```

<a id="modif_iTowns"/>

# Your code is modifying iTownsResearch/iTowns : 
* You should request write access to the iTownsResearch/iTowns repository by asking an admin (@ilokhat, @nosy-b, @mbredif or @sidochristophe) to put you in the **itowns_committers** team
* After you cloned the iTownsResearch/iTowns repository, create your own branch either from the master branch (itownsResearch's specific branch) or the itowns branch (which is tracking the upstream iTowns master branch). All your modifications will go there

For example, the process to create a branch from iTownsResearch/iTowns:master should be something like : 
1. Check that you're on the correct branch and it is is up to date : 
```
imran@imran-XXX:~/path/to/local/itownsReseach$ git status
Sur la branche master
Votre branche est à jour avec 'origin/master'.

rien à valider, la copie de travail est propre
imran@imran-XXX:~/path/to/local/itownsReseach$ git pull
Déjà à jour.
```
2. Create the branch on your local machine and switch to it : 
```
imran@imran-XXX:~/path/to/local/itownsReseach$ git checkout -b my_shiny_branch
Basculement sur la nouvelle branche 'my_shiny_branch'
```
3. Push the branch on GitHub :
```
imran@imran-XXX:~/path/to/local/itownsReseach$ git push origin my_shiny_branch 
...
 * [new branch]        my_shiny_branch -> my_shiny_branch
```

* If the code is to be merged back, you'll open a pull-request :
  * to iTownsResearch/iTowns:master : it will be merged by an admin after he reviews it
  * to upstream iTowns:master : if it's deemed adequate, it will be merged, and therefore the changes will be propagated to the itownsResearch/iTowns:itowns branch

and then, please, refer to 

https://github.com/itownsResearch/itowns/blob/master/CONTRIBUTING.md

