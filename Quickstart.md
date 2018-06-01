disclaimer : this does not work yet (dist files are erased when switching branches and gh-pages contain src and config files...)

## 0. Requirements
This tutorial relies on a console shell and a working install of git and npm

## 1. Create an empty public repository
* [Create a repository on GitHub](https://github.com/new) or any other git server
* Fill in the project name
* If required, click on `Owner` to select an organisation rather than your username
* Write an informative description
* Keep the minimal options

![create-repository](https://user-images.githubusercontent.com/7373521/40793691-63edb804-64fd-11e8-985a-c9913a532862.png)

## 2. Create a new empty local repository 
```
mkdir myProject
cd myProject
git init
```

## 3. Configure remotes
Replace `myUser` and `myProject` to match your new repository. You can change the `quickstart` and `itowns` remotes to base your work alternative repositories

```
git remote add origin https://github.com/myUser/myProject.git
git remote add quickstart https://github.com/itownsResearch/simplest_webpack_example.git
git remote add itowns https://github.com/itownsResearch/itowns.git
```

## 4. Setup `master` branch
Pull the `master` branch of the `quickstart` project to the local `master` branch and push it to your repository.
```
git pull quickstart master:master
git push -u origin master
```

## 5. Setup `itowns` branch
Fetch the master branch of the `itowns` project to a local `itowns` branch and push it to your repository.
```
git fetch itowns master:itowns
git push -u origin itowns
```

## 6. Build `itowns`
Go to your `itowns` branch, install, build and publish it
```
git checkout package-lock.json
git checkout itowns
npm install
# work on it, edit the code
npm run build
```
* `npm install` already calls `npm run build`, so you can skip it if you do not edit itowns' code
* `git checkout package-lock.json` is required to discard any modification that `npm install` may have produced, to let us go out of this branch untouched.

## 7. Build `master`
Go to your `master` branch, install, build and publish it
```
git checkout package-lock.json
git checkout master
npm install
# work on it, edit the code
npm run build
```
## 8. Deploy to `gh-pages`
```
git checkout package-lock.json
git branch -D gh-pages
git checkout -b gh-pages
git add -f dist/
git commit -m 'dist'
git push -f -u origin gh-pages
```
[Enjoy your demo on myUser.github.io/myProject](https://myUser.github.io/myProject)


***

WIP, for an alternative setup:

```
#!/bin/bash

PROJECT='myProject'
USER='mbredif'
QUICKSTART='https://github.com/itownsResearch/simplest_webpack_example.git'
ITOWNS='https://github.com/itownsResearch/itowns.git'

mkdir $PROJECT
cd $PROJECT

# Setup the master branch and clone it in the $PROJECT/itowns directory
# Initialize the repository
mkdir master
cd master
git init
git remote add origin https://$USER@github.com/$USER/$PROJECT.git
git remote add quickstart $QUICKSTART
git remote add itowns $ITOWNS

git pull quickstart master:master
git push -u origin master

# Setup the itowns branch and clone it in the $PROJECT/itowns directory
git fetch itowns master:itowns
git push -u origin itowns

git branch -D itowns
git clone --single-branch -b itowns `git ls-remote --get-url origin` ../itowns

npm install file:../itowns

npm run build && npm run server
```
