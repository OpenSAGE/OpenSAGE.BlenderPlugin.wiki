Clone the [repository](https://github.com/OpenSAGE/OpenSAGE.BlenderPlugin.git).

Download and install the latest blender version from [here](https://www.blender.org/download/).
Start blender and go to Edit>Preferences>Add-ons. Enable any Add-on here and disable it again.(This creates the required folders in %AppData%)

Download the python code coverage module from [here](https://github.com/nedbat/coveragepy).
Extract it and copy the coverage folder into `'your blender installation path'/Blender Foundation/Blender/'blender version'/scripts/modules`

Open the command prompt and navigate to `%AppData%/Roaming/Blender Foundation/Blender/'blender version'`
Type `mkdir scripts\addons` and press enter.
Type `cd scripts\addons` and press enter.
Type `mklink /D "'path to plugin repository'/io_mesh_w3d" "io_mesh_w3d"` and press enter.
Then type `mklink /D "'path to plugin repository'/tests" "tests"` and press enter.




