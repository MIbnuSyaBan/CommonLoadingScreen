# CommonLoadingScreen

Coordinates loading screen visibility across game and level transitions.

## Integration

Use LoadingScreenManager to inspect why a screen remains visible. A LoadingProcessTask can keep the screen active until an asynchronous operation finishes.

## Installation

For a working example, clone [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic) with its submodules. To integrate this plugin separately, place the repository in `Plugins/CommonLoadingScreen`, enable `CommonLoadingScreen` in your project and rebuild the editor target with Unreal Engine 5.9.

**Plugin dependencies declared in [CommonLoadingScreen.uplugin](CommonLoadingScreen.uplugin)**

No additional plugins are declared in the plugin descriptor.

## Credits

Original plugin by Epic Games, Inc. See the [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) for the reference implementation. This repository contains the version maintained for [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic). The framework builds on Epic Games' [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) and integrates modular plugins by [Chronicler Software](https://github.com/chronicler-software).

Existing copyright and license notices apply to their respective files.
