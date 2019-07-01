Assuming you have the rights to create a repository in the itownsResearch Organization, and you did so.

# Projects using iTowns

Here we suppose you're developing a project based on iTowns and not modifying it. 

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
You should request write access to the iTowns repository and then, please, refer to 

https://github.com/itownsResearch/itowns/blob/master/CONTRIBUTING.md