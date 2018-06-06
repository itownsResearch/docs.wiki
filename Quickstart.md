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

Single script that does everything:

```
#!/bin/bash
set -e # exit on error

PROJECT='itowns-quickstart-test'
USER='mbredif'
QUICKSTART="https://github.com/itownsResearch/itowns-quickstart.git"
ITOWNS="https://github.com/itownsResearch/itowns.git"
ORIGIN="https://$USER@github.com/$USER/$PROJECT.git"

echo " # Create the project '$PROJECT' on github : $ORIGIN"
curl -u "$USER" https://api.github.com/user/repos -d "{\"name\":\"$PROJECT\"}"

echo " # Create the root directory : $PROJECT"
mkdir $PROJECT && cd $PROJECT

echo " # Initialize the repository : $ORIGIN"
mkdir master && cd master
git init
git remote add origin $ORIGIN
git remote add quickstart $QUICKSTART
git remote add itowns $ITOWNS

echo " # Create the master branch from : $QUICKSTART master"
git pull quickstart master:master
git push -u origin master

echo " # Create the itowns branch from : $ITOWNS master"
git fetch itowns master:itowns
git push -u origin itowns

echo " # Clone the itowns branch in the directory : $PROJECT/itowns"
git branch -D itowns
git clone --single-branch -b itowns $ORIGIN ../itowns

echo " # Create an empty gh-pages branch"
cd ../master && git checkout --orphan gh-pages
git rm -rf .
echo -e "node_modules\npackage.json\npackage-lock.json\nsrc\nwebpack.config.js" > .gitignore
git add .gitignore
git commit -m ".gitignore"
git push -u origin gh-pages
git checkout master

echo " # Clone the gh-pages branch in the directory : $PROJECT/gh-pages"
git branch -D gh-pages
git clone --single-branch -b gh-pages $ORIGIN ../gh-pages

echo " # Build itowns"
cd ../itowns && git checkout itowns
npm install # calls "npm run build"
npm run doc

echo " # Build master"
cd ../master && git checkout master
npm install file:../itowns
npm run build
# npm run doc

echo " # Publish the gh-pages"
cd ../master && COMMIT=`git rev-parse HEAD`
# remove all current files but .gitignore
cd ../gh-pages && git rm -rf . && git checkout HEAD -- .gitignore
# copy non-dev files from master to gh-pages directory
cp -r ../master/* .
mkdir doc && cp -r ../itowns/out doc/itowns
# commit and push all files
git add --all && git commit -m "Publish from master ($COMMIT)" && git push

echo " # All done, you can run localy with : cd $PROJECT/master && npm run server"
echo " # or open a browser to : https://$USER.github.io/$PROJECT"
```

you should now have
- $PROJECT
  - master
  - itowns
  - gh-pages
