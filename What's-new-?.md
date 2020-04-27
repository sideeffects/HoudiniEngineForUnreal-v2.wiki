Here's a detailed list of the changes and new features available in the Alpha:

Core:

New and redesigned core architecture, more modular and lightweight.
The plugin now uses 3 modules: HoudiniEngine, HoudiniEngineEditor and HoudiniEngineRuntime.
All the Houdini Engine/HAPI logic is now Editor-only and contained in the "HoudiniEngine" module, and all the custom components and actors used by the plugin now simply acts as data-holders.
This removes the need to bake HDA before packaging a game.

As the plugin now relies on native UProperties for serialization, operations like cut and paste, move between level, duplication etc.. 

Outputs:

- Static Mesh creation time has been optimized and now uses Mesh Descriptions.
- You can decide to use an even faster Proxy Mesh generation while editing the HDA.
  The ProxyMeshes can then automatically be refined to Static Mesh, either on a timer, when saving/playing the level, or manually. To enable this, tick "Enable Proxy Mesh" in the projects settings.
- Basic World composition support:
  Tiled height-fields can now be imported as multiple landscapes in separate levels and added to World Composition.

Inputs:
- World Inputs:
  - Colliders on Static MEsh can be imported as group geometry when "Export colliders" is enabled.
  - World inputs can now read data from brushes.
  - Instancers and Foliage actors are imported as packed primitives.
  -  World inputs have an improved bound selector mode, that lets them send all the actors and objects contained in the bounds of the selected object.
  - World inputs can now import data from all supported input objects (landscape, houdini asset actors..)
  - World inputs can now import data from a different level than the HDA.
- Curve Inputs:
  - A single curve inputs can now create and import any number of curves.
  - You can Alt-click on a curve input or editable curve to create new points.

Parameters:
  - Folder UI (tabs, collapsible) has been improved
  - Ramps UI has been improved, and it is easy to turn off auto-update while editing them.
  - When an asset is dropped on a string parameter, it automatically set its value to the asset ref. 

Import:
- bgeo files can be imported natively in the content browser.