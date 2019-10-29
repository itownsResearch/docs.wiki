
# Useful notes to keep itownsResearch up-to-date with iTownsOriginal
- Remember to add #`include <common>` in the shaders (vertex et fragment)!
- All the changes in iTowns original classes must be surrounded by `// itownsresearch mod` and `// itownsresearch mod over`
- Be careful to execute _npm run build_ before pushing to iTownsResearch/itowns so the demo will be able to run

In the case of the update of iTownsResearch 28-10-2019 with the lastest itowns original, a new branch has been created on itowns research starting from itowns original code and integrating slowly the modifications of itownsResearch (Branch Fusion). Then those instructions were used:

    git checkout better_branch
    git merge --strategy=ours master    # keep the content of this branch, but record a merge
    git checkout master
    git merge better_branch             # fast-forward master up to the merge


## Migrating: main difference between itowns and itowns research on the 28/10/2019 
commit: https://github.com/itownsResearch/itowns/commit/7b9df0eda641e7fa0c80f46690b56eccabba96eb


### src/Layer/TiledGeometryLayer.js
 added 
  if (node.layer.name === 'water') {
    node.material.uniforms.zDisplacement.value = node.layer.zDisplacement;
  }

### src/Renderer/Shader/TileVS.glsl 
added 
 uniform float zDisplacement;
 
 transformed += zDisplacement * normal;        

### src/Renderer/LayeredMaterial.js 
added
 setUniformProperty(this, 'zDisplacement', 0);

### src/Converter/Feature2Mesh_R
Rewrite to be offer UV mapping and the separation of walls, roofs and edges. We can now choose to use research (_R) or original version (without _R)

### .gitignore
We comment  /dist/ to be able to push the builds: itowns.js et debug.js


