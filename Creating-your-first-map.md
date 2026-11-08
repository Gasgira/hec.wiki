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

## Instance Geometry

> TODO
* Explain each instance geo is its own sealed world
* Add blender monkey mesh as instance geo and go through fixing its open edges
* Have the reader add a weapon to the scene and shoot the monkey while it has open edges, and then again after fixing it
* Demonstrate instance/linked objects vs unique duplicates
* Demonstrate mirror instance collections

## Lighting

> TODO

## Seams

> TODO