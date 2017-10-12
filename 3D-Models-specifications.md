# Formats
The Wavefrom OBJ format is currently supported. Currently each model should have one texture file only. FBX format support is under construction. 

## OBJ format
Some rules exist

### .obj 

- myModel.obj, myModel_Colliders.obj, myModel_CollidersNoOptimization.obj
  - if the 'Colliders' word is within the file name of the obj then the model is automatically imported with colliders. This is useful for objs that serve as terrains
  - if the 'NoOptimization' word is located in the file name then the obj will not be optimized by Unity3D. This is important for big terrain files, e.g. a cave that mesh optimization can result to holes in the model.
  - 'g' tag inside .obj file : All meshes should be 'groups' as the 'g' tag denotes. The 'o' (object) tag should not be used at all!
  - 's off' : the 's' (smoothing meshes) tag should be always off (not 's 1'). We do not want our models to loose their fidelity.

### .mtl  

- myModelMaterial.mtl
  - The material names could include the special word 'NoGlossy', e.g. 'newmtl building2_NoGlossy' that removes any glossiness from the material and makes it look natural.
  - The textures jpgs should be stored without path, e.g. 'map_Kd mymodeltexture.jpg'

### .jpg

- myModelTexture_xdpi.jpg
  - All textures should be saved in jpg format
  - The jpg should be rectangular up to 8192px
  - '_xdpi' is a magic word where x takes the values 'h' (high quality), 'n' (normal quality), 'l' (low) quality that automatically imports the texture jpg with the following parameters:
    - h: 8192px, 100% jpg compression
    - n: 2048px, 95% jpg compression
    - l: 256px, 90% jpg compression










