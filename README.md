# scythe

Roblox asset downloader. Paste asset ids or drop a place file, and scythe saves the animations, sounds and images
with their names. It previews images, plays sounds, and shows animations on a dummy.
scythe needs a licence key.

## Download

Get the newest version from [Releases](../../releases/latest):

- **Windows:** `scythe-setup.exe`
- **Mac:** `scythe-mac.zip`

scythe updates itself: a new version downloads in the background and installs the next time you open scythe,
or straight away from the **[RESTART TO UPDATE]** button at the top.

## Windows

1. Run `scythe-setup.exe`. Windows may say "Windows protected your PC", because scythe isn't signed by a
   publisher: click **More info**, then **Run anyway**.
2. scythe installs for your user only (no administrator prompt), adds itself to the Start menu and opens.
3. Paste your licence key and press **[ACTIVATE]**.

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

3. Paste your licence key and press **[ACTIVATE]**.

Animation previews need an Apple Silicon Mac (M1 or later). On an Intel Mac everything else works.
