<h1 align="center">Realityscan - Photogrammetry and 3D Model Export Software for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Realityscan - photogrammetry software, photo to 3D, drone image processing, OBJ FBX glTF export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Realityscan on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://stackbestcool18.github.io/realityscan/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Realityscan

Realityscan is photogrammetry software from Epic Games that reconstructs textured 3D models from overlapping photographs. It targets Windows desktop workflows and handles drone captures, camera sets, and export to OBJ, FBX, and glTF.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1809) | Windows 11 64-bit |
| CPU | 4-core Intel or AMD, 2.5 GHz | 8-core Intel or AMD, 3.5 GHz |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 capable, 4 GB VRAM | DirectX 12 capable, 8 GB VRAM |
| Storage | 20 GB free SSD space | 100 GB free NVMe SSD |
| Image set | 30 overlapping photos | 100 to 300 photos with 70% overlap |

## Recipes

### Recipe 1: Build a model from a folder of photos

Turn an existing photo set into a textured mesh without leaving the desktop app.

1. Open Realityscan and choose New Project, then pick a local folder for the project database.
2. Click Add Images and select the photo folder, or drag the files onto the image panel.
3. Press Align Images and wait for the camera poses to register in the viewport.
4. Choose Reconstruct Model, set the quality preset, and click Start.
5. Use Export Model to write an OBJ or FBX file with its texture maps.

**Gotcha:** Images with heavy motion blur or fewer than 60% overlap usually fail alignment, so cull bad frames before starting.

### Recipe 2: Import drone images and set the ground plane

Photogrammetry from aerial captures needs a correct scale and orientation before meshing.
​
1. Create a project and add the drone photo folder, keeping the original EXIF data intact.
2. Run Align Images and confirm the cameras form a single connected component.
3. Open the Ground Plane tool, then click three points on visible flat terrain.
4. Apply the plane, then set the scale using a known distance or GPS metadata.
5. Continue to Reconstruct Model with the corrected orientation.

**Gotcha:** Stripping EXIF tags during transfer breaks GPS-based scaling, so copy files rather than re-encoding them.

### Recipe 3: Export a model to glTF for a web viewer

Deliver a compact, web-ready asset from a finished reconstruction.

1. Select the completed model in the project tree and open Export Model.
2. Choose glTF or GLB from the format dropdown.
3. Enable texture export and pick JPEG to keep the file size down.
4. Set the export folder, then confirm the write.
5. Load the GLB into a browser viewer to verify materials and UVs.

**Gotcha:** Very high polygon meshes may exceed viewer memory, so decimate in the reconstruction settings before export.

### Recipe 4: Mask a turntable object before alignment

Remove the background so the solver only uses the subject, not the room.

1. Open the image panel and select the first photo.
2. Use the Mask tool to paint or auto-select the object silhouette.
3. Apply the mask, then copy it to similar frames where the background is constant.
4. Re-run Align Images so masked regions are excluded.
5. Check the camera positions in the 3D view before reconstructing.

**Gotcha:** Masks that clip the object edge remove usable feature points and cause partial or split alignment.

### Recipe 5: Reduce mesh density for a game engine

Bring a dense scan down to a budget-friendly asset while keeping detail in the texture.
​
1. Finish the reconstruction, then open the model in the processing view.
2. Choose Decimate or Simplify and set a target triangle count.
3. Bake the high-detail texture onto the reduced mesh.
4. Export as FBX with embedded materials.
5. Import into the engine and confirm the normal and albedo maps.

**Gotcha:** Decimating before baking loses surface detail permanently, so always bake from the original dense mesh.

### Recipe 6: Resume an interrupted reconstruction

Recover a project after a crash or a closed laptop lid without starting over.

1. Reopen Realityscan and choose Open Project, then select the existing project folder.
2. Confirm the aligned cameras are still listed in the panel.
3. Skip Align Images and go straight to Reconstruct Model if alignment completed.
4. Lower the quality preset if the previous run ran out of memory.
5. Export once the mesh finishes building.

**Gotcha:** Moving or renaming the source image folder breaks the project links, so keep originals at a fixed path.

## FAQ

### How many photos do I need for a reliable reconstruction?

Plan for at least 30 images with roughly 70% overlap, and more for large objects. Complex surfaces with fine detail usually need 100 or more frames.

### Can Realityscan process images from a phone camera?

Yes. Any camera that produces sharp, overlapping stills works, and phone EXIF data is read for focal length. Avoid digital zoom and portrait-mode blur.

### Which export formats keep texture information?

OBJ with MTL and PNG/JPEG textures, FBX with embedded materials, and GLB all retain textures. Choose GLB when a single self-contained file matters.

### Does Realityscan use the GPU during reconstruction?

It uses the GPU for depth map and texture work, with CPU handling alignment and meshing. A larger VRAM buffer lets you run higher quality presets without failures.

## Notes

Realityscan is a product of Epic Games. Windows, DirectX, and related marks belong to Microsoft. OBJ, FBX, and glTF are formats maintained by their respective owners. Refer to the official documentation for current feature and licensing details.

<!-- m:9e61ae4266 -->
