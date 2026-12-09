# How to Play Project Reality: on Linux

A guide to installing and running **Project Reality** on Linux using Lutris and Wine, including a browser login fix and performance optimizations.

These are the settings that worked for me on my ThinkPad T470. My goal was to get a smooth 60 FPS experience on relatively modest hardware.

### Credits and thanks

Special thanks to **bad_nade** from the Project Reality community for sharing the original scripts in *Troubleshooting tips for PR on Linux + Lutris*, particularly `lutris-script.yml` and `lutris-login-handler-repair.yml`.

This project combines and adapts his original work into a single, easier-to-use Lutris installer.

All credit for the original scripts goes to bad_nade. Thank you for making this possible!

[Original Post](https://forum.realitymod.org/viewtopic.php?t=156085)



## Requirements

You will need:

- [Lutris](https://lutris.net/)
- Wine Staging WoW64 (`wine-staging-wow64-x86_64`)
- X11 session (Wayland didn't work properly on my setup because the screen wouldn't resize correctly).
- Project Reality game files.
- The `projectrealityfix.yml` installer script included in this repository.

## 1. Download Project Reality

Download the latest game files from the official website:

https://www.realitymod.org/downloads

Select **Full Client**. I used the Torrent download because it was faster.

![Project Reality download page](images/1.webp)

## 2. Prepare the installation files

Once the game files have finished downloading, extract them.

Copy the `projectrealityfix.yml` file from this repository into the extracted game folder, alongside `setup.exe`.

Your folder should look something like this:

![Extracted Project Reality installation files](images/2.webp)

## 3. Install using Lutris

Open Lutris and follow these steps:

1. Click the **+** button.
2. Select **Install from a local install script**.
3. Browse to the `projectrealityfix.yml` file.
4. Follow the installation instructions.

![Lutris local install script option](images/3.webp)

The installer includes the browser login fix and launches the original Project Reality setup.

### Recommended Wine version

I recommend using a recent Wine Staging WoW64 build.

The installer includes these recommendations:

- Kron4ek's latest Wine Staging build.
- WineHQ's latest Wine Staging build.

Other Wine versions have not been tested.

## 4. Performance optimization

After installing the game, open its configuration in Lutris.

### Runner Options

Enable the following:

- DXVK
- VKD3D
- D3D Extras
- DXVK-NVAPI
- Fsync

Disable:

- Esync

### System Options

Enable **Feral GameMode**, if you have it installed.

### Environment variables

Under System Options → Environment Variables, configure the following:

**DXVK:**

```ini
DXVK_ASYNC=1
DXVK_FRAME_RATE=60
DXVK_STATE_CACHE_PATH=/home/YOUR_USERNAME/Games/project-reality/cachePR/
```

Replace `YOUR_USERNAME` with your Linux username. Create the cache folder beforehand.

**Additional DXVK settings:**

```ini
dxvk.numCompilerThreads=4
dxvk.tearFree=False
dxvk.useOldClearValueControl=1
```

**Audio:**

```ini
PULSE_LATENCY_MSEC=90
```

These are the settings from my original setup. Some DXVK options are version-dependent and may not work with every DXVK build.

![Lutris environment variables](images/5.webp)

## 5. In-game settings

### Video

I used a resolution of **800x600 at 60Hz** because it gave me the best performance.

![Project Reality video settings](images/6.webp)

### Graphics

These are the graphics settings I used:

![Project Reality graphics settings](images/7.webp)

### Audio

My audio settings:

![Project Reality audio settings](images/8.webp)

### Additional tip

If the game sometimes freezes visually while it continues running, try disabling Fullscreen and switching to Borderless Windowed mode.

## Conclusion

That's it!

These are the settings that worked for me and allowed me to play Project Reality on Linux with a much smoother experience.

Your results may vary depending on your hardware, Wine version, DXVK version and graphics drivers.

If you find a better configuration or have trouble getting it running, feel free to open an issue.

See you on the battlefield!

---

**Original Reddit tutorial:** [How to play Project Reality on Linux – 60 FPS](https://www.reddit.com/r/linux_gaming/comments/1x6xgzw/how_to_play_project_reality_on_linux_60fps/)

**Official Project Reality website:** https://www.realitymod.org/
