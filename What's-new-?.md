Here's a detailed list of the changes and new features available in the Alpha:

# Core:

- New and redesigned core architecture, more modular and lightweight:

The plugin now uses 3 modules: HoudiniEngine, HoudiniEngineEditor and HoudiniEngineRuntime.

All the Houdini Engine/HAPI logic is now Editor-only and contained in the "HoudiniEngine" module. All the custom runtime components and actors used by the plugin now simply acts as data-holders, and are processed by the HoudiniEngine modules, removing the need to bake HDA before packaging a game.

- The plugin now relies exclusively on native, UProperties based serialization, so operations like cut and paste, move between level, duplicate etc.. do not exhibit any of the issues that version 1 had with those operations.

# Outputs:

- Static Mesh creation time has been optimized and now uses Mesh Descriptions.
- You can decide to use an even faster Proxy Mesh generation while editing the HDA.
  The ProxyMeshes can be automatically refined to Static Mesh, either on a timer, when saving/playing the level, or manually.
  To enable them, tick "Enable Proxy Mesh" in the projects settings.
- World composition support (early stage):
  Tiled heightfields can now be imported as multiple landscapes in separate levels and added to World Composition.
  World composition support will be fleshed out further alongside the PDG support.
- Instancers Components are only created if the number of instances exceeds one.
  If an  instancer only has one instance, a StaticMeshComponent is created instead.
  This is especially usefull if using packed primitives to split geometry.
- Instancers can now have a position offset per instance override variation.
- Material overrides and generic uproperty attributes can be applied on the instancer,  or per instance (when using mesh split instancers)

# Inputs:

- World Inputs:
  - Colliders on Static Meshes can be imported as group geometry when "Export colliders" is enabled.
  - World inputs can now read data from brushes.
  - Instancers and Foliage actors are now imported as packed primitives instead of merged, indiviudal meshes.
  -  World inputs have an improved bound selector mode, that lets them send all the actors and objects contained in the bounds of the selected object.
  - World inputs can now import data from all supported input objects (landscape, houdini asset actors..)
  - World inputs can now import data from an actor placed in a different level than the Houdini Asset Actor's.
  - World inputs now only update the actors that have been modified (version 1 updated all the selection)
  - Added buttons to select all / clear the current selection.
- Curve Inputs:
  - A single curve inputs can now create and import any number of curves.
  - You can Alt-click on a curve input or editable curve to create new points.

# Parameters:

  - HDA parameters and inputs editing now support multi-selection.
  - Folder UI (tabs, collapsible) has been improved.
  - Ramps UI has been improved, and it is now easy to turn off auto-update while editing them.
  - String parameters now supprot Drag&Drop.
    When an asset is dropped on a string parameter, its value is automatically set to that asset reference. 
    This is especially usefull for when using unreal_instance / unreal_material attributes.
  - Similarly, String parameters can be turned into an asset picker, that set the string value to the asset's reference.
    To do so, add the "unreal_ref" tag (with the value set to 1) to the string param. 
  - Support for File parameters has been improved (custom extension, directory, new file...)
  - Multiline strings, Column Labels are now supported.
   

# General:

- bgeo/bgeo.sc files can be imported natively in the content browser.
- Added a new Houdini Engine entry in the main menu bar.