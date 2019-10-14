In all of the following,
* **upstream iTowns** refers to the [original itowns](https://github.com/iTowns/itowns)
* **iTownsResearch/iTowns** refers to the [forked version in itownsResearch](https://github.com/itownsResearch/itowns)
* **using directly the JavaScript library** means when your code setup directly references the library via a <script> tag in an HTML file. All the code you can find in iTowns's [examples](https://github.com/itownsResearch/itowns/tree/master/examples) are developed this way.
* **installing as a npm package** means, obviously,using npm, for example it is how it's done in  [this "petit tutoriel"](Petit-tutoriel)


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

## The project is based on a released version of upstream iTowns
Nothing special, either 
* you use the npm package available in the npm registry if you develop that way, 
* you get the release from their [releases page](https://github.com/iTowns/itowns/releases) if you include directly the JavaScript libraries
Your `ITOWNS_VERSION` file resembles this : 
```
source: https://github.com/iTowns/itowns
branch: master
version/commit: v2.15.3
```
## The project is based on a specific commit of upstream iTowns, for example the current master not yet released.
**THIS IS NOT RECOMMENDED**

* You'll have to build the dependency yourself as hinted in this [wiki entry](https://github.com/itownsResearch/docs/wiki/Tips-and-Tricks)

For the current upstream master branch the process looks like :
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

## The project is based on a specific commit or branch of iTownsResearch/iTowns (like your own modified branch for example)
You obviously can't grab anything ready, so you'll have to build it yourself as before, and your `ITOWNS_VERSION` file shall resemble this : 
```
source: https://github.com/itownsResearch/itowns
branch: my_branch
version/commit: 075013aSomeHashCommitd2e9f9b260d008f2241
```

## Using directly the js library
This is when your code setup directly references the library via a <script> tag in an HTML file.

All the code you can find in iTowns's [examples](https://github.com/itownsResearch/itowns/tree/master/examples) are developed this way.

You can either get the library : 
  - from the repository https://github.com/itownsResearch/itowns/tree/master/dist with something like : 
```sh
wget https://github.com/itownsResearch/itowns/raw/master/dist/debug.js https://github.com/itownsResearch/itowns/raw/master/dist/itowns.js
```
  - or from the [releases](https://github.com/itownsResearch/itowns/releases) page

## Installing as a npm package
This is for example, how it's done, in the [wiki "petit tutoriel"](Petit-tutoriel).

You will use npm/webpack to install the dependency, and build it yourself : 
1. Clone itowns repository : 
```sh
git clone https://github.com/itownsResearch/itowns.git local_itowns
```
2. Build it on your local filesystem : 
```js     
imran@imran-XXX:~/path/to/local_itowns$ npm install && npm run prepublishOnly
```
3. Install the dependency in your project : 
```js
imran@imran-XXX:~/path/to/my_project$ npm install /path/to/local_itowns
```

# Your code is modifying iTowns : 
* You should request write access to the iTowns repository by asking an admin (@ilokhat, @nosy-b, @mbredif or @sidochristophe) to put you in the **itowns_committers** team
* After you cloned the itowns repository, create your own branch either from master(itownsResearch specific branch) or itowns (tracking upstream iTowns master branch). All your modifications will go there
* If the code is to be merged back, you'll open a pull-request :
  * to itownsResearch:master : it will be merged by an admin after he reviews it
  * to upstream itowns:master : if it's deemed integrable, it will be, and therefore the changed will be propagated to the itownsReasearch:itowns branch

and then, please, refer to 

https://github.com/itownsResearch/itowns/blob/master/CONTRIBUTING.md

