Google Seurat is a tool for compressing entire scenes into an easily renderable format that can run on mobile platforms.

First of all, using Seurat with Unity requires the plugin available [here](https://github.com/googlevr/seurat-unity-plugin). In addition, you will need the main Seurat executables. You can either build them yourself from [here](https://github.com/googlevr/seurat) or on windows, you can download a prebuilt binary [here](https://github.com/ddiakopoulos/seurat/releases).

Actually building a Seurat mesh comes in three phases:
1. Capturing the scene (using the Unity plugin)
2. Converting to a mesh (using the executables)
3. Setting up the mesh (requires the unity plugin)

### Phase 1: Capturing the Mesh

1. Add the files from the Seurat Unity plugin to your project.
2. In the scene you want to capture, figure out what you want your walkable area to be. Place a camera in rough center of this area. 
3. Attach the component 'Capture Headbox' to the camera.
4. Extend the capture headbox "Headbox Size" out **past** the walkable area. You should see a blue cube in the scene showing your current headbox. Note that quality of the output will decrease the larger this is, so if your scene is very large you might want to break it into multiple headboxes. 
5. Create a folder in Assets called "Seurat/SeuratInput". Select this folder in the Output Folder setting on the Capture Headbox component. I know this sounds counter intuitive, but it will make more sense in phase 2. Click Capture once this is set.
6. If everything works, the SeuratInput folder should now have a bunch of images, and a manifest.json file.

### Phase 2: Converting to a Mesh
1. Copy the file seurat-pipeline.exe to the unity Seurat folder.
2. Create a folder in the Seurat folder called "SeuratOutput". If everything has been done correctly, the Seurat folder should now contain the folder "SeuratInput" containing your source pictures from phase 1, the executable, the ouput folder, and the other files included in the Seurat Unity plugin.
3. Open a console window in this folder. On windows, hold shift and click "Open Powershell window here."
4. **Note: The following step is quite GPU intensive.** In your terminal, type the following:

```.\seurat-pipeline.exe -input_path=".\SeuratInput\manifest.json" -output_path=".\SeuratOutput\OutputMesh"```

5. In the SeuratOutput folder, you should now have a file called MeshOutput.obj and a file called MeshOutput.png

### Phase 3: Importing to Unity
1. Create a new material for the mesh. Set the shader to GoogleVR/Seurat/AlphaBlended
2. Set the texture on the material to the OutputMesh.png file created in Phase 2.
3. Find and select the file "OutputMesh.png" in unity. In the inspector, do the following:
  * Expand the Advanced rollup.
  * Disable the option Generate Mip Maps.
  * Change Wrap Mode to Clamp.
  * Locate the build platform subpanel.
  * Enable Override for PC, Mac, & Linux Standalone.
  * Change Max Size to a resolution greater-than or equal-to the dimensions of the seurat.png. Typically this will be 4096, but depends on Seurat processing settings. Note: Seurat requires that Unity not resize the texture!
  * Click the Apply button at the bottom of the panel.
4. Drag "OutputMesh.obj" into the scene, and apply your new material to it. If all goes well, a camera placed in the center of the cube should show the desired view. 

The unity plugin documentation has advice on improving output quality - https://github.com/googlevr/seurat-unity-plugin
