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
> TODO...
> Wants: set project, setup scale to match sapien units, set scale model to spartan 2, camera clipping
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

Starting from an empty blender scene, use `add > mesh > cube`. This cube will be our sealed world, so we want to create our inside of it. The cube is created with its face normals facing inside, so that you can look at it, but we will need to invert them so that when we are inside the cube we are looking at its interior. We can observe face normals by accessing the Blender `Viewport Overlays` dropdown and ticking `Face Orientation`. Nothing will change immediately after ticking that just yet.

Enter edit mode (`tab`) on your cube mesh, press `a` to select all faces, `alt-n` to open the normals menu, and select `Flip`. When observing our cube from the outside, all faces will be painted red by the `Face Orientation` overlay. Move your camera inside the cube, and you will find the default grey, as our cube is now a sealed world with an interior.
<img alt="cube_flip" src="https://github.com/user-attachments/assets/3accddd6-24d1-48c4-a30c-b41bedcf30d3" />
