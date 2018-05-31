1. [Create a bare public repository on GitHub](https://github.com/new) (or any other git server)

(image)

2. Create a empty new local repository `myProject` (or any name of your choice)
```
mkdir myProject
cd myProject
git init
```

3. Configure remotes (replace `myUser` and `myProject` to match your new repository)

```
git remote add origin https://github.com/myUser/myProject.git
git remote add quickstart https://github.com/itownsResearch/simplest_webpack_example.git
git remote add itowns https://github.com/itownsResearch/itowns.git
```

4. Pull the master branch of the `quickstart` project to the local `master` branch and push it to your repository.
```
git pull quickstart master:master
git push -u origin master
```

5. Fetch the master branch of the `itowns` project to a local `itowns` branch and push it to your repository.
```
echo 'intialize the itowns branch from the itowns master branch'
git fetch itowns master:itowns
git push -u origin itowns
```

6. Go to your `itowns` branch, install, build and publish it
```
git checkout itowns
npm install
npm run build
```

7. Go to your `master` branch, install, build and publish it
```
git checkout master
npm install
npm run build
```