# Blitz The League II Recompilation

Release is scheduled for next week
Static Xbox 360 recompilation of *Blitz The League II* powered by [ReXGlue](https://github.com/rexglue/rexglue-sdk) with native **Windows (x64 D3D12 / Vulkan)**, and **iOS (ARM64 Metal)** builds. Built with gemini 4 neon assistance and astra 6.3

> **No retail game files are included or distributed.** Both releases ship asset-free; you must supply your own legally dumped copy of *Blitz The League II* (Xbox 360).

## Downloads & Launcher Support

Download the latest rolling prerelease packages (`latest-windows`, `latest-ios`) or versioned releases (`v*`) from the [Releases](../../releases) page:

- **Windows (`Blitz2-Windows-x64.zip`)**: x64 D3D12 & Vulkan with AMD FSR 1.0 upscaling/sharpening
- **iOS (`Blitz2-iOS.ipa`)**: Unsigned ARM64 Metal build; sideload with AltStore / SideStore / Sideloadly preserving `extended-virtual-addressing` and `increased-memory-limit` entitlements.
- Android and macOS are coming soon (though i dont have a mac so i cant promise great performance without help in issues)

## Supplying Your Game Files

Supported Xbox 360 *Blitz The League II* (`4D5707E8`) formats on both platforms:
- **Extracted game folder** containing `Default.xex` and `main.rsb`
- **Xbox 360 `.iso`** image (GDFX)

### Windows x64
1. Install by extracting `Blitz2-Windows-x64.zip` anywhere.
2. Launch `Blitz2.exe`:
   - **First-launch picker**: Click **Browse Folder...** or **Browse ISO / XEX /...** when prompted. Your selection is saved to `blitz2.toml` (`game_path`) for future launches.
   - Press **F1** in-game for Graphics (**D3D12** / **Vulkan**, **FSR 1.0**, **EDRAM Mode**, **40 Hz** / **VSync**), Controls, HUD, and **Change Game Source**.

### iOS (ARM64)
1. Sideload `Blitz2-iOS.ipa` onto your iPhone/iPad (iOS 16+).
2. Provide game files using either option:
   - **Native in-app picker**: Tap **Select Game Folder** or **Select .ISO / .XEX File** on first launch (saved via security-scoped bookmark; iOS App Sandbox requires choosing the containing folder or a single `.iso`/STFS file rather than an isolated `Default.xex`).
   - **Files app**: Copy your extracted files, `.iso`, or XBLA container into `Files -> On My iPhone -> Blitz 2 -> game`.
### ON RELEASE:
1. Native Renderer
2. Fully Working Game
3. Native Controls for PC and Mobile (No Controller Needed)
4. Cheats
5. Windows and Most Likely Mobile Builds
6. Xbox 360 Styled F1 Menu
### ROADMAP:
1. All Platforms
2. Mods
3. Browser Support???
4. Android Tv Support???

### ALSO
Make sure to report all bugs that you find in issues. i have tested the game on my iPhone 16 Pro, my Powerspec g910, my asus rog strix g 16, and my friends legion go original. all perform well as of now, and small graphical glitches appear on the iOS version. also make sure to give recommendations. im also willing to do more recomps, just not more then two actively maintained at once. so once i flesh out both peggle 2 and blitzII, i will work on another game, which might be the ps3 game PAIN. Thank you for viewing!

## Credits & License

- Built on [ReXGlue](https://github.com/rexglue/rexglue-sdk) by Tom Clay and the [Xenia](https://xenia.jp) project by Ben Vanik & contributors.
- Released under the [MIT License](LICENSE).
