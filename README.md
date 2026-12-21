# Whilest: TAS tool for While 1

![While 1 TAS of Startup Process](readme_images/whiling.gif)

*Whilest TAS* is a simple TAS tool for the game [While 1](https://store.steampowered.com/app/4703230/While_1/), working both as an helper and an input playback.

**WARNING: This mod disables Steam Achievements, but not your record times.** If you want to keep your non-TAS times, it is reccomended to make a backup of your save data (`%localappdata%\While_1` on Windows).

## Installation

Whilest TAS is available as an `.xdelta` patch file.

1. Download the `.xdelta` patch file of the latest release: [https://github.com/TamerSoup625/whilest-tas/releases](https://github.com/TamerSoup625/whilest-tas/releases).
2. Download [Delta Patcher](https://deltapatcher.net/download/), then open it.
3. On Delta Patcher, select as original file the game's `data.win`. On Steam, you can access this file by going to `Library > While 1 > Settings > Manage > Browse Local Files`.

![Steam Screenshot showing how to access the game's local files.](readme_images/steam_local_files.png)

4. Select as XDelta patch the download `.xdelta` file.
5. Click "Apply Patch". A popup should show up saying the patch was successfully applied.
6. If the installation happened correctly, you should see the current Whilest version when opening up the game:

![Screenshot of While 1's main menu, with Child of the Whiler and the Whilest TAS's version in the center](readme_images/correctly_installed_whilest.png)

## How to create a TAS

To create a While 1 TAS, all you need is to create a playback JSON, which lists the positions where the mouse should go frame-by-frame.
As of now, a plyback JSON is an object with only a `mouse_positions` property, which contains a list of `[x, y]` coordinates.

Here is an example of a playback JSON:

```json
{
    "mouse_positions": [
        [320, 110],
        [469, 259],
        [321, 400],
        [173, 256],
        [320, 112],
        [529, 117],
        [525, 267],
        [325, 319],
        [112, 363],
        [115, 117],
        [431, 114]
    ]
}
```

If a TAS is not currently being playbacked, the top right corner of the screen will show you the current mouse position. You can also left click to copy the position, which can then be pasted into the playback JSON.

![Game screenshot, pointing at the mouse position label on the top right corner of the screen](readme_images/mouse_position_example.png)

Once you've written you playback JSON, press `Ctrl` to select and run your playback JSON file. Once selected, the mod will move the in-game mouse pointer to each position in the playback JSON for each frame.

That's it for the basics of creating a TAS! Writing positions on the playback JSON by hand can be hard and time-consuming, so I reccomend writing up your own scripts to create JSON files, like a Python program or GUI.

This mod also comes with some additional features to help you create TASes.

Left clicking will also draw a line from the clicked position to your mouse, and show the checkpoints on your current level. Checkpoints are internally used to check if you've created a loop. For a loop to be considered such, you must *stop* at each checkpoint in sequence.

![Game screenshot, showing a level's checkpoints](readme_images/checkpoints_example.png)

If you open the pause menu, you'll be able to see information about the current set's BPM and more.

![Game screenshot, showing a set's frames between beats and frames after first beat. Plaese ignore the position label being on top of this text](readme_images/bpm_example.png)

And lastly, pressing `Shift` enables frame-by-frame mode, which stops the current music and all time-based hazards. Left-clicking in frame-by-frame mode will advance music and hazards for one frame.

You can also enable frame-by-frame mode during a TAS by adding a `frame_advance_start` property to the playback JSON, like this:

```json
{
    "frame_advance_start": 5,
    "mouse_positions": [
        [320, 110],
        [469, 259],
        ...
    ]
}
```

`frame_advance_start: n` will enable frame-by-frame at the `n`-th frame. On the example above, frame advance will be enabled on the fifth frame.

Both visible checkpoints and frame-by-frame mode are disabled on level reset.

## Contributing

You can help developing this mod by opening a new [Issue](https://github.com/TamerSoup625/whilest-tas/issues) or [Pull Request](https://github.com/TamerSoup625/whilest-tas/pulls).

This is my first delving straight into the world of TAS, so I literally have no idea if I'm doing things right 🥴