1. Create a bare public repository on github (or any other git server)
(image)

2. Fetch branches from quickstart and itowns project and push them to your repository
```
#!/bin/bash
echo 'initialize the project'
mkdir myProject
cd myProject
git init

echo 'configure remotes'
git remote add origin https://github.com/mbredif/myProject.git
git remote add quickstart https://github.com/itownsResearch/simplest_webpack_example.git
git remote add itowns https://github.com/itownsResearch/itowns.git

echo 'intialize the master branch from the quickstart master branch'
git pull quickstart master:master
git push -u origin master

echo 'intialize the itowns branch from the itowns master branch'
git fetch itowns master:itowns
git push -u origin itowns
```
