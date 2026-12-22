# scythe

Roblox asset downloader. Paste asset ids or drop a place file, and scythe saves the animations, sounds and images
with their names. It shows every asset before you download it: images, sounds you can play, animations on a
dummy, and meshes you can turn.

scythe needs a licence key. Ask the person who sent you here for one. A key works on one PC at a time.

## Download

Get the newest version from [Releases](../../releases/latest):

- **Windows:** `scythe-setup.exe`
- **Mac:** `scythe-mac.zip`

scythe updates itself: a new version downloads in the background and installs the next time you open scythe,
or straight away from the **Restart to update** button at the top.

## Meshes

Meshes save as `.fbx` files, which open in Blender, Maya, 3ds Max and Roblox Studio, with their bones and skin
weights when they have them. One scythe can't convert saves as Roblox's own `.mesh`.

## Use with AI apps

AI apps such as Claude Code, Claude Desktop, Codex, the ChatGPT desktop app, Gemini CLI and Cursor can use
scythe: the AI finds the ids itself, from a place file or a list, and scythe saves the files with your licence.
In scythe, click **Connect AI** at the top and follow the tab for your app; it fills in where scythe is
installed. scythe's window doesn't need to be open while the AI works. ChatGPT in a browser can't use it.

## Windows

1. Run `scythe-setup.exe`. Windows may say "Windows protected your PC", because scythe isn't signed by a
   publisher: click **More info**, then **Run anyway**.
2. scythe installs for your user only (no administrator prompt), adds itself to the Start menu and opens.
3. Paste your licence key and press **Activate**.

To uninstall: **Settings → Apps → Installed apps → scythe → Uninstall**. Your licence stays on the PC, so
reinstalling doesn't ask for it again.

## Mac

1. Unzip `scythe-mac.zip` and move `scythe` into **Applications**.
2. The first time, macOS blocks it because it isn't notarized by Apple. Open it once, then go to
   **System Settings → Privacy & Security** and click **Open Anyway**. If that doesn't show up, run this in
   Terminal and open scythe again:

   ```
   xattr -dr com.apple.quarantine /Applications/scythe.app
   ```

3. Paste your licence key and press **Activate**.

Animation previews need an Apple Silicon Mac (M1 or later). On an Intel Mac everything else works.

## Open source parts

scythe ships one open-source program for its animation previews, under GPL-3.0-or-later:
[r-engine](https://github.com/Anime-Vanguards/r-engine).
Its licences and a `SOURCE.md` naming the exact source of its build are in the `tools` folder next to scythe
(on a Mac, inside `scythe.app`: right-click it, **Show Package Contents**, `Contents/Resources/licenses`).
scythe's fonts are Geist and Geist Mono under the SIL Open Font License, in the `licenses` folder.
