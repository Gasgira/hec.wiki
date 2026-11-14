Use a modern community tools workflow to create a custom map for Halo 3 MCC
## Requirements
* [Halo MCC](https://store.steampowered.com/app/1064271/Halo_3/) (Steam Only)
* [Halo 3 Editing Kit](https://store.steampowered.com/app/1695791/Halo_3_Mod_Tools_MCC/)
  * Install the editing kit by searching "Halo" in your Steam library. Browse local files and run `H3EK (Extract).bat` to prepare all of the editing kit assets.
* [Blender](https://store.steampowered.com/app/365670/Blender/) (Prefer installing via steam for automated update handling)
  * [Foundry](https://github.com/ILoveAGoodCrisp/Foundry) Blender extension for Halo MCC asset creation and management
* [Baboon](https://github.com/Zoephie/Baboon) Tool to create and manage Halo MCC game engine tags
* [Halo 3 Lightmapper](https://github.com/Zoephie/H3LM) Tool to bake lighting for Halo 3 and Halo 3 ODST maps
## Configure Foundry
> TODO

set project, setup scale to match sapien units, set scale model to spartan 2, camera clipping
## Create a Foundry Scenario
Close and restart Blender if you have not yet done so after installing Foundry. We will be starting from an empty blender scene and going through the steps required to create a simple level, introducing the processes and rules to work through the basics.
From the Foundry tool bar in the top right of your Blender viewport, click `New Asset`.
1. Set project to your H3EK, asset type to `Scenario`
2. Name your asset `tutorial`. This will create a new scenario folder under your default folder named `tutorial`, with your blend file saved there, which is a great default.
3. The third page can be left at default - start with `Current Scene` and you can change "Scenario Type" to `Multiplayer` instead of the default `Singleplayer` later if you wish.

Click `Create Asset` and you will be returned to your blank blender scene, ready to create a simple level now that you have provided Foundry with the necessary context to create a new Scenario.

<img alt="foundry_create_asset" src="https://github.com/user-attachments/assets/a58e68f3-9d71-4d4b-ad50-c2bf7f31d625" />

## Simple Level
The halo engine requires all levels to follow "sealed world" BSP rules. Think of a cardboard shipping box - when you receive it, it is sealed. You cut the tape along the edges and open the box. When we want to send our box into halo, we must seal the box and leave no open edges.

Starting from an empty blender scene, use `add > mesh > cube`. This cube will be our sealed world, so we want to create our world inside of it. The cube is created with its face normals facing out, so that you can look at it from the outside, but we will need to invert them so that when we are inside the cube we are looking at its interior. We can observe face normals by accessing the Blender `Viewport Overlays` dropdown and ticking `Face Orientation`. Nothing will change immediately after ticking that just yet.

Enter edit mode (`tab`) on your cube mesh, press `a` to select all faces, `alt-n` to open the Normals menu, and select `Flip`. When observing our cube from the outside, all faces will be painted red by the `Face Orientation` overlay. Exit edit mode (`tab`) and move your camera inside the cube, to find the default grey, as our cube is now a sealed world with an interior.
<img alt="cube_flip" src="https://github.com/user-attachments/assets/3accddd6-24d1-48c4-a30c-b41bedcf30d3" />

To know how big our world is, lets add a scale model with `add > mesh > Halo Scale Model`.
If you would like to adjust the size or position of your level based on how big the spartan is, enter edit mode on your cube to perform any transforms. Here I have left the scale at default but moved the cube up on Z so that our world origin of 0,0,0 that the spartan scale model was spawned at is the floor level. Exit edit mode to commit your changes to the object.
> Note: All structure changes must be made at this edit geometry level, and not as an object transform, so if out of habit you have not made your changes following the instructions to do them in edit mode, you can apply them. In Object Mode, select your cube, press `ctrl-a` to open the Apply menu, and select `All Transforms` to commit the transforms to the geometry level.
<img alt="scale_model" src="https://github.com/user-attachments/assets/b2f7c58a-a38f-40d9-977b-67e7018075eb" />

Now we'll set up our cube as the structure geometry of our scenario. From Object Mode, select your cube and open the Foundry side panel, then the Object tab. Set the object type to `Structure` then under BSP click the dropdown and click `New BSP`, then name it `bsp01` and click ok. Your cube is now a structure of a BSP. The `default` BSP is where objects in your scene will exist unless you assign them intentionally to your `bsp01`, and will not be exported to the game otherwise.

<img alt="foundry_structure" src="https://github.com/user-attachments/assets/b2b7efa8-2f3c-422c-8d09-b79f514bcc2f" />

> It is possible for a Scenario to have multiple BSP. Each BSP can have multiple structures, but each BSP must be a sealed world. For campaigns, multiple BSP are connected together with seams. These are topics for an advanced guide and only provide context for the curious here.

We have now met the minimum requirements for a simple level and can prepare to export it into Halo 3. Click the dropdown for `Export` in the Foundry toolbar to change some settings. Untick `All BSP` and select `bsp01` from the "Specific BSP" dropdown.

<img alt="export_settings" src="https://github.com/user-attachments/assets/89899604-83f2-4e3c-b5a3-21d74fc2c725" />

Now, click `Export` and observe the log the Foundry opens for information. You should quickly see it end in a nice green "Export Completed", which means you now have a freshly created `tutorial.scenario` tag created and ready for you to open in Sapien.

<img alt="export_log" src="https://github.com/user-attachments/assets/485a7b81-e834-41f1-9b06-910f3a782544" />

Click `Sapien` in the Foundry toolbar, and it will open Sapien and load your new tutorial.scenario automatically. After a brief green loading screen the game window will soon reveal your cube. As we have not applied any materials to the cube it will default to the "Davinci" invalid texture. Go ahead and click the game window, then press `Tab` to spawn a spartan at the world origin and you'll be able to run around the cube! Press `Tab` again to regain control of your mouse.

To navigate the scene in Sapien, hold the middle mouse button on the game window - you can then use the mouse to aim the camera and WASD to move. Press shift to cycle camera speed (camera speed is listed in the bottom right of the game window).

<img alt="sapien_init" src="https://github.com/user-attachments/assets/e1bc6c33-74ae-46da-9742-14e54a74e011" />

> You'll notice the scale model spartan we added in Blender is not present in game, because we never added it to the bsp. The black spartan in the image above is my player. As a reference object, you'll want to keep it like that and do the same for any future references you need to import into your scene.

## Basic Materials

Our level is quite ugly. The next goal will be to set up a pretty sky to look at, and a pretty floor to walk on by assigning materials to our cube.

Go back to Blender, select the cube, then the Blender object materials tab, and click new to assign a blank material to our cube. Enter edit mode `tab`, than `a` to select all. With face selection, `3`, `shift-click` the floor face, resulting in a selection of all faces except the floor. In the materials tab click the `+` to add a new material slot, then click the materials dropdown as opposed to creating a new material. Select `+sky` from the dropdown, then click `assign` to set all of the selected face as sky material.

<img alt="material_sky" src="https://github.com/user-attachments/assets/1e7e8024-fd25-4175-84bb-eab44592a4c2" />

> In Blender these faces will be invisible, but the game will draw our skybox through these faces. Many invisible walls you might have run into in halo levels may have been equivalent to these `+sky` faces - this is how our sealed world sees out into the vast expanses despite being closed.

Next we will apply an existing halo terrain shader to our ground face. With the cube selected open the Foundry side panel, then the Foundry `Materials` tab. Select your blank material which is assigned to the ground face (as opposed to the `+sky` material), under "Halo Shader Path", browse to `levels\multi\riverworld\shaders\riverworld_ground.shader_terrain`. This is a relative url to your tags folder, and is the ground material used for Valhalla.

Our material for the ground face is now associated with the Valhalla material, but it would be nice to see what that looks like in Blender, so you can click `Build Preview from Tag` in that same Foundry window. If you switch the Blender viewport shading mode to `Material Preview` you'll now be able to see what that material looks like on the ground face.

Go ahead and click `Export` again, and then tab back over to Sapien to see our updated materials

<img alt="material_ground" src="https://github.com/user-attachments/assets/3ffc471d-e422-4017-9bf4-4a2a7d171db4" />

<img alt="sapien_materials" src="https://github.com/user-attachments/assets/68602487-5c79-4f9c-8251-91513543c25c" />

Now we can see the sky, but it is still just an ugly flat blue. To add a classic Halo 3 skybox, we'll use Baboon.
Open Baboon and tell it where your H3EK directory is if it presents you with the first time setup process.

Navigate to and open your scenario tag, which was established in the first step of this guide. For me this is `kwatzy\tutorial\tutorial.scenario`.
Press `ctrl-f` to open the find function, type "skies", tick "blocks" under "look in" if there are no results. Here in the `Skies` block click the `+` to add a new sky entry, then browse under the "sky" parameter for `levels\multi\cyberdyne\sky\sky.scenery`.
Press `ctrl-s` to save your scenario tag. This will cause Sapien to reload your scenario, and then you will be able to see the sky, which comes from The Pit.

<img alt="baboon_sky" src="https://github.com/user-attachments/assets/03dc4a4c-e7ba-47a6-8cf0-3ee7ea792c2d" />

The sky still doesn't look right - it's missing the procedural atmosphere. Go back to your scenario in Baboon, search again for "atmospheric". For this field browse to `levels\multi\cyberdyne\sky\cyberdyne.sky_atm_parameters` and then for the field "camera effects" just above that, browse for `levels\multi\cyberdyne\cyberdyne.camera_fx_settings`.

Save the scenario tag and hop back in to Sapien where our level is now looking like a pretty box.

<img alt="baboon_atmo" src="https://github.com/user-attachments/assets/312b3a4e-8504-436a-8a16-e339a51f9d67" />

The best way to learn to build further is to dissect Bungie scenarios. Drag and drop a `.scenario` file found in `\tags\levels\...` into foundry and choose the "Everything" preset. Learn how they approach the "sealed world" concept by stitch many objects together that ultimately align vertex to vertex. Things like hallways are made of modular pieces that snap together and stay sealed.

There is some escape from having to seal every single vertex as part of a contiguous sealed world, through the use of instance geometry, which are entirely independent, unconnected objects from your BSP, such as trees.

## Instance Geometry

Instances Geometry in the blam! engine are more similar to the traditional object-based workflow used by modern game engines. You can have hundreds of trees or walls or platforms or other objects that are not part of your sealed world BSP or connected together in any way. But... each instance is its own sealed world.

In your level's blend file create a new "Instances" collection to organize instances separately from your structure. Create a new object to learn how they work with `add > mesh > monkey`. Unlike structure geometry, instances can be worked with on the object level. So in object mode you can move, scale, and rotate the monkey such that it's about the size of a spartan floating above the floor.

While the monkey is selected, open the Foundry side panel, go to the "Object" tab, then assign assign the type to be `Instance Geometry` and change the BSP from "default" to your working `bsp01`.

Export, and you'll see some errors in the log. We'll be learning how to fix these next.

<img alt="monkey_import" src="https://github.com/user-attachments/assets/f9f2c38f-d05f-41c3-a4c7-a6dab07c379e" />

Back in Sapien you'll find your monkey, but it's covered in error text! The Suzanne monkey mesh provided by Blender was intentionally not made as a sealed world mesh, so it will be useful to learn a few basic problems to identify and approaches to make them go away.

<img alt="monkey_errors" src="https://github.com/user-attachments/assets/bafe3b0f-d545-48e3-8bf0-1cfc29d07de5" />

Spawn your spartan at the location of your camera by focusing the Game Window and pressing `ctrl-q` and walk over to the monkey. You will be able to run into it and stand on it. The blam! engine has 3 mesh types per object: render (what you see), physics (what you run in to), and collision (what you shoot). The open edge errors in the monkey have resulted in invalid collision mesh. We can see the consequences of that by shooting the monkey, so we need a weapon.

This is a good time to get sidetracked and add a dynamic object to the level. The following is a short video on how to add a weapon.

[![Placing a BR Video](https://img.youtube.com/vi/m3eNF5BM7Tc/0.jpg)](https://www.youtube.com/watch?v=m3eNF5BM7Tc)

> `Edit Types` to add a new tag, choose the weapon object class, `Add...` and browse for the Battle Rifle at `\objects\weapons\rifle\battle_rifle`. Double click `battle_rifle.weapon` to add it, then click `Done` and `OK`. The Battle Rifle is now loaded into your scenario and ready to be placed in it.

> To place a weapon, use the Hierarchy View window to open `Scenario > Objects > Items > Weapons`. With `Weapons` selected there, right click the floor in your Game Window to add a new instance at that location. An empty gizmo should appear where you right clicked. Now in the Properties Palette window, the first field "type" has a dropdown that is defaulted to `NONE` - change this value to `Battle Rifle` and the weapon will appear at the gizmo. Spawn your spartan with `tab` or `ctrl-q` and you'll be able to pick it up. Attempt to shoot the monkey and see no bullet impacts!

Back in Blender we can begin fixing the error geometry. Select the monkey and enter edit mode, then edge mode `2`, double tap `a` to clear all selections. We can reveal the open edges with `Select > Select All by Trait > Non Manifold`. The Blender monkey is composed of the main skull and two eyeballs - three separate mesh. For each eye there are two loops, the larger being the open edge at the back of the eyeball, and the smaller is the edge of the socket in the main skull. You can see this better with X-Ray mode enabled (`alt-z`).

<img alt="non-manifold" src="https://github.com/user-attachments/assets/601fce11-c496-4c16-a0b9-e49314e2b685" />

First we will fix the main skull's socket holes so that we have one sealed mesh. `alt-click` an edge of the smaller loop making up one of the sockets, then fill that loop with `alt-f`. Then, do the same for the socket loop on the other half of the skull. You can select non-manifold again to help you identify it. Don't fill the larger eye loops, just the two sockets of the main skull.

<img alt="socket_fill" src="https://github.com/user-attachments/assets/6d7bde4d-d0b1-4374-8345-962f31bac64c" />

The main skull is a sealed world now that the sockets are filled, but there are still the two eyeballs. They could be filled with the same approach, but there are options. As we demonstrated just before, the consequence of having open edges was that the collision mesh is not valid for shooting that geometry. For many things, like these eyeballs, that is irrelevant! To accept this, we will tell the engine that the eyeballs are visual-only.

Clear your selections by double tapping `a`, then select non-manifold again to select the two eye loops, then `ctrl-L` to select all of the linked eyeball edges. Open the Foundry side panel, object tab, then click the `+` under "Mesh Properties" and choose `Render Only`.

<img alt="eyes-render" src="https://github.com/user-attachments/assets/fcbab200-1bbb-49ea-8d5b-e430b206828c" />

Export your scenario again and hop back in to Sapien to observe the result... While the eyes are now error-free, an error remains on the nose and we still can't shoot the monkey.

<img alt="error_nose" src="https://github.com/user-attachments/assets/3583a403-0b2e-4b41-b05e-ebf34f871670" />

Blender didn't reveal these open edges to us, so we will need to inspect the location where the error text is appearing. Looking at the top of the nose, you will find the two quads that make of the location of the error are oddly joined together in a concave shape. While the Blender mesh does not technically have any open edges, the mesh is being triangulated by the game engine, and the two quads in question end up sharing a triangle when that occurs. In edit mode, use face selection `3` to select the two concave quads, then right click and `Triangulate Faces`. Stick your camera inside the monkey and now the accidental open edge will be revealed to you either by the red face orientation overlay, or by selecting non manifold. Delete that now unnecessary triangle.

<img src="https://github.com/user-attachments/assets/05c27b87-d78d-4636-86cd-084aa832c10f" />

Export your scenario and now we can finally hit our shots on the monkey!

<img alt="monkey_hit" src="https://github.com/user-attachments/assets/23606bff-d56c-4c58-92dd-469ef1f1c4ba" />

Go back into object mode and assign a new material to the monkey. In the Foundry side panel, materials tab, set the "Halo Shader Path" to `levels\solo\020_base\shaders\hb_concrete_wall_neutral.shader`. Export and you'll have a basic texture applied.

<img alt="monkey_shader" src="https://github.com/user-attachments/assets/520b7cdb-3bf3-4a05-afe7-4a49f8ae0421" />

## More Instances

Now that you have some tools to create instance geometry and follow the BSP rules required for halo, you can also manage those instances in the usual ways Blender makes available, some of which we will demonstrate now.

In object mode select the monkey create a linked duplicate with `alt-d`. Move, rotate, and scale this duplicate freely. Make 10 more linked duplicates if you want and each one can have their own transform. Since they are linked instances, you can enter edit mode and modify the mesh or add to it, and all of the instances will update.

You can also use `shift-d` to duplicate into a non-linked object. This is still instance geo, but if you enter edit mode and make changes, you'll see that the other monkeys do not update since this one is unique.

Make sure your monkeys are in their own collection/folder, separate from your structure object, to maintain good organization.

Once you have some monkeys arranged, press `shift-a` to add a new object, then type  "instance" and click `Collection Instance > Instances` to create an instance of your instance collection itself. You can mirror this collection instance inverse scale - press `s`, `x`, `-1`. Your collection instance is now mirrored along the X axis.

<img alt="monkey_instances" src="https://github.com/user-attachments/assets/5c264aad-a942-44b4-a944-8a20b31b5575" />

You can design half a room using a hundred instance objects, then mirror them to the other side. Or an entire symmetrical multiplayer map.

Again the best way to learn how to approach this is to dissect Bungie's work. Load your favorite map and tear it apart. You can append instance geo from Bungie levels into your levels and build an entire map out of them like forge!

## Lighting

Lighting in Halo 3(/ODST) can be best performed with the community tool Halo 3 Lightmapper by Zoephie. This is a fast GPU alternative to the CPU lighting pipeline originally created by Bungie included with the halo editing kits. The original tool required overnight+ rendering for lighting even remotely useful enough to judge how a space is looking. The GPU lightmapper can render the same scene at good quality in less than a minute, which is amazing for iteration, and also can render at quality far higher and with less artifacts than the original. It's still static lightmaps and the resolution is still limited, and it's style-matching to the original, so it's not an enormous departure for the end player, but it is for you the creator.

Open the tool and browse for your scenario. For a first go, set the quality to `Low`, and hit start bake. The actual speed will depend on your GPU, the level being baked, and the resources being taken up by other programs on your PC. When it is finished, the result will immediately load in Sapien.

<img alt="h3lm" src="https://github.com/user-attachments/assets/20d3ddcb-7abf-48a3-bef3-0572c37d5f07" />

The primary shadow casting light in any level will be a single sun/moon defined by the sky. Skies also contain many skylights to provide ambient lighting.

Levels are then mostly lit by lighting materials. These can be physically rendered bulbs or panels etc, or an invisible surface that only produces light but is not itself visible. For example, consider a lamp model: everything has textures and it looks like a lamp, and then on the bulb geometry, you assign an emissive property so that it produces light. Any given face on any level geometry can be set to produce light. You can tear apart Bungie maps to find many objects with lighting properties set up on them to reuse or learn from.

To test this, create a new plane and place it anywhere in your level angled at something interesting. Open the Foundry panel, object tab. Assign it to your BSP, then under "Mesh Properties" add with `+` and select `Lightmap Only`. This will make the plane invisible, and just like the Render Only eyes, we don't care about open edges here. Add another property `Emissive`. Under the emissive settings set a color, crank the power up over 100 to make it obvious.

Export your level, then bake it with H3LM and check the results. Change some values in the emissive settings and iterate!

<img alt="plane-light" src="https://github.com/user-attachments/assets/7639a608-4827-45b2-861d-507b84692f28" />
<img alt="plane-light_sapien" src="https://github.com/user-attachments/assets/6ca66883-4d5e-4edf-a2f0-d6ded56fd533" />

