> **WIP**
> This guide is WIP and is bound to change as better tooling is developed.  
>
> This guide assumes you are familiar with using MonoMod, Unity Editor and the process of extracting stubbed MonoScripts from the game.  
> This guide should be currently used only as a general guide for porting currently existing items to Sideloader format.

Starting version 0.3.0, Sideloader allow to inject custom `FVRObject`s into the game. This essentially allows to create new weapons, ammunition and general items without permanently editing the originals. As of writing this, the process of creating new items involves the following steps:

1. Extract game assets with UtinyRipper or similar tool that can provide stubs for `Assembly-CSharp.dll`
2. Import ripped assets into Unity Editor
3. Create new prefabs/assets for `FVRObject` and `ItemSpawnerID`s
4. (Optional) Write MonoMod patcher to inject custom MonoBehaviour code into Assembly-CSharp
5. Bundle assets and prefabs into an asset bundle (for example with [AssetBundles Browser](https://github.com/Unity-Technologies/AssetBundles-Browser)) and build Assembly-CSharp.mm.dll
6. Write Sideloader manifest file
7. Package everything into a h3mod


This guide currently covers steps 6 and 7 as the previous steps are commonly used for adding new items with tools like LSIIC.

## Creating manifest file

Collect your asset bu