The best way to learn to build a new map is to dissect Bungie's maps. Bungie designed their engine to follow their creative process, so learning how they solved creative problems is required to to build new content in the engine.

Within the halo games you are also free to re-use Bungie assets in your own content. In Halo 3 and beyond much of a level's geometry is composed of modular components, either in the form of interconnected structures (like hallways), or as instance geometry (trim, railings, rocks, lights etc).

This guide will cover importing a simple and complex level with Foundry into Blender: how to inspect its objects and properties, and how to take modular parts to re-use in your content.

Required reading: [Creating your first level](https://github.com/Gasgira/hec/wiki/Creating-your-first-map)
Introduces you to the required tools and process to create and import a level into Halo 3/ODST.

## Simple Level

Open your editing kit root folder in windows explorer and browse for our built-in test map: `tags\levels\test\box`
Open Blender, then drag and drop `box.scenario` into the blender viewport. Set the Foundry Importer preset to "Everything", then click OK.

<img alt="import_settings" src="https://github.com/user-attachments/assets/e2773e29-9358-4534-8a5d-81a891661401" />

Foundry will automatically import the BSP structures, instance geo, and all other objects that are in the map into blender. It will also prepare representation of the halo shaders as blender materials ready to be viewed natively in blender, and create all of the proper data structures to make this an import-ready asset to be studied.

You will find something extremely similar to our cube level from the "first level" tutorial. With face orientation viewport overlay turned on, you can see the faces are red from the outsize, as the level is a sealed world with the geometry on the inside. Bungie's cube test map has a few complexities and is no longer a literal cube.

<img alt="import_backfaces" src="https://github.com/user-attachments/assets/e373dc37-f469-4564-8dc2-4a09d95c2088" />

Take your camera into the level and see that there are some simple ramps, walls, towers, and ceilings.

<img alt="import_interior" src="https://github.com/user-attachments/assets/f9b90ed3-1aec-4dcd-a038-d07c296ba766" />

Just like we have add a material to our simple level floor plane, they have a repeating concrete texture applied across all their surfaces. Complexity has been added to make the floor have some interesting test cases - this level is a great place to test loading in assets in general!

Just like we made all of the faces of our cube have the material `+sky` to render the skybox while maintaining a sealed world, Bungie's test map extrudes the edges up and closes the box with a `+sky` material just the same. Note that there are no open edges, and the edges of the faces are connected directly to the sky to maintain the seal.

<img alt="import_skyedit" src="https://github.com/user-attachments/assets/775d4735-b77a-4a61-9ee0-125a94f3dff2" />

Generally the sky is an addendum created to seal a relatively complex world and is not maintained as a designed thing. To create a simple sky containment to seal your world, design your intentional geometry with a continuous open edge loop around its boundary, select it by alt clicking in edge mode, extrude up beyond your level's tallest height constrained to the Z axis. Press `S`, `Z`, `0` to scale flat along the z axis. Merge any overlapping vertices this creates. Fill with `alt-f`. In edge mode, increase the selection by one step with `ctrl-+` to select all of the newly created sky edges, and then assign the `+sky` material.

The following video demonstrates this process on the box level in which I have removed the provided sky faces.

[![Creating a simply sky](https://img.youtube.com/0tqu1U4vLaI/0.jpg)](https://youtu.be/0tqu1U4vLaI)