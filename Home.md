Welcome to the ktanemodkit wiki!

This repository offers modding tools for the game [Keep Talking and Nobody Explodes](https://keeptalkinggame.com/) (Steam version).

.NET version: 3.5


In order to use the modkit, you have to install [Unity](https://unity3d.com/get-unity/download/archive) 2017.4.22f1

* On Linux/Mac OS, make sure to install the Windows build support module!

A basic Unity/C# knowledge is required.

**Recommended IDEs:**

-[Visual Studio](https://visualstudio.microsoft.com/) (Windows/Mac)

-[Rider](https://www.jetbrains.com/rider/) (Windows/Mac/Linux)

**To create a mod:**

Open the modkit in Unity, then create the object for your mod. There are example models / mods in the `Examples` folder (if you have installed the Examples plugin in `Keep Talking ModKit > Plugins`). Assign them the correct scripts from [[KMFramework]].

To test out a module, add the `TestHarness` prefab from the `Assets/TestHarness` directory to the hierarchy, and press the play button.

Save the object as prefabs, and assign them a bundle name called `mod.bundle`

Configure your mod in `Keep Talking ModKit > Configure Mod`

Build your mod using `Keep Talking ModKit > Build AssetBundle` (The built mod will be in the configured build folder)

Use `Keep Talking ModKit > Steam Workshop Tool` to upload your mod to the Steam Workshop (Have to have Steam running with an account that **owns** Keep Talking and Nobody Explodes.)

**About missions**

Missions are pre-made bombs that players can run through the bomb binder.

To create a misison, use `Keep Talking ModKit > Missions > Create new Mission`

Keep in mind that a mission won't appear in the binder unless it's in a table of contents. In a table of contents, you can create a mission pack in the binder. To create one, use `Keep Talking ModKit > Missions > Create new Table of Contents`


If you have any questions, feel free to ask them in either the [Keep Talking and Nobody Explodes](https://discord.gg/ktane) or the [KTaNE Modding](https://discord.gg/qzy7Gdz) Discord servers.
